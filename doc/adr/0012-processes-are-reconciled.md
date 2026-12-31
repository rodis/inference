# ADR 0012 — Processes are reconciled, not orchestrated

Status: **Accepted — implemented.** Core + schema 2026-08-15; actions, the classifier and the
Prefect entry point 2026-08-16. Deployed to Prefect Cloud and the Aware UI wired 2026-09-03:
`dh_invoice_2026_008` completed all eleven milestones (payment confirmed 2026-08-24), and
`dh_invoice_2026_009` then advanced **six stages unattended** on the hourly deployment — one
Gmail label in, a rendered PDF out. **Amended 2026-09-03: scheduling moved to Argo Workflows on
the cluster**, with Prefect demoted to a daily backstop — see *Amendment: scheduling moves to
Argo Workflows* below, which also revises the `workers/reconciler/` prohibition and open
question 1. Two holes remain, both named below: `manual_lines` has no extras source (open
question 8) and nothing can void a cycle (open question 11).
Date: 2026-08-15

> This ADR introduces a **process tier**: a sibling of the connector tier (ADR 0008), one
> altitude *above* inference rather than below it. Where a connector feeds Aware, a process
> *acts* and reports its milestones back into Aware as ordinary raw signals.

## Context

Aware observes. Every tier built so far — sensors, connectors, engines, capabilities — turns
signals into facts about things that already happened. Nothing in the system *does* anything,
and that is deliberate: the outbound Pushcut lane is the single exception, and it is one
notification wide.

But some of life is a **process**, not an observation. The concrete instance driving this ADR
is the monthly DreamHost invoice, which was built and then abandoned:

1. On the 1st, gather the data needed to generate the invoice
2. Email it for validation, and wait for approval
3. Generate a PDF (CraftMyPDF — never implemented)
4. Email the invoice so it can be submitted
5. Wait for the submission confirmation email
6. Wait for the payment to be submitted
7. Wait for the payment confirmation email

Only step 1 is computation. **Steps 2 through 7 are waits, measured in days to weeks**, and
each resumes on an event that arrives from outside — a human answering, or an email landing.

### What was actually built, and why it stalled

A Prefect flow calling **seven n8n webhooks**, backed by **12 workflows / 79 nodes** and a
Redis keyspace. Plus one workflow (`Check Payment Was Submitted`, 13 nodes) that Prefect never
calls, and three dead ones (`_Process: Global Vars`, `Error Handler - Subflow`, `My workflow`).

State lived as flat Redis keys under a per-cycle namespace, TTL'd to end-of-month:

```
dh_invoice_<n>_<year>_process_time_range_{start,end}      ← the calendar month
dh_invoice_<n>_<year>_invoice_reference_datetime_{start,end}   ← the previous month
                     _invoice_amount_main
                     _invoice_amount_extra_<description>   (0..n)
                     _invoice_total_amount
```

Three sub-workflows existed solely to emulate a hash over that: `Get metadata`
(`KEYS *_process_*` + strip the prefix in a Code node), `Get State` (`KEYS *_invoice_*`, same),
and `Update State` (fan a flat object back out into prefixed `SET`s). Every step of the flow
read the whole namespace, changed one field, and wrote it back.

It is easy to read that as pure over-engineering. **It is not.** Redis was the one correct
instinct in the design: a process spanning weeks cannot hold state in a Python local. What went
wrong is that the *finished* half — the parts that run back-to-back in a single flow — pays the
full price of durable state while needing none of it, and the half that needed it was never
built. The work stopped precisely at the hard question:

> *"…send an email to me so that I could validate the data (**trigger the workflow continuation
> in some way**)."*

That parenthesis is the whole problem. Resuming a suspended process weeks later needs a resume
token, a correlation ID, a callback endpoint that outlives the runtime, and a story for what
happens when any of those is lost. It is the standard saga problem, and it is genuinely hard.

Two smaller artifacts of the stall are worth recording, because they are symptoms of the same
gap rather than sloppiness:

- `retries=12, retry_delay_seconds=10` on step 1 is **not a retry**. Step 1 reads a Redis key a
  human sets by hand; the retry loop is a human gate expressed as a two-minute poll.
- `retries=100` on the remaining steps is ~17 minutes of retrying a call whose only realistic
  failure is "n8n is down" — retry standing in for a wait it could not express.

### The generalisation

The invoice is the first of many. Any process with human gates and inbound-event waits has this
shape, and paying the saga cost per process is not viable — the same argument ADR 0008 makes
about paying ADR 0006's per-producer cost for every source.

## Decision

**A process is a declarative list of stages, advanced by a generic reconciler that runs on a
schedule and is a pure function of the events recorded so far.**

Two normative rules bound the tier.

> **1. The reconciler acts; Aware observes.** Process milestones are POSTed to the existing
> ingest gateway (`/sensors/<app>`) as ordinary raw signals. Aware never drives a process, never
> calls out, and needs no runtime change to support one.

> **2. Processes are definitions-as-data.** `processes/*.yml` + one generic reconciler +
> swappable **stage kinds** — structurally the same move as `events/*.yml` + one Quix runtime +
> swappable engines. A second process is a YAML file, not a component.

### Reconciliation, not suspension

Nothing is suspended and nothing is resumed. The reconciler runs (daily is ample for a process
measured in weeks), reads the events already recorded for the current cycle, derives which stage
is on the frontier, performs the one action that stage is missing, and exits.

```python
events = load_events(cycle_key)              # from Neon
for stage in definition.stages:
    if stage.name in events:                 # already done
        continue
    if not all(d in events for d in stage.after):
        continue                             # a predecessor is unfinished — try a peer branch
    if stage.kind == "act":
        result = ACTIONS[stage.action](ctx)
    else:
        result = classify_signal(stage.signal, since=max(events[d].ts for d in stage.after))
        if not result:
            continue                         # still waiting — but a peer branch may be ready
    emit(stage.name, result)                 # POST to the ingest gateway
    events[stage.name] = result              # advance the LOCAL view — see below
```

**`continue`, not `break`, on an unsatisfied stage.** Stopping the scan would quietly make
`after` a chain: given `a → (b await, c act)`, a stalled `b` would also hold back `c`, which
depends on nothing but `a`. Scanning on is what makes "parallel stages cost nothing" true
rather than aspirational.

**`max(...)`, not `after[-1]`.** In a DAG the list order carries no meaning, so an await must
look from its *latest* predecessor; looking from an earlier branch's timestamp would
re-examine evidence that predates the stage becoming ready.

**`events[stage.name] = result` is not bookkeeping.** Without it a run performs exactly one stage,
because the next stage's `after` is checked against a view that has not moved — so a seven-stage
process would take seven days, and the four `act` stages after `approved` (collect lines, total,
render, send) would trickle out one per day instead of completing the moment approval lands.
Advancing the local view lets a run walk the whole chain of ready stages and stop at the first
genuine wait.

It is also why the emit path's latency does not matter: a milestone reaches Neon through
Vector and Kafka, which the same run would not see if it re-read. The local view is the run's
truth; Neon is the *next* run's truth. Crash-safety is unaffected — a run that dies mid-chain has
already emitted everything it completed, and the next run re-reads and carries on.

This is the Argo CD pattern the deploy chain already uses: declare the desired end state, observe
what is true, close the gap. **The "trigger the continuation" problem dissolves** — nobody
triggers anything. A fact is recorded, and the next run notices.

The properties that follow are not incidental; they are the entire reason to prefer this over a
suspended flow:

| Property | Why |
|---|---|
| Crash-safe | No in-flight state exists to lose |
| Idempotent | A stage with its event recorded is skipped |
| Re-runnable | Every run is a pure function of recorded events |
| Debuggable | The process state *is* a query, not a runtime introspection |
| Correctable | Delete a wrong event; the next run re-reconciles |
| Voidable | Mark the cycle terminal and start a new one — no stage needs an amendment path |

### Every stage is `act` or `await`

The only distinction the engine needs is **who authors the completion event**:

- **`act`** — the reconciler does something once and emits the event itself
- **`await`** — the reconciler watches for a fact and emits the event when it appears

Same event stream, different author. `after` is a list, so the process is a DAG rather than a
chain and parallel stages cost nothing later.

```yaml
name: dreamhost_invoice
cycle_key: "dh_invoice_{year}_{seq:03d}"      # seq is a per-YEAR sequence, not the month
opens:
  # `via`, not `on` — YAML 1.1 resolves a bare `on` key to boolean true.
  - {via: schedule, cron: "0 9 1 * *"}        # the regular monthly invoice
  - {via: manual}                             # a bonus / ad-hoc invoice

stages:
  - {name: computed_lines,     kind: act,   action: lines.worked_days}   # may produce ZERO lines
  - {name: approval_requested, kind: act,   after: [computed_lines], action: notify.email}
  - name: approved
    kind: await
    after: [approval_requested]
    signal: {source: gmail, classify: "Does this reply approve the figures?"}
  - {name: manual_lines,       kind: act,   after: [approved], action: lines.manual}
  - {name: total_computed,     kind: act,   after: [manual_lines], action: compute.total}
  - {name: invoice_generated,  kind: act,   after: [total_computed], action: craftmypdf.render}
  - {name: invoice_sent,       kind: act,   after: [invoice_generated], action: notify.email}
  - name: payment_submitted
    kind: await
    after: [invoice_sent]
    signal:
      source: gmail
      from: accounting@dreamhost.com
      classify: "Payment SUBMITTED — not merely processed?"
  - name: payment_confirmed
    kind: await
    after: [payment_submitted]
    signal: {source: gmail, classify: "Does this confirm the payment cleared?"}
```

`approval_requested` being its own `act` stage is load-bearing, not bookkeeping: without it the
reconciler re-sends the approval email every single day until answered.

### An invoice is a set of lines, and a cycle is opened by an event

The tempting model — *worked days × day rate, plus the occasional extra* — is wrong, and its
wrongness shows up in the invoice number. **Some invoices have no worked days at all**: a Christmas
bonus is a single line with no period behind it. So more than one invoice can exist in a month, and
the number cannot be the month. It is a **per-year sequence**.

Two things follow, and both are generic rather than invoice-specific.

**1. Every line-producing stage may produce zero lines.** An invoice is the sum of the lines its
producers contribute, and `lines.worked_days` is one producer among several rather than the spine
with decorations attached. A regular month: one computed line, zero-to-two manual ones. A Christmas
bonus: zero computed, one manual. No stage becomes conditional, no `when:` guard enters the
definition language — the stage always runs and sometimes contributes nothing, exactly as the
extras table already behaves when it is absent.

> **Absence is graceful everywhere, or the definition language grows conditionals.** This is the
> same property that made a missing extras table harmless, promoted to a rule.

It also dissolves a special case that the prior art carried: `invoice_reference_datetime_start/end`
were treated as properties of the *invoice*, which is why a bonus invoice had nowhere to live. They
are properties of the **worked-days line**. An invoice without that line simply has no period.

**2. A cycle is opened by an event, not by a schedule.** The reconciler does not create cycles; it
advances the ones that exist. A `cycle_opened` event is the genesis fact, and it carries the
invoice number and whatever shape the cycle needs.

The schedule is then just *one producer* of that event, which is why the definition has an `opens:`
list rather than a `schedule:` field. The monthly invoice is opened on a cron; a bonus invoice is
opened by hand, at a time nothing can predict. Had the schedule remained the definition of a cycle,
manual invoices would have needed a parallel mechanism — a second entry point, a fake cron, or a
per-process hack. Making genesis an event costs one reserved event name and buys ad-hoc cycles for
every future process for free.

**Invoice numbers are allocated at `cycle_opened`**, and a voided cycle's re-run **inherits** its
number rather than taking the next one. The invoice was never sent, so DreamHost never saw the
number, and reusing it keeps the sequence gap-free — which is the conservative choice for invoice
records generally, and costs nothing if it turns out not to be required.

### The invoice is not computable — variable line items are the reason `approved` sits early

An invoice is *usually* worked-days × day-rate, but some months carry an expense or a bonus: a
line or two that exists nowhere in any system and can only come from a human. The prior art
handled this with **one n8n Data Table per cycle, named exactly the namespace**, columns
`description` (string) and `amount` (number). One survives — `dh_invoice_4_2026`, holding
`{"Coursera Annual sbscription", 239.4}`.

The mechanism got one important thing right, and it is preserved here: **absence is graceful and
default.** A missing table yields `{}` and the process carries on, because most months have no
extras and a process that blocks waiting to be told "nothing this month" is worse than useless.

Everything else about it is a defect the new design must not inherit:

- **The ordering is backwards.** Extras were read seconds after the flow started, so the table had
  to be populated *before* the run — before you had seen what the invoice would say. You want the
  draft first, then to decide what to add to it. **This is why `manual_lines` comes after
  `approved`**: the approval wait is exactly the window in which a human is looking at the numbers,
  and whatever they add during it is picked up when the gate closes. The contract the approval
  email must state: *add your lines, then approve.*

  This ordering survives the bonus case, which is the one that could have broken it. A cycle with
  no computed lines sends an approval mail showing nothing and asking for lines — which reads
  oddly but is correct, because a manually-opened cycle exists precisely because a human decided
  it should. Approval still means *these are all my lines*, and it is still the last gate before
  anything is generated.
- **Descriptions became keys.** `invoice_amount_extra_<description>` was written as a Redis key,
  so two rows both described "travel" silently overwrite — and since the total sums by the
  `invoice_amount*` prefix, the money just quietly goes missing. (`dotNotation: false` on the Set
  node is already a workaround for a description containing a `.`.) **Extras belong on the event as
  a list**, never flattened into key names:

  ```json
  {"stage": "extras_collected",
   "extras": [{"description": "Coursera Annual sbscription", "amount": 239.40}]}
  ```

- **Decimal parsing is wrong above 999.** The total's Code node does
  `parseFloat(String(v).replace(',', '.'))`, and `String.replace` with a string argument replaces
  only the **first** occurrence: `1,234.50` → `1.234.50` → `parseFloat` → **1.234**. A €1,234.50
  expense becomes €1.23. Latent at current amounts, but it is a money bug, and it argues for typed
  decimal handling rather than string coercion through a key-value store.
- **Matching a table by its name is a silent-failure surface.** The live table is
  `dh_invoice_4_2026` (unpadded), the abandoned `_Process: Global Vars` says `dh_invoice_04_2026`
  (padded), and `cycle_key` above renders `{month:02d}` — padded. Any mismatch produces *no error*,
  just an invoice missing its expenses.

**Where extras live is deliberately not an architectural commitment.** `collect.extras` is a stage
action like any other, so the source is swappable: the existing n8n Data Table works today and
costs nothing to keep, while the target is a Neon table read directly by the reconciler with a
small editor in the process's own dashboard module — making that module both the visualization
*and* the input surface, with the approval email linking straight to it.

> **This was the first real test of the `act`/`await` binary** — trip-wire 1 below — and the binary
> held. Collecting extras looked like it might need a third kind (an input the process waits for),
> but it does not: it is an `act` that reads whatever exists at the moment it fires, defaulting to
> empty. The blocking is already carried by `approved`, and the final PDF landing in your inbox
> before submission is the backstop if a total is wrong.

### Correction is re-running, never amending

**A cycle is never amended. It is voided and re-run.** If an expense surfaces after the PDF
exists, or a figure turns out wrong, the answer is a fresh cycle — not a patch to the old one.

The mechanism is one reserved event and one check:

- **`cycle_voided` is terminal.** The reconciler skips any cycle carrying it, exactly as it skips a
  completed one. Nothing else in the loop changes.
- **The re-run is a new `cycle_key`**, so the voided cycle's events stay in Neon as history. This
  supersedes rather than destroys, which is what append-only events are for and what
  [invariant 19](../invariants.md) expects — a voided attempt is a fact about what happened, and
  the second attempt is structurally identical to a first attempt.

That last property is the entire argument, and it is worth stating as the general rule:

> **Amendment adds a code path to every stage; voiding adds one check to the loop.**

Amending means each stage needs an "unless superseded" clause, the total needs to know which
extras are live, and the already-sent PDF and already-fired emails need reconciling against the new
figures. Re-running has none of that, because the new cycle has never done anything.

**Voiding is only available before `invoice_sent`.** Once the invoice has left for DreamHost the
process is past its point of no return, and what is needed is a credit note — an *accounting*
problem, not a process one. The tier does not model that and should not pretend to.

One consequence to carry: **the invoice number must live on the cycle and be inherited by a
re-run**, so voiding does not burn a number and leave a gap in the sequence.

### The runner: Prefect Cloud on a Managed work pool

> **Superseded for tier-1 scheduling 2026-09-03.** The reasoning below is sound and its
> conclusion held for two and a half weeks; what it got wrong was a *number* it had no way to
> check at decision time. Read it, then read the amendment that follows — the interesting part
> is not that a quota was smaller than advertised, but that the correction is invisible to every
> optimisation instinct the mistake invites.

**Decided 2026-08-15.** The free tier includes **Managed Execution** — Prefect runs the code on its
own infrastructure, with no worker, no cloud account and nothing on our cluster. Limits are 10
compute-hours per workspace per month, 2 GB RAM and a 24-hour maximum run; a daily reconciler at
~1 minute a run spends well under an hour a month, so the ceiling is roughly an order of magnitude
above the need.

This is the question that actually decided it, and it is worth asking of any managed offering: **a
scheduler that still requires a self-hosted worker buys no infra reduction at all**, only an extra
dependency. Prefect Managed passes; that is what makes external the cheaper answer here rather than
merely the preferred one.

Nothing about the reconciler needs to be inside our network — Neon, the LLM API, SMTP, createmypdf
and the n8n API are all reachable over the public internet with credentials. Had any of them been
cluster-local, this decision would have gone the other way.

**Implemented 2026-08-16** as `prefect.yaml` + `src/reconciler/flow.py`, and three details of the
shape are decisions rather than mechanics:

- **Two deployments, because opening and advancing are different acts.** `open_cycle_flow` runs on
  the process's own `opens:` cron and creates exactly one cycle; `advance_flow` runs hourly and
  creates none, ever. Merging them would make the loop a scheduler and turn "why does this process
  have two Decembers?" into a question about a race. It also sets what a missed run costs: a missed
  advance costs nothing, because advancing is a pure function of recorded milestones and the next
  run re-derives the same frontier, while a missed open is *visible* as a month with no cycle.
- **Managed pools clone from the public repo, and the deployment installs four packages, not this
  project.** `pyproject.toml`'s base dependencies include `quixstreams` — the inference runtime's
  data plane, which this tier never imports — so installing the project would drag confluent-kafka
  into every managed run for nothing. The deployment pip-installs psycopg/pydantic/pyyaml/dotenv
  and runs with `PYTHONPATH=src`. That the repo is public is load-bearing: a private one would need
  a credential block, against a tier whose credential story is "one token, held by us".
- **The cron now exists in two files**, the definition's `opens:` and `prefect.yaml`, and that
  duplication is the price of the runner being external. It is guarded by a test asserting the two
  agree, because the failure mode is otherwise silent — not an error, just a month in which no
  invoice happens, noticed when someone wonders why they were not paid.

One thing did *not* need to be built: a Prefect-side retry or alert policy. A stage waiting on a
human is the normal resting state of a long-running process, so `advance_flow` returns a summary
rather than failing when a cycle stops; only a genuine fault — an unreachable relay, a bad
credential — raises and fails the run. Failing on "still waiting" would make every ordinary Tuesday
an alert, and alerts nobody reads are worse than none.

**A correction to the reasoning that opened this question.** The earlier framing was *"Prefect earns
its place if you expect more flows."* More processes are expected — but in this design a process is
a **YAML file**, not a flow, and one reconciler loops over all of them. The flow count stays at one
(two, with cycle-opening). So flow count is the wrong reason. The right ones are narrower and
sufficient:

| Need | What Prefect gives |
|---|---|
| Reliable daily trigger | A scheduler that actually fires on time |
| Somewhere to run | Managed execution, zero infra |
| Manual ad-hoc invoice | A deployment run with **parameters** — the `via: manual` genesis path |
| Credentials | Secret blocks, so no second secret store |
| "Did it stop running?" | Run history plus automations (10 on free tier) |
| Debugging | The read-only MCP server |

That is a managed cron with observability, secrets and a parameterised manual trigger — which is
precisely the list, and no more. Note what is *not* on it: task graphs, retries, caching,
concurrency. **This ADR designs orchestration away, so an orchestration platform has little of its
core left to do here** — which is a reason to use a small slice of Prefect deliberately, not a
reason to avoid it.

**Known risks.** Managed Execution is **beta** and its docs warn features may change without
notice; it also pins you to Prefect's own image, so a heavy native dependency could become a
problem (ours are light — the PDF render is an external API call, not a local library).

If either bites, the fallback is **GitHub Actions** — already in this repo, already holding
secrets, and `workflow_dispatch` gives the manual trigger a form for free. Its cron is genuinely
unreliable (10–30 minute delays typical, multi-hour delays and dropped days reported through 2026),
but **the reconciler is unusually tolerant of exactly that**: a missed run costs one day of latency
and nothing else, because the next run recomputes everything from recorded events. That property is
worth noting as a design dividend rather than a fallback detail.

The escape hatch in the other direction is **Inngest**, if a process ever needs to advance the
moment an email lands rather than on the next tick. That is a real pivot — durable event-driven
execution is the paradigm this ADR deliberately declines — and should be taken only with evidence
that daily is too slow.

### Amendment: scheduling moves to Argo Workflows

**Decided and implemented 2026-09-03.** Tier-1 scheduling runs on **Argo Workflows** on the prod
cluster. Prefect Cloud stays, demoted to a **daily backstop**.

**What the original decision could not see.** "10 compute-hours per workspace per month" is what
the marketing page says, and at ~1 minute a run it reads like an order of magnitude of headroom.
The workspace's own usage endpoint says something different:

```
GET <PREFECT_API_URL>/../accounts/{a}/workspaces/{w}/managed_execution/usage
  -> limit_seconds: 30000            # 8h20m, not 10h; resets monthly on the 27th
```

and its daily buckets say something much worse:

| runs that day | seconds billed |
|---|---|
| 1 | 60 |
| 3 | 180 |
| 10 | 600 |

Exactly 60 seconds each, regardless of duration. Managed Execution bills a **60-second minimum
per run**, and a real run is ~40s of container provisioning and pip install around 2–6s of actual
work. So the budget is not 8 hours of compute — it is **500 runs a month**, and the hourly
`dreamhost-invoice-advance` alone is 744, or **149% of quota**, exhausting the workspace around the
17th of every cycle.

**The part worth carrying past this ADR.** Every instinct a quota problem provokes is to make the
thing cheaper: trim the pip install, cache the image, shave the container start. All of it is
worthless here. A 60-second floor means a 2-second run and a 45-second run cost the same, so
**only reducing the run count reduces consumption**. This is the same shape as ADR 0009's
conclusion about weights — when the binding constraint is structural, tuning the continuous knob
next to it does nothing, and the fact that the knob *moves* is what makes it a trap.

It also settles a question this ADR left implicit. The tier was designed around a *daily*
reconciler; the invoice ran hourly and the task sweep wanted 15 minutes (`doc/email-tasks.md` — a
task ticked at 14:05 sitting on the board until 15:37 was the visible symptom). A 15-minute sweep
is 2,976 runs a month: **595% of quota, unavailable at any price on the free tier**. So the
constraint was never going to be negotiated down. It had to be left.

**Why Argo Workflows.** In order of what actually decided it:

- **No external database and no Redis.** The controller keeps active state in etcd as CRDs.
  Postgres/MySQL is needed *only* to archive completed workflows — so archive off means the
  dependency list is "a controller and a server", and this project's standing rule (elastic
  disposable compute in-cluster, all persistence external and managed) is satisfied without an
  exception. This is the whole reason it beats Prefect OSS self-hosted, which wants a server plus
  Postgres plus Redis — and Redis was deliberately removed from this architecture in ADR 0004.
- **`CronWorkflow` is a first-class CRD**, so the schedule is a manifest, which means it is
  GitOps state like everything else rather than a setting in someone's console. The Prefect-side
  gotcha this replaces is instructive: pausing a deployment set flags *in Prefect Cloud*, so a
  re-deploy did not unpause it, and `resume_deployment` returned 200 while leaving both
  `paused: true` and the schedule's `active: false`. A manifest cannot drift from itself.
- **It shares the loop and the idiom already in use.** Argo CD is already here; the vocabulary,
  the RBAC model and the sync semantics transfer. That is worth more than it sounds when the
  alternative is a second control plane with its own auth, its own CLI and its own outage modes.
- **It scales into much more scheduling**, which is the stated direction. The next twenty
  schedules cost twenty manifests and no quota arithmetic at all.

**Why not Temporal**, which is the obvious suggestion for "durable scheduled work": durable
execution exists to resume a workflow that **cannot be re-run** — non-idempotent side effects,
partially-applied state, a saga needing compensation. The defining property of this tier is that a
reconciler run is a **pure function of recorded milestones**, so re-running re-derives the same
frontier. The problem Temporal solves does not occur here, and its machinery — event histories,
workers, a cluster with its own datastore — would all be cost against a benefit already obtained
by the design. Choosing it would be the durable-execution version of the mistake this ADR opens by
declining.

**Prefect is kept, and not out of sentiment** — but for a narrower reason than first written, and
the correction is worth more than the original claim.

Each flow now runs **once a day** (~61 runs/month, about 12% of quota), which is exactly the cadence
the tier was originally designed for and therefore loses nothing.

> **Correction, 2026-09-04.** This section first claimed Prefect was an *independent execution path*
> — different infrastructure, network and credentials — and therefore "the only component able to
> report the one failure the cluster cannot report about itself: the cluster being down." **That is
> substantially wrong, and it was asserted without being checked.** Prefect's *compute* is
> independent; its **I/O is not**. Four of the reconciler's six dependencies are in-cluster:
>
> | Dependency | Endpoint | Survives a cluster outage? |
> |---|---|---|
> | `GMAIL_QUERY_URL` | `n8n.prod.rods.me` | ❌ namespace `n8n` |
> | `MAIL_RELAY_URL` | `n8n.prod.rods.me` | ❌ namespace `n8n` |
> | `LLM_RELAY_URL` | `n8n.prod.rods.me` | ❌ namespace `n8n` |
> | `VECTOR_BASE_URL` | `vector.prod.rods.me` | ❌ namespace `inference` |
> | `NEON_DATABASE_URL` | Neon | ✅ external managed |
> | `CRAFTMYPDF_API_KEY` | CraftMyPDF | ✅ external API |
>
> So in a cluster outage a Prefect run can read Neon and *decide*, then cannot query Gmail, cannot
> send mail, cannot classify, and — the one that matters — **cannot record a milestone**, because
> the ingest gateway it POSTs to is Vector. It would stall at the first `await` gate or fail on the
> ingest POST. **The cluster is the single point of failure, not Prefect.**
>
> What the backstop genuinely buys is the class where **the schedule is broken while the cluster is
> fine**: a misconfigured `CronWorkflow`, a crashed controller, a bad reconciler image. That is a
> large share of realistic failures and it was demonstrated within hours of the move — the
> `spec.schedule`/`spec.schedules` bug below meant neither cron fired at all on a completely healthy
> cluster, and the 06:17 Prefect run would have advanced the invoice regardless.
>
> True I/O independence would mean moving the n8n relays and the ingest gateway off the cluster,
> which trades away the whole no-external-infra position. Not worth it — but the resilience claim
> has to be stated as what it is.

**`open` is the one act with a single owner, and that is structural.** The monthly opener stays on
Prefect and only on Prefect. Twelve runs a year is quota-irrelevant, but the real reason is that
**`open` is the only non-idempotent operation in the tier.** Everything else is a pure function of
recorded events, which is exactly what lets two runners fire it safely; `open` *creates* state, and
there is deliberately no "already opened this month" guard because more than one invoice can exist
in a month (a bonus is a second one) — so the reconciler genuinely cannot distinguish a duplicate
scheduled open from an intentional second invoice. Two triggers would mint two cycles with two
invoice numbers.

Consequences worth knowing rather than rediscovering:

- **Recovery is cheap and correct even when late.** `previous_month(today)` returns the month that
  just ended, so opening by hand on the 5th still invoices the 1st–31st, and `app.next_sequence`
  derives the number itself.
- **Detection is the actual weakness.** A missed open is silent — a month with no cycle, visible on
  the board only if somebody looks. Nothing alerts.
- **The fix, if it is ever wanted, is idempotence rather than redundancy:** guard the *scheduled*
  open on "a cycle already exists for this worked period with genesis `schedule`". Then both runners
  may fire and the second is a no-op, while a manual bonus open stays unguarded. A `src/reconciler`
  change, in the additive seam.

The monthly opener **stays on Prefect and only on Prefect**. Twelve runs a year is
quota-irrelevant; it is the only act that *creates* a cycle, so a single owner is a property worth
keeping rather than a gap; and a missed open is visible as a month with no cycle, repaired by the
manual deployment whose `--seq` derives itself. Duplicating it on both runners would be actively
wrong — two opens in one day mint two cycles with two invoice numbers.

**What this changes in the repo.**

- `deploy/workflows/kustomize/base/` — the engine: the `argo-workflows` chart (pinned 2.0.3 =
  v4.1.2) inflated by `HelmChartInflationGenerator`, `singleNamespace: true`, archive off. A
  fourth Argo CD `Application`, `inference-workflows`, tracking `main` — it is pure config on
  stock images, so it never needs CI's image-bump rewrite (the same reasoning as
  `inference-vector`).
- `deploy/inference/kustomize/base/reconciler/` — the schedule: one `WorkflowTemplate` and two
  `CronWorkflow`s (`sweep-tasks` every 15 minutes, `advance-cycles` hourly), in the *runtime* app
  because that is the one that tracks `deploy-state` and therefore gets the image tag.
- `workers/reconciler/Dockerfile` — see the revised gotcha below.
- **Credentials reach the pod the Kubernetes way, not through a bootstrap token.** The Doppler
  operator syncs the tier's own `reconciler` config into a Secret and the workflow container
  takes it via `envFrom`, so the pod holds no credential that unlocks other credentials and
  makes no run-time call to Doppler at all.

  This was worth a second pass, because the tier's credential rule — *the secrets are authored
  in exactly one place* — was written about Prefect and reads at first like an argument against
  syncing them into the cluster. It is not. The 2026-09-03 CA incident turned on two
  **authored** copies of a value, one of which went stale; a DopplerSecret is a **derived** copy
  the operator refreshes from the single authored source every 60 seconds, which is how Vector
  and the dashboard have always got theirs. Distinguishing "second source of truth" from
  "cache with a 60-second TTL" is the whole of it.

  Two details make it strictly better than the token here. There is **no `secrets:`
  allow-list** — that field is optional, and since the `reconciler` config holds this tier's
  secrets and nothing else, "all of them" is exactly the right set; naming them would only add
  the field's silent failure mode, where a key present in Doppler but unlisted is never synced
  and the app just sees an unset variable. And the container uses **`envFrom`** rather than an
  enumerated `env:`, so the manifest never lists them either. Together those mean adding a ninth
  secret to the tier is a Doppler edit and nothing else: no manifest change, no deploy, no
  allow-list to remember.

  The scoping designed for Prefect is what makes this safe rather than a widening: `reconciler`
  is the root config of its own environment, so it inherits nothing and cannot see `avnadmin`'s
  Kafka private key, the BMW refresh token or the dashboard password. Both runners resolve the
  same eight values from the same config — Prefect with a token because that is the only way in
  from outside the cluster, Argo through the operator because inside it there is a better one.

- `src/reconciler/run.py` grew a Doppler bootstrap anyway, and it is **not** load-bearing for
  either deployed runner — `flow.py` fetches Prefect's own config and never calls through here,
  and the Argo pods arrive pre-configured. It is kept as an ad-hoc convenience: `DOPPLER_TOKEN`
  in the environment makes the CLI usable on any box without a `workers/.env`, and a future
  runner that merely shells the CLI needs no code. Recorded as a deliberate zero-consumer
  fifteen lines rather than left to look like a load-bearing path, since this repo has been
  bitten before by machinery registered with nothing using it (ADR 0009 on `decaying_window`).

**Two properties of archive-off that are not optional.** With no archive, the completed `Workflow`
object **is** the only record of a run, so nothing reaps it: a 15-minute cron accumulates ~2,900
objects a month in etcd, which is the one store here that must not become a data sink. A
`ttlStrategy` (3 days) plus `podGC` in `controller.workflowDefaults` is therefore part of the
decision, not a tuning detail. And the CRDs are installed **minified** rather than full, because
`crds.full: true` does not render them as manifests at all — it installs them from a
pre-install hook Job doing server-side apply, leaving the CRDs unmanaged by the app that is
supposed to own them. The price is no server-side validation of a workflow spec, acceptable
because ours are generated from one template rather than hand-written per run.

### Revised: `workers/reconciler/` now exists, and the rule it broke was a symptom

**Amended 2026-09-03.** The original prohibition — *"do not add `workers/reconciler/`"* — gave
its own reason: that path is auto-discovered by `publish-images.yml`, which "would build and
publish an image nobody runs, against a manifest that does not exist." Both halves are now false.
The image is run by two `CronWorkflow`s, and the manifest exists at
`deploy/inference/kustomize/base/reconciler/values.yml`. Adding it **satisfies** the rationale
rather than overriding it.

Worth keeping the distinction, because it recurs: the rule named a *symptom* (a directory) where
the invariant was *a Dockerfile must have a manifest to bump*. The test now asserts that
invariant over every `workers/*/Dockerfile`, which both permits this change and guards the next
worker — a Dockerfile with no values file does not fail CI, it emits a `::warning::` in a green
run, publishes the image and bumps nothing.

One structural oddity follows from the pinning mechanism and is worth explaining once. The
`CronWorkflow`s ride inside the Stakater `application` chart's `extraObjects`, with
`deployment.enabled: false` — a chart whose entire purpose is to render a Deployment, rendering
none. The reason is that CI's `.deployment.image.tag` bump is the repo's *one* image-pinning
mechanism, and a hand-written manifest would need a second. The trap that comes with it: those
objects are rendered through Helm's `tpl`, so Argo's own `{{workflow.name}}`-style expressions
would be evaluated by Helm and fail the build — which under Argo CD wedges the whole app in
`ComparisonError`. Hence templates with fixed args and no parameters.

### Where it lives: a second package in this monorepo

**Decided 2026-08-15.** The tier lives in this repo, as a package beside `inference` rather than
inside it, with definitions at the root mirroring `events/`:

```
processes/*.yml          # definitions — the exact mirror of events/*.yml
src/reconciler/
  definition.py          # the ProcessDefinition schema (pydantic — already a dependency)
  core.py                # PURE: definitions + recorded events → frontier → next action
  classify.py            # PURE: the classifier's prompt and verdict shape
  finder.py              # PURE: does a candidate satisfy an `await`?
  actions/               # act implementations; all I/O lives here
  adapters/              # the outside world: gateway, Neon, mail, PDF, Gmail query, LLM
  app.py                 # composition — environment → a wired run
  run.py                 # the CLI entry point
  flow.py                # the Prefect entry point — the ONLY module importing prefect
```

`app.py` arrived with the flow and is the reason the two entry points do not drift: `run.py` and
`flow.py` are both thin skins over the same `open_cycle` / `advance`, so the CLI is not a
second implementation that quietly diverges from what the schedule actually runs. The test for
whether something belongs in `app.py` is that it knows neither argparse nor Prefect.

**Beside `inference`, not inside it**, because the ADR's boundary is that the reconciler *acts* and
Aware *observes*. A package whose whole point is calling out — email, PDF services, an LLM — does
not belong inside the package that must never do any of that. There is also little to share: the
reconciler emits **raw** signals through the HTTP gateway like any other producer, so it does not
use `inference.event`'s `InferredEvent` model at all.

**`core.py` is pure, exactly as `inference.runtime.core` is.** The parallel is deliberate and load
-bearing in three ways:

- It is the file-layout expression of the constraint already stated above — *no Prefect-specific
  structure beyond the entry point* — so swapping runners touches `flow.py` and nothing else.
- It keeps the tier testable with **zero new dependencies**. CI installs only
  `pytest ruff pydantic pyyaml` plus `pip install -e . --no-deps`, deliberately, so that a stray
  transport import fails loudly rather than passing on an incidentally-installed package. A
  reconciler core that imports `prefect` or `httpx` at module scope would either break that job or
  force the guard to be weakened.
- Deciding *what to do next* is pure logic over recorded events. Only *doing* it needs the world.

Runner and integration dependencies therefore go in an **optional extra**
(`[project.optional-dependencies] processes = [...]`), never in the base `dependencies` — the
runtime image must not grow a Prefect tree for a component it does not run.

> **Gotcha: a `workers/<name>/Dockerfile` must come with a manifest.** `publish-images.yml`
> auto-discovers every one of them, builds `inference-<slug>` and expects to bump
> `deploy/inference/kustomize/base/<slug>/values.yml`. Without that file CI does not fail — it
> emits a `::warning::` in a green run, publishes an image and bumps nothing.
>
> **Amended 2026-09-03:** this originally read *"do not add `workers/reconciler/`"*, because the
> reconciler then had no image and no deployment. It now has both, and the manifest exists — see
> *Revised: `workers/reconciler/` now exists* above.

### Cycle identity is a body field; `user_id` stays the entity key

**Decided 2026-08-15.** Milestone events carry `user_id` = the human, exactly like every other
producer, and the cycle's identity rides in the body:

```json
{"name": "invoice_approved", "user_id": "<user>", "timestamp": 1755…,
 "process": "dreamhost_invoice", "cycle_key": "dh_invoice_2026_004"}
```

**`user_id` must not carry the cycle.** `Router.key_for`'s own docstring makes the argument: it
keys on `user_id` rather than `source_app` because anything else "would silently fragment one
entity's state across two keys". A cycle key in that slot would do precisely that — every invoice
becoming its own entity, and one user's events scattered across as many state buckets as they have
ever had invoices.

**The keying collision then never arises, because no definition consumes process events.**
`Router.route` walks the consumers map built from each definition's `input_event_names()`; a name
nothing consumes is routed nowhere, touches no state, and simply flows on to Neon through Vector's
persister. Process milestones are therefore exactly ADR 0008 Stage 1's shape — **raw events, visible
in Neon, with no derivation** — and the entity key is only a partitioning detail for a topic that
has one partition.

> **Process event names must be namespaced** (`invoice_*`, or a `process_` prefix) so a milestone
> can never accidentally match an existing definition's `input_event_names()` and get routed into
> an engine that was not expecting it. This is the one thing that would turn a no-op into a bug.

### Why Aware should *not* derive a `process_cycle` event

This answers open question 5, and answers it **no** — which is worth recording because it is the
attractive idea that the section above quietly kills.

A `session_window` pairing `cycle_opened` with `payment_confirmed` would give a whole cycle an
`interval` capability for free, pleasingly symmetric with `car_trip`. It does not work, and the
reason is the Christmas bonus:

- `session_window` keeps **one** open slot per (entity key, definition) — `state.set("open", …)`,
  commented *"remember the (latest) open start"*. It overwrites.
- Entity key is `user_id`, so **all** of one person's cycles share that slot.
- We have established that two cycles can be open at once — a monthly invoice and an ad-hoc bonus.
  The second `cycle_opened` would evict the first, and the first cycle's completion would pair
  against the wrong start, minting a span that never happened.

That is the same class of defect ADR 0011's fusion engine spent three replay-caught mechanics
guarding against, and here it would be introduced for no gain: **a completed cycle's span is
`max(timestamp) - min(timestamp)` grouped by `cycle_key`** — one SQL query the dashboard can run
directly, with no engine, no state, and no concurrency hazard.

The general form, which is the useful part:

> **Aware derives facts it can only learn by watching. A process's own span is not one of those —
> the process knows it.** Deriving it would move a process concern inside the observer to
> re-discover something already recorded.

### n8n answers questions; it never notices anything

The tier uses n8n on both sides, and the distinction matters because this ADR elsewhere
*rejects* n8n (as a place to keep process state, via Wait nodes). What is adopted is narrower:

| Direction | Workflow | What it does |
|---|---|---|
| in | `gmail-query` | answers a Gmail search, on demand |
| out | `mail-relay` | sends a composed message |

> **A relay may authenticate and transmit. It may not compose, decide, interpret, or
> _notice_.** — the mirror of ADR 0008's connector rule, with one word added.

**That word is the correction.** The first implementation used a *connector*: a polling n8n
workflow that watched the label and POSTed `email_labeled_invoice_approved` into `raw_sensors`,
which the reconciler then read from Neon. It was built, published, and archived the same day,
because it split the tier's central loop in two.

The reconciler's job is *look at the world, decide what is next*. For the approval gate, "look
at the world" means "has the label been applied?" — a question **Gmail** answers. With a
connector the reconciler never asked Gmail; it asked Neon, a cache of what n8n happened to
notice. So "has it happened yet?" was being asked twice, on two cadences, by two components.

The failure that makes this unacceptable rather than merely inelegant:

> If n8n is down, or its Gmail Trigger drops a message — **a documented weakness of that
> node** — the reconciler sees no approval event and concludes *"not approved yet."* It cannot
> distinguish **"you haven't labelled it"** from **"nothing is watching."**

That is the silent stall this entire tier is built to avoid, reintroduced at the one place it
matters most. Asking synchronously turns it into an HTTP error: the run fails, and the runner
alerts. A missing push is silent; a failed question is loud.

Two smaller findings fell out:

- **The 60-second polling bought nothing.** The reconciler acts daily, so the freshness was
  discarded. A polling loop existed purely to produce latency nobody consumed.
- **Mapping moved into Python and became testable.** The connector extracted an address from
  mailparser's `from` object in a GUI expression; an earlier version of that same expression
  shipped `[objectobject]` to 15 rows. `reconciler.adapters.gmail.normalise` now does it under
  unit test.

The cost, stated plainly: **labelled mail no longer lands in Neon as a raw event**, so it is not
available to derive anything else from later. Accepted, because the evidence a decision used is
embedded in the milestone that used it (`{"matched", "matched_at", "evidence"}`) — and because
there is a real line here. **An Aware connector ingests facts the system wants to know about
your life** (parking mail is a fact regardless of any process). **Process evidence is something
one process needs at decision time**, and should not become a permanent raw signal merely to be
readable.

The reconciler builds every byte of subject, HTML and text, and decides *whether* to send;
n8n moves bytes using a credential it already holds. No process state, no branching, no
interpretation crosses over — so "the reconciler acts, Aware observes" is untouched.

The reason to do it this way is not architectural neatness: **a personal mail credential
should not live in this repo, gitignored or not.** n8n has a credential store; the repo does
not. The reconciler is left holding exactly **one** secret — a relay token we mint, scoped to
one webhook, revocable in seconds, carrying no personal data — instead of a mail account
password. Direct SMTP remains implemented as a local-testing escape hatch.

Auth on that webhook is mandatory, not a nicety: an unauthenticated endpoint that sends mail
from your own address is an **open relay**, materially worse than the unauthenticated ingest
gateway, which can only write events you can delete.

### Semantic classification belongs in the reconciler, not in a capability deriver

Telling *submitted* from *processed* in email prose is real semantic work, and an LLM is the
right tool. The existing n8n workflow already does exactly this, with a Gemini call and a
hardcoded `invoice 03-2026` in the prompt.

The tempting placement is Aware's capability seam — extraction after Kafka, per ADR 0008's
transformation table. **Rejected, for three reasons:**

1. **Blocking network I/O inside the router.** `raw_sensors` is one partition and the Quix
   runtime is one process handling every definition (ADR 0004). An LLM call in `Router.route`
   stalls all derivation behind it.
2. **It breaks replay.** [Invariant 19](../invariants.md) promises derived state is rebuildable
   from retained raws by re-running `rederive.py`. A non-deterministic classifier makes a replay
   produce *different* history — which is worse than no replay, because it looks like it worked.
3. **Blast radius.** It is a change to `src/inference/runtime/`, the one area CLAUDE.md fences
   off precisely because a bug there breaks all derivation at once.

So: **Aware ingests and stores the raw mail; the reconciler classifies lazily.** Only for the
stage currently on the frontier, only within the window since its predecessor. Three consequences
follow, all good:

- The derivation core stays pure and deterministic.
- LLM cost is per *open process*, not per mail ever received.
- The question lives next to the stage that asks it, so `classify:` is part of the definition
  rather than buried in a deriver.

A misclassification stays cheap and visible: the decision is recorded as an event carrying its
evidence, the raw mail is still in Neon, and correcting it means deleting the event.

#### Identity is deterministic; only semantics are read (implemented 2026-08-16)

Building the two payment stages surfaced a sharper rule than "classify in the reconciler", and it
is the one to carry into every later process: **a classifier is never asked which cycle a piece of
evidence belongs to.**

`SignalFinder` runs its filters cheapest-first, and the classifier runs last, on candidates that
already passed every deterministic test — sender, and `mentions: invoice_number`, a substring
check against the mail's text. Only then is the reading asked, and it is asked exactly one thing:
of the mail we already know is ours, which of the two steps does it describe?

The reason is a difference in blast radius, not in tidiness. A misread *step* stalls one cycle
visibly — the next stage waits for a confirmation that already arrived, and a human notices. A
misread *identity* closes a different invoice's stage, which is a silent cross-cycle corruption
of exactly the kind `correlate_on` was introduced to prevent; putting that judgement behind a
model would hand back the guarantee. `mentions` is `correlate_on`'s counterpart for evidence
somebody else composed: our own approval request carries the invoice number in a field, so
equality works, while Tipalti's notification carries it mid-sentence, so the tie is a substring
test. (It also absorbs a real formatting gap: we render `08-2026`, DreamHost writes `8-2026`.)

Two further consequences of running the reading last: a reconcile with no plausible mail spends
nothing, and a *no* verdict `continue`s rather than ending the search — both real mails are
plausible candidates, so the earlier one must be rejected without hiding the later one.

**Why an LLM here at all, when the subjects happen to be disjoint.** They are — `DreamHost
submitted a payment to you` versus `[Tipalti payment processed successfully]` — and a substring
match on either would work today, for free and deterministically. It was proposed and rejected by
the user on one ground: the subject line is Tipalti's template, not a contract, and a vendor
rewording it fails *silently* — the stage simply waits forever, which is the failure mode this
tier exists to avoid. That is a legitimate reading of the trade: the deterministic version is
cheaper and exact but brittle at a seam we do not control, while the reading survives rewording
and degrades into a stall the same way.

**Prompts are written around the payment's state, never the vendor's vocabulary — and this is
not a style note.** A first draft asked whether the payment had been "SENT or ISSUED" and matched
the **wrong mail**: the completion notice says verbatim *"A USD 16,896.00 payment was sent to you
today"*. The one verb that reads as decisive was the one both mails share. Symmetrically, the
word "processed" appears only in Tipalti's subject and nowhere in its body, so the classifier is
shown both fields. The working pair asks about **initiation versus outcome** and says so
explicitly ("Judge initiation versus outcome, not the particular verb used"). Both prompts are
now verified against both real mails in all four combinations, live, in
`tests/test_reconciler_classify.py` — and the row that earns its keep is the negative one, which
nothing offline could have caught.

**Transport: Gemini, via an n8n relay** (`connectors/n8n/llm-relay.workflow.ts`). The credential
rule decides this, not a model preference: a Gemini key already lives in n8n from the retired
workflows, so the relay keeps the reconciler holding exactly one secret — the relay token we mint
ourselves. The workflow maps two fields onto Gemini's request shape and returns the reply
verbatim; the question is composed from the definition and the verdict parsed in
`reconciler.classify`, which is what keeps it inside ADR 0008's relay boundary. The retired
`Workflow: Check Payment Was Submitted` is the counter-example, with `invoice 03-2026` hardcoded
in its prompt.

Mechanically: `temperature: 0`, since the same reading of the same mail should not depend on a
sampling draw; `maxOutputTokens` set explicitly, because the node's default is **16** and
truncates the verdict into a JSON parse error that reads like model failure; the reply parsed
from `content.parts[0].text` (`jsonOutput: true` does not pre-parse). **Uncertainty resolves to
`false`**, and the asymmetry is the whole safety argument: a missed match costs an hour and is
retried, a wrong match is recorded as fact.

**Known cost of this route: it rides backlog #70 — and building it diagnosed #70.** Measured
2026-08-16, a relay call either succeeds in ~1.2–2s or fails after ~20.5s, about one in three
succeeding. The failures were assumed to be egress to Google. **They are not**, and the evidence
is that the Gemini node has `runData` of length **zero** on every failure: nothing ran, so nothing
could have failed to connect *outward*. The error's stack is Bull —
`Queue.onFailed (bull/lib/job.js)` — i.e. n8n's own queue-mode job layer, before any node
executes.

The cause is in the cluster: of three `n8n-worker` pods, **two have their `n8n-worker` container
`ready=False`**, logging `Database connection timed out` from `db-connection.js ping` every 7
seconds against the Aiven Postgres — which is itself `RUNNING`. Uptime 97 days. It is the same
shape as the Neon stale-pool failure already recorded for the dashboard: a long-lived pool whose
sockets died under it and which never revalidates, so the process stays up, stays scheduled, and
fails everything routed to it. One healthy worker of three is exactly the observed ~1-in-3.

Three corrections follow. #70 is **not Gmail-specific and not egress**; it degraded *every* n8n
workflow equally, which is why the parking connector had ingested nothing for 16 days. Retrying
inside the workflow (`retryOnFail` on the node) **cannot help** — that setting retries a node
that started and threw, and here the node never started; it is kept only for genuine Gemini-side
errors. What does work is **client-side** retry, because each attempt is a fresh enqueue with a
fresh chance of landing on a healthy worker. Retrying at all is safe here only because asking a
question is a *read* — the mail relay and CraftMyPDF deliberately do the opposite, since a repeat
there sends a second invoice or bills a second render.

The workers were restarted the same day and the fault cleared, so the retry budget is sized for
transport flakiness (3 attempts) rather than for a broken fleet. It is deliberately *small*, and
the second lesson is why: the retries multiply with the node's own, the Gemini key is on a quota'd
tier, and a generous budget spent against a **quota** error does not eventually succeed — it
exhausts the day's allowance faster. Which is precisely what testing this stage did.

### The visualization comes free

The stated goal was that each step become a node in a diagram, later added to the Aware UI. In
this design that is not additional work: **the definition is the graph** (node list, edges from
`after`) and **the events are the state** (which nodes are lit, and when each fired).

Because the definition is data, the dashboard module is generic too — it renders *any* process,
so the second process needs no UI work at all. That is the same payoff `events/*.yml` gives, one
tier up.

**Built 2026-09-03, and it did come free — but not for free.** Three things were learned putting
it on screen, none of them visible from here:

- **The definition has to cross a build boundary.** The dashboard image is built with
  `dashboard/` as its Docker context (`publish-images.yml` declares it explicitly), so
  `src/reconciler` is not merely un-installed there — it is *outside the context* and cannot be
  `COPY`ed. Widening the context to the repo root would have coupled the tiers; instead
  `scripts/emit_process_graph.py` projects the definitions into `dashboard/processes.json`, which
  the dashboard reads like it already reads `logical_levels.json`. The dashboard consumes a
  *contract*, not a package: no pydantic, no pyyaml, no idea what a `signal` block means. It is
  the same move this repo already makes at its other language boundary (`emit_event_schema.py` →
  `contracts/inferred_event.schema.json` → `npm run gen:types`), and it carries the same cost — a
  file that can go stale — handled the same way, by re-running the generator in CI and failing on
  a diff.
- **A stepper, not a node graph.** A process is a DAG in the definition language and this one is
  a chain; the pattern literature is consistent that a stepper is right for a long flow with
  strong dependencies (payment flows are the canonical example) and that a node-graph earns its
  layout cost only once branches exist. So the board renders topological order and shows `after`
  explicitly whenever a stage's dependency is *not* the row above — which is the honest signal
  that a real branch has appeared and the rendering has stopped being sufficient.
- **`waiting` must be its own state.** The frontier — the first unreached stage whose
  dependencies are all met — is drawn differently from the stages behind it, because the
  reconciler is *actively asking Gmail* about that one every hour while the rest are merely
  unreachable. A two-state done/not-done view collapses those, and that collapse is precisely
  what made the prior art impossible to reason about: "stalled" and "waiting" looked identical.

And one trap that only real data exposed: **the board must order stages by the definition, never
by timestamp.** A satisfied `await` is stamped with its *evidence's* time rather than the run
clock (`core.EVIDENCE_TIME_KEY`), so on both real cycles `data_approved` carries an earlier stamp
than the `approval_requested` that asked for it — the approval mail's own `Date` header predates
our request. Sorting by `epoch` renders the process running backwards. There is a check for it.

### Amendment: a conversation is a channel, not a stage kind (2026-12-08)

**The ask.** Put an agent and a Telegram topic between the owner and the reconciler — for *any*
process, not only the invoice. A human should be able to see a draft, say what is wrong in their
own words, see it corrected, and approve, without the shape of the answer being fixed in advance.

The floor this builds on landed the same day: expenses are typed into the approval reply as
`description | amount` rows and read by `lines.from_reply` off the `thread_replies` the gate's
finder records (open question 8, below). That is the proof that the *data* half needs nothing new.
What it does not give is free text, and it does not give a second channel.

**What decides the shape is cadence, not the trip-wires.**

This is a batch tier: the Kopf timer fires hourly, and a run is a pure function of what is
recorded. A conversation is interactive — a human who types a correction expects the redraft in
seconds, not at the top of the next hour. Round-numbering milestones so `core` could re-ask would
satisfy the stage machinery and *still* turn once an hour, so the change that looks obvious does
not actually buy the behaviour being asked for.

So: **a conversation is its own record, driven by its own component at its own cadence, and the
reconciler `await`s its outcome.** Turns accumulate as recorded facts — which is what
`thread_replies` already is, generalised — the driver redrafts at conversation speed, and the
stage machinery is untouched. One stage, one milestone, as before. Trip-wire 1 is not tripped,
because no third kind of stage appears. Trip-wire 8 is not tripped, because nothing branches.

**The seam, stated so it cannot rot:** the conversation driver writes *turns*, the reconciler
writes *milestones*, and neither writes the other's. Two components acting on one cycle is exactly
the second-writer failure this ADR forbids everywhere else; disjoint records are the only thing
keeping it honest.

**Four capabilities, all generic — none of them invoice-shaped:**

1. **A human port** — `tell(...)` / `ask(...)`, with the channel bound at wiring time. A process
   says *ask the human this*; whether that is Gmail or Telegram is a `Services` choice. Naming the
   channel in the YAML would make every definition edit when a channel changes, which is the same
   mistake as hardcoding an event name in framework code.
2. **Push-evidence ingestion** — the inbound half; see trip-wire 7 below.
3. **Structured extraction** — `classify` answers yes/no today. `extract` reads a message into a
   shape the stage declares in its own `signal` block, opaque to `core` exactly as the rest of a
   signal already is. That *is* the agent. It is not a new tier.
4. **Addressing** — which human, which topic, which thread. Implicit today (one mailbox, one user)
   and must become explicit before process #2 exists.

**Trip-wire 7 is tripped, deliberately, and narrowed to its reason.**

A Telegram bot cannot be asked what it missed: there is no history API, and `getUpdates` is a
consume-once offset queue. Evidence can therefore *only* arrive by push — precisely what trip-wire
7 says not to do. The wire is kept, with its reason made explicit: what it protects is not "never
push", it is **never let silence be ambiguous** — the inability to tell "nothing is watching" from
"not yet", which stalls a process in the one way nothing downstream notices.

So the push is accepted and the ambiguity is removed instead. The capture path records its own
liveness, and a finder reading a stale capture **raises** rather than reporting "not yet". That is
the same answer already given for the Gmail query — an unreachable n8n raises instead of looking
like "not approved yet" — arrived at by a different route, because this transport leaves no choice.

If that heartbeat is ever absent, ignored, or merely logged, the wire has been tripped for real.

**Build versus buy, checked rather than assumed (2026-12-08).**

- **n8n's human-in-the-loop approval does not fit, and the reason is structural.** Its Wait node
  "offloads the execution data to the database" and resumes on a per-execution `resumeUrl`: a
  suspended flow with a resume token, which is the precise thing *Reconciliation, not suspension*
  was written to avoid. Adopting it would hand this process's in-flight state back to n8n after
  this tier was built to take it away. It does support Telegram, and that is not enough to change
  the answer.
- **Placet** (a self-hostable approval inbox) is callback-shaped rather than suspending, so it
  avoids n8n's problem — but it keeps its own review store, lists no Telegram channel, and its
  free-text mode runs through its own web UI. It solves a problem we do not have.
- **The conclusion is not "build everything".** No off-the-shelf *orchestrator* fits, because they
  all hold the in-flight state this tier deliberately does not. What is worth taking off the shelf
  is the mechanical half: a Telegram client library rather than hand-rolled Bot API calls, and a
  typed-extraction library (Instructor-style post-validation; PydanticAI only if the agent ever
  needs tools) rather than hand-rolled JSON coaxing — so that *"the model must be able to say I
  don't understand"* is a schema failure rather than a prompt convention.

**What the agent is not allowed to do.** It emits *operations* — add this line, amend that
description — never totals and never conclusions. Arithmetic stays in `money.py`, where `Decimal`
and `AmbiguousAmountError` already refuse to guess. A model returning a number this tier did not
compute is the version of this that silently mis-invoices, and it would not look wrong.

**Re-runnability is unaffected**, which is worth stating because it looks as though it should not
be: an interpretation is recorded as a milestone, so a re-run reads the first reading rather than
asking again. The model is in the path exactly once per fact.

**The honest risk.** `dreamhost_invoice` is still the only process. Every "generic" choice above is
a guess until process #2 exists — this is ADR 0008's trip-wire 5 wearing a new hat, and the
capabilities should be built thin enough that being wrong about them is cheap.

### Amendment: the agent is the counterparty, and it is bought rather than built (2026-12-09)

The amendment above was written before two things were settled, and both change what gets built
rather than why. It stays as it stands — it is the reasoning that was correct with what was known
on the 8th, and the parts it got right are load-bearing: cadence decides the shape, a conversation
is its own record, and trip-wire 7 narrows to "never let silence be ambiguous" rather than "never
push".

**First: the agent is the party the owner talks to, not an interpreter inside an `await`.**

Stated by the owner on 2026-12-09: *"the reconciler and I interact through an agent which I
interact with over Telegram."* The amendment above assumed two parties and one hop — the
reconciler posts, the owner replies, and a model parses the reply into typed operations (the
`extract` capability). That is a parser. The owner's framing is three parties and two hops, and
the difference has teeth:

- a parser never needs to read state; a counterparty does, because *"why 21 days?"* is a question
  about recorded milestones;
- a parser is only reachable while a gate is open; a counterparty is reachable whenever the owner
  opens the topic;
- the reconciler may never touch Telegram at all, which makes "a human port with the channel bound
  at wiring time" the wrong abstraction. There is one counterparty, and it is the agent.

**Second: context has to be recorded, not held.**

The owner's proposal was that the reconciler keeps pushing to Telegram, but *on behalf of* the
agent, so the agent keeps the context. That is right, with one correction: if the agent's context
is a long-lived in-memory conversation, a restart loses the thread and the tier has recreated the
in-flight state trip-wire 3 forbids. The agent must be **stateless between turns** and rebuild its
picture by reading recorded turns — the same property that makes a reconcile a pure function of
recorded milestones, applied one layer out.

It also needs splitting by **who initiated**, not by who sends. A stage-initiated message ("here
is the draft", "here is the PDF") can wait for the hourly pass, because nothing was waiting on it.
A human-initiated one ("actually make it 1,800") cannot. So: one send path, two callers — and the
reconciler owning that path is what makes a dead agent degrade to a plain notification rather than
silence. A process that goes mute because a conversational component crashed is a bad failure; one
that gets briefly less chatty is not.

**Build versus buy, revisited — and the earlier conclusion was right for the wrong scope.**

The amendment above concluded that no off-the-shelf *orchestrator* fits, because they all hold the
in-flight state this tier deliberately does not, and that only the mechanical half was worth taking
off the shelf. That still holds. What it did not consider is that the *conversation component* —
the thing it proposed to build — also exists off the shelf, and is not an orchestrator: it holds
no workflow state at all.

[Hermes Agent](https://github.com/NousResearch/hermes-agent) (Nous Research, MIT, self-hosted)
covers it: a Telegram front end that addresses forum topics by `message_thread_id`, persistent
memory in files and SQLite, MCP servers as tools, and a webhook platform by which an external
system starts an agent run that delivers to the chat. The degraded path is not a separate build —
`deliver_only: true` posts a rendered template verbatim with zero model tokens, on the same route.

**The gap, and why this architecture is what makes it survivable.** A webhook caller receives a
delivery status, never a structured result; the agent answers in chat. For a request/response
system that is disqualifying. This tier does not want a return value — it `await`s a recorded
fact — so the conversation ends by the agent calling an **MCP write tool** that records its
outcome, and the next pass finds it. The property that disqualified n8n's human-in-the-loop (it
suspends and resumes on a held token) is the same property that makes a missing return value
harmless here.

**DEMONSTRATED 2026-12-09.** A minimal MCP server exposing one write tool
(`record_conversation_outcome`, stdio, no dependencies) was registered with Hermes on `vm2592`,
and a conversation driven through Claude Sonnet 5.5 ended by calling it. The write landed — read
back from the file, not taken from the agent's account of itself:

```json
{"cycle_key": "dh_invoice_2026_012", "decision": "approved",
 "operations": [{"action": "add", "description": "Flight to Zurich for board meeting",
                 "amount": "1714.69"},
                {"action": "remove", "description": "Taxi"}],
 "rejected_fields": []}
```

Cycle key, decision, the amount verbatim, the removal preserved — and **no total**, which the
agent volunteered a reason for: *"I didn't pass a total, because the reconciler calculates it."*
The invariant below held because the model respected the contract, not only because the tool
refused to store one. It also flagged, unasked, that the removal matched nothing in the draft and
said why it sent it anyway — counterparty behaviour rather than parsing.

**And webhook-triggered, the same day.** A signed POST to a route created with
`hermes webhook subscribe` returned `202 accepted`, started an agent run, and that run called the
same tool:

```json
{"cycle_key": "dh_invoice_2026_013", "decision": "approved",
 "operations": [{"action": "add", "description": "Train ticket to Bern", "amount": "USD 95.50"}]}
```

So the exact combination this paragraph worried about — *an agent run started by a webhook calls a
write tool, and the caller learns about it out of band* — is demonstrated, not inferred. The
reconciler never needs a return value: it finds the record on its next pass, which is the whole
reason a missing return value was survivable here.

One documented obstacle did not materialise: the webhook toolset is described upstream as limited
to `web_search`, `web_extract`, `vision_analyze` and `clarify`, with more requiring a manual
edit. The MCP tool was reachable from a webhook-started run with no such edit.

**The one defect, and it is the predicted one.** The second run recorded `"amount": "USD 95.50"`
where the human had said `95.50`. `money.parse_amount` strips `$`, `€` and `£` but not a literal
`USD`, so that row would raise `AmbiguousAmountError` on its way onto an invoice. The first run
carried `"1714.69"` cleanly, so it is inconsistent rather than systematic — which is exactly what
"the MCP tool needs schema validation and retry, not trust" was written to cover. The tool's
schema must pin the field, not merely describe it.

Also untested: a conversation that never reaches a decision, context surviving a gateway restart,
and the `deliver_only` fallback. None of those is a no-go — they are costs to weigh.

**The original wording follows, kept because the reasoning is why the test existed:**

**That contract is inferred, not documented**, and it is the one thing the whole three-party shape
rests on. Upstream documents MCP tools and documents webhooks; it does not document that an agent
run started by a webhook reliably calls a write tool, nor how the caller learns it happened. It is
being tested before anything is built on it (task `hermes-fit-test`), and a no-go means the
reconciler posts to Telegram directly and the agent loses the context that was the entire point.

**The four capabilities, revised:**

| from the 8th | now |
| :-- | :-- |
| a human port, channel bound at wiring time | the counterparty is the agent; Telegram is its interface, not ours |
| push-evidence ingestion | **mostly dissolves** — the agent receives the replies, not us |
| structured extraction (`extract`) | **shrinks** — interpretation happens inside the agent |
| addressing | unchanged, and still required before process #2 |

The second row needs care, because it looks like a trip-wire being retired and is not. **The
liveness requirement moves; it does not disappear.** If the gateway is down, the conversation never
resolves and the process waits forever — which is exactly the ambiguity trip-wire 7 narrows to.
The heartbeat now has to point at the gateway rather than at a capture path we own.

**Where it runs: a VPS, not the cluster.** Two reasons, and the second is the one that generalises.
The cluster has no persistent storage at all — no StorageClass, no PVC, already on record as why
the CraftMyPDF n8n node dies on every pod restart — and an agent whose value is remembering things
does not belong there. And an agent must not depend on what it reports about: on the cluster, a
cluster failure would take out the problem and the notification about it together. That is the
second half of the decision that moved the scheduled checks to a VPS.

The host is `vm2592` (4 vCPU, 16 GB, Ceph-backed, idle). Its measured profile carries this
comfortably — fsync p50 4.66 ms, p99 28 ms, PSI io stall 0.121 % of wall — and the one 23-second
stall recorded on 2026-10-25 has since been attributed by DreamHost to a broken network card
rather than to the platform. Installation is an Ansible role behind an AWX job template
(`infra-automation`, `roles/hermes_agent`), because mutation on this estate happens through named
verbs or not at all.

**The invariant, restated for three parties.** The agent composes, converses, and proposes
*operations* — never totals, never conclusions. Arithmetic stays in `money.py`, where `Decimal` and
`AmbiguousAmountError` already refuse to guess. The reconciler writes milestones; the agent writes
turns and outcomes; neither writes the other's. The MCP tool must make minting a milestone
*impossible* rather than merely discouraged, because "the agent was only recording what you
agreed" is precisely how a two-writer rule erodes.

**What would show this was wrong:** the reconciler starting to trust the agent's recorded outcome
for *figures* rather than for *decisions*. The moment a number the tier did not compute reaches an
invoice, the arithmetic has left `money.py` and the agent has stopped being a counterparty and
become an accountant.

### Amendment: a topic's session ends with the instance it served (2026-12-31)

A Telegram topic is long-lived: one per service, never deleted, spanning every month of the work
it carries. A Hermes session is keyed on the topic's thread id, so left alone the session is as
long-lived as the topic, and the agent is handed last month's exchange while it answers about this
month's. The owner's question (2026-12-29): how is the agent kept from being poisoned by old
messages?

**The rule: the topic outlives the instance; the session does not.** When one instance of the work
finishes, the session of the topic that served it is reset, automatically, and the next question
opens a fresh one.

**What triggers it: the reconciler, as its last step for that instance.** One more POST, to a
*reset route* for that topic. A plugin of our own on the agent host (`topic-session-reset`,
`infra-automation` role `hermes_agent`) sees the delivery in Hermes's `pre_gateway_dispatch` hook,
resets the topic's session through the gateway's own `/new` path, and drops the delivery: no model
run, nothing posted in the topic. The reconciler still names a route and nothing else; the thread
id keeps its one copy in the route.

- **"Finished" is read from the record, never from the conversation.** The first user is the
  cleaning timesheet controller (`aware-reconciler`): the pay topic resets once every recapped
  month is paid, the hours topic once every day that was asked about has a value.
- **Once per instance, and "once" is a recorded fact**, written after the POST returns, the same
  order as every other post. The reset goes out in a pass after the owner's answer was recorded,
  never in the same pass as a question.
- **It is at-least-once.** Hermes answers 202 whether or not the plugin acted, so the reconciler
  cannot see a reset happen. A POST that timed out after Hermes acted is repeated on the next pass
  and clears whatever was said in between.
- **Without the plugin the route is silent** (`deliver: log`): a model run whose output goes to the
  log, nothing in the topic.

This is the 2026-12-09 rule cashed in rather than a new one. Context is recorded, not held, so a
session is disposable: what the agent needs for the next instance arrives in the next question,
which is mirrored into the new session.

**What a reset does not do.** It shortens the log the agent is handed each turn. Hermes's memory
files are shared by every topic and survive it, and `session_search` still reaches the old
conversations. Protecting what is *recorded* from a confused agent (a reference per process, one
open process per topic) is a separate direction, set aside and not rejected.

**Accepted cost.** The Hermes install is unpinned and the plugin leans on gateway internals. The
role checks that the plugin is loaded, not that a reset still works, so one that breaks on an
upgrade breaks silently. Accepted by the owner because Hermes is never upgraded by hand.

**Seen, and not yet seen.** Proven on the host in a throwaway topic on 2026-12-30: the reset, and
a mirrored question after it understood with nothing typed in between. Live on 2026-12-31: the
controller reset the pay topic once and did not repeat it. Not yet seen live: a question landing
in a reset session and being understood, and any reset of the hours topic, which has had no
question yet. Never tested: a reset while a turn is running.

**The invoice does not do this yet.** Its closing message lands in General, and resetting General
is not wanted. Once it has a topic of its own, the reset is one more notify stage after
`completion_announced` naming a reset route: a stage and a route, no new code.

## Consequences

- **Positive:** the saga problem is not solved, it is *avoided*. No resume tokens, no correlation
  IDs, no callback endpoint outliving the runtime, no suspended-run state to lose.
- **Positive:** 12 n8n workflows, 79 nodes, 7 webhooks, the Redis keyspace, the namespace-prefix
  flattening, the UUID-as-API contract and the manual `current_invoice_number_digits` gate all
  retire. What survives is one reconciler, a Gmail label rule, and — at least initially — the
  per-cycle extras table.
- **Positive:** process N+1 is a YAML file plus any genuinely new action. `notify`,
  `await_email` and `render_pdf` are written once.
- **Positive:** Aware needs **no runtime change, no new engine, no new topic**. Milestones enter
  through the existing gateway like any other producer.
- **Negative — a new failure domain whose mode is silence.** A reconciler that stops running
  looks exactly like a process that is legitimately waiting. Freshness must be measured, the same
  lesson ADR 0008 records about n8n.
- **Negative — latency is bounded by the poll interval.** Daily is right for an invoice; a
  process needing minutes needs a different trigger, and this design does not provide one.
- **Negative — LLM classification is non-deterministic and will occasionally be wrong.** Mitigated
  by recording evidence and making correction a delete, but not eliminated.
- **Neutral — Prefect's MCP server is read-only.** The [official
  server](https://github.com/PrefectHQ/prefect-mcp-server) (beta) inspects deployments, runs and
  logs; it does not trigger. Useful for debugging a process conversationally, not for driving one.
  Actuation stays on the REST API.
- **Negative — the tier depends on a beta feature of an external service.** Prefect Managed
  Execution is beta and pins us to Prefect's image. Accepted because the fallback is cheap: the
  reconciler is a plain Python function with no Prefect-specific structure, so moving it to GitHub
  Actions or anything else is a change of *caller*, not of design. Keeping the reconciler free of
  Prefect decorators beyond the entry point is therefore a deliberate constraint, not an accident.

## How we will know if this was wrong

1. **A process needs a stage kind that is neither `act` nor `await`.** The binary was too coarse.
2. **Stage actions accumulate process-specific branching.** `ACTIONS` becoming a place where
   `if process == "dreamhost_invoice"` appears means the definition is not carrying enough.
3. **The reconciler starts holding state between runs.** Any persisted cursor, lock or
   high-water-mark means it is not a pure function of recorded events, and the crash-safety
   argument is void.
4. **Classification accuracy is bad enough to need review before every transition.** Then the
   human gate was the wrong thing to remove, and stages should be approve-by-default rather than
   classify.
5. **Process N+1 is not "one YAML file plus maybe one action"** — measured, not assumed. This is
   ADR 0008's trip-wire 5, and it is the one that matters most.
6. **Milestone events pollute the Aware timeline.** If process events need suppressing everywhere
   they are displayed, they may not belong on `raw_sensors` at all.

   **Not tripped, and resolved the other way round (2026-09-03).** The expectation here was
   exclusion — a name filter on `/api/events`. What the timeline actually needed was *altitude*:
   milestones are ordinary raw rows with no lineage, so depth alone buries all eleven in
   `Signals`, and the six that are things which genuinely happened to you (you were asked to
   approve; the money landed; a PDF is waiting for you to submit it) are lifted by
   `logical_levels.json` exactly the way `credit_card_payment` already is. The seed's invoice
   entries are not guesses — four of them were read back out of the real `dashboard_prefs` row,
   where the user had already lifted exactly those by hand before this was built, which is the
   ladder working as designed. The ladder is the mechanism this repo already has for
   "interesting is relative to altitude", and reaching for a filter would have been building a
   second one. Presentation is driven from the generated contract too (`view.ts::processOf`
   strips the `<process>_` prefix to title a milestone), so process #2 is labelled and coloured
   with no code change — and *no* suppression was needed anywhere.
7. **A signal source starts pushing again.** Any n8n workflow with a trigger that deposits
   evidence for a process to find later re-creates the split loop above, and with it the
   inability to tell "nothing is watching" from "not yet".

   **Tripped deliberately, and narrowed (2026-12-08).** A Telegram bot has no history API and
   `getUpdates` is consume-once, so a chat channel can only push. See *a conversation is a channel*
   above. The wire now reads: pushing is allowed where the transport leaves no choice, **provided
   the capture path records its own liveness and a stale capture raises** instead of reporting
   "not yet". A push source whose silence cannot be distinguished from absence still trips it —
   and so does a heartbeat that is merely logged.

   **Moved, not retired (2026-12-09).** With the conversation component bought rather than built,
   the capture path is not ours at all — the agent receives the replies. The heartbeat therefore
   points at *its* gateway. The requirement is unchanged and only its subject moved: a gateway
   that is down means a conversation that never resolves, which is the same silence under a
   different roof.
8. **A `when:` guard appears in a definition.** Conditionals are the symptom that some stage's
   absence is not being handled gracefully; the fix is almost always to let it produce nothing
   rather than to skip it. The Christmas-bonus invoice was the case that would have justified one,
   and it did not need it.

## Alternatives considered

- **Prefect suspension** (`suspend_flow_run` / `wait_for_input`). Native, first-class, and the
  obvious answer for the human gate. Rejected as the *primary* mechanism because it solves step 2
  and not steps 5–7: waiting weeks on an inbound email still needs something to receive that email
  and call the resume API, so the correlation problem returns — now with a suspended run attached
  to it. Reconciliation needs neither. Suspension remains available if a stage ever needs
  sub-hour resumption.
- **n8n Wait nodes.** n8n genuinely is designed for this shape, and a Wait-on-webhook node can
  wait indefinitely. Rejected because it puts the process state back inside n8n — invisible to
  git, invisible to the dashboard, and with the state living in exactly the place ADR 0008's
  boundary rule says decisions must not live.
- **Keep Redis as the process store.** Rejected: Neon already holds every event, and a second
  store means the dashboard cannot see process state without a second reader. The events *are*
  the state.
- **A new Aware engine (`saga_window` or similar).** Rejected on the boundary rule: it would
  invert Aware from a passive observer into an orchestrator that sends email and calls PDF
  services. Engines are windowed detectors over signals; a process is neither windowed nor a
  detection.
- **LLM classification as a capability deriver.** Rejected for the three reasons above. Recorded
  here because it was the initial recommendation in this design conversation and is the more
  obvious placement.
- **A Gmail filter or hand-applied label as the classifier**, per ADR 0008's Stage 1 pattern.
  Cheaper, deterministic, and genuinely correct for coarse routing — but it cannot separate
  *submitted* from *processed*, which is the distinction the process actually turns on.

## Open questions

1. ~~**Execution environment.**~~ **Resolved 2026-08-15: Prefect Cloud on a Managed work pool.
   Re-resolved 2026-09-03: Argo Workflows on the cluster, with Prefect as a daily backstop.**
   Managed Execution bills a 60-second minimum per run against a 30,000s/month workspace limit —
   500 runs — and the hourly advance alone was 744. The correction is worth remembering for its
   shape rather than its subject: with a per-run floor, making the run *faster* saves nothing, so
   only fewer runs help. See *Amendment: scheduling moves to Argo Workflows* above.
2. ~~**Is Prefect earning its place?**~~ **Resolved 2026-08-15: yes, for a narrower reason than
   first given.** Not flow count — a process is a YAML file, so the flow count stays at one. It
   earns its place as a managed cron with observability, secrets and a parameterised manual
   trigger.
3. ~~**Where the code lives.**~~ **Resolved 2026-08-15: this monorepo, `src/reconciler/` beside
   `inference`, definitions in `processes/*.yml`.** See *Where it lives* above — including why
   there must be no `workers/reconciler/`.
4. ~~**Cycle keying vs. Aware's entity keying.**~~ **Resolved 2026-08-15: `user_id` stays the
   entity key; the cycle rides in the body as `cycle_key`.** No definition consumes process
   events, so nothing is ever routed and the collision does not arise. Names must be namespaced.
   See *Cycle identity is a body field* above.
5. ~~**Should Aware derive a `process_cycle` event?**~~ **Resolved 2026-08-15: no.**
   `session_window` keeps one open slot per (user, definition), so two concurrent cycles mispair —
   and the span is a `GROUP BY cycle_key` the dashboard can run directly. See *Why Aware should
   not derive a `process_cycle` event* above.
6. **Who owns the `cycle_key` template?** Partly answered by keying on a sequence rather than a
   month — `dh_invoice_{year}_{seq:03d}` no longer encodes a cadence, and the padding mismatch that
   silently emptied the extras table goes with it. What is still open is where the substituted
   values come from for a process whose cycles are not numbered at all.
7. **Backfill.** The current invoice history exists only as email. Whether past cycles are worth
   reconstructing as process events, or the tier simply starts empty, is unresolved.
8. ~~**Where extra line items live.**~~ **Resolved 2026-12-08: in the approval reply itself.**
   Neither candidate won — not the n8n Data Table, not a Neon table with a dashboard editor. The
   mail that approves the draft carries them, as `description | amount` rows under an `Expenses`
   header, read by `lines.from_reply` from the `thread_replies` the gate's finder records. The
   reversibility predicted here is what made it cheap: it was one producer swapped for another.

   Two things decided it. The table had to be filled in **before** you had seen the draft, which is
   backwards; and a second store is a second place to keep in sync, which per-cycle tables matched
   by name had already failed at silently (`dh_invoice_4_2026` against `dh_invoice_04_2026`). The
   reply has neither failure mode. `ExtrasSource` is deleted with this — a port whose only
   implementation was never wired. n8n stays in the process path as a *transport* (Gmail, SMTP,
   the LLM relay); what leaves is the last place it held process **data**.

   Free text instead of fixed columns is the amendment above, not this.
9. ~~**Should an extra line item be able to arrive late?**~~ **Resolved 2026-08-15: re-run, never
   amend.** See *Correction is re-running, never amending* above.
10. ~~**What is the invoice number, actually?**~~ **Resolved 2026-08-15: a per-year sequence**, and
    the remaining mechanical half — *where the counter lives* — **resolved 2026-08-16: nowhere.**
    There is no counter. `app.next_sequence` reads the sequence back out of the `cycle_key`s
    already recorded and returns `max + 1`, so the tier's defining property holds here too: the
    answer is a function of what has been recorded, not of stored state. Two details worth having
    made explicit by writing it. It reads **keys, not bodies**, which keeps it generic — nothing in
    `app` knows the number is called an invoice number. And it is `max + 1` rather than the first
    free slot, so a gap left by a hand-opened cycle is never reused: a number already on a client's
    invoice must not be minted twice, and a gap is much cheaper than a collision. The serialisation
    caveat stands and is now bounded rather than hypothetical — only the monthly `open` deployment
    and a deliberate manual run can mint one, and they are minutes-long events a human initiates,
    not a loop. A re-run still inherits its voided cycle's number.
11. **How is a void triggered?** It is an event like any other, so the candidates are a reply to
    the approval mail (classified), a control in the dashboard module, or a one-line script. The
    module is the natural home, but that makes voiding unavailable until the module exists.
