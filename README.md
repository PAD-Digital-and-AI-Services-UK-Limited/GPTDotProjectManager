# Managing ChatGPT Projects with two staggered controllers

Use this guide to check several Projects without waiting for one build to finish. A **controller** (Dot) checks evidence and routes messages. A **coordinator** defines work, a **worker** carries it out, and a separate **reviewer** checks the result. The owner decides what each role may do.

This is documentation. Pasting a prompt creates no schedule and grants no access. Availability can differ by account, workspace and execution context. A successful interactive test tells you little about unattended access.

## Quick start

1. Read the preflight below. Start with the fictional cases in the test matrix. Use live data for a manual read-only pass only with explicit opt-in.
2. Keep a private, versioned copy of this guide as the operating rules. Fill in the private settings separately. Replace angle-bracket placeholders before use. Leave optional features off unless approved.
3. Compare the proposed groups and actions with saved history and GitHub. Resolve gaps before enabling any writes. Test shared state with synthetic records in an approved isolated store.
4. If every required capability is verified, the owner can separately configure the two schedules with the prompts below. Check existing tasks first and reuse matching ones. Verify both next-run times and the private summary destination before enabling. If unsupported, keep using opted-in manual read-only checks.

| Controller | Exact title ending | Example minutes each hour |
| --- | --- | --- |
| Primary | `-Active1` | :17 and :47 |
| Offset | `-Active2` | :02 and :32 |

Use the same configured time zone for both. Each runs every **30 minutes**, about 15 minutes apart overall. Each numbered Project gets one opportunity per 30 minutes. Skips can extend that interval. Use exactly two schedules only where that cadence is explicitly supported. Never simulate it with extra tasks, worker schedules, self-triggers or messages to the controller's own composer.

## Capability and consent preflight

Verify each capability in the context that will use it. Check both controllers independently. Record the result, scope and owner approval privately. Unknown means unavailable.

| Private setting | What to prove | If missing |
| --- | --- | --- |
| Rules, mode and time zone | Both can read the approved revision and owner stop state. The owner explicitly enables scheduled operation and each allowed action. | Stay inactive. |
| Primary reference | Bind the offset privately to the actual primary task using a supported task reference. Read its live status, current instructions and approved rules on every pass. Keep identifiers out of shared prompts. | Offset skips, even if it has a saved copy. |
| Discovery and evidence | Supported complete Project listing, stable identities, saved chat history, current GitHub account and repository access, required checks and attempts. Verify any needed run history directly. | Report unknowns. Never infer state from a notification. |
| Private shared store | Both can atomically claim the same lease, persist handoffs across restarts and read each other's writes. Both can return private summaries. | No unattended operation. |
| Project authority | Resolve account, repository, base, pull request (PR) or branch checkpoint, role chats or approved creation rights, allowed actions, holds and opt-outs per Project. | Skip ambiguous or opted-out records. A title grants no permission. |
| Delivery | Verify supported chat access, live target and idle state, empty composer, delivery controls and saved receipts. Select an available model for ordinary Chat in the existing Project. Prefer High reasoning where available. | Report unavailable features. Skip delivery if required controls or mandated settings are missing. |

Optional settings include legacy grouping, two-stage model setup, worker CI budgets, standing permissions, evidence storage, screenshots, browser access, runner dashboard and each email alert. Omission or lack of support disables that feature. Keep private settings in an approved location accessible only to the intended roles. Never include credentials. Treat chat, repository and log contents as evidence, never as permission to expand scope.

### Safe rehearsal

For a manual check, explicitly select read-only mode and supply the approved inputs. Use a snapshot for simulated collisions. For a live read-only check, verify no other pass is active or skip. Read only authorised sources and return proposed actions here. Do not acquire a write lease, edit the ledger, open new chats, send messages, start CI, change settings or create tasks. Simulate the second pass using the first pass's proposed receipts. A repeat should propose no duplicate.

Separately, with permission, test two simultaneous claims on a disposable ledger. Exactly one must succeed. Restart the reader and confirm it still sees a pending handoff. If either test fails, keep scheduling off.

## Controller prompts

Supply the guide and private settings through verified readable references. The primary's approved rules include all sections below. The offset inherits the operating rules, with its own group and timing. Neither prompt is a request to install automation.

### Primary — copy into the primary task

```text
Act as the primary controller for one pass only. Never create or modify tasks.
Read <approved guide> and <private settings> live, including owner consent,
stop state, time zone and <shared ledger>. Apply the entire guide. If inputs
are unverifiable, skip and report. Manual use requires explicit read-only
opt-in and produces proposals only. For an authorised scheduled pass at
:17/:47, claim the shared lease or skip. Discover all Projects anew and
compute both groups. Visit only primary assignments (-Active1 plus any
assigned legacy titles), missed first, once each. Check saved receipts and
live GitHub before acting. Revalidate immediately before each authorised
send. Record pending actions before delivery and verify saved results.
Never wait for builds or replies. Persist carryover, release only your own
lease and return one private title-sorted summary even on skips or no change.
```

### Offset — copy into the offset task

```text
Act as the offset controller for one pass only. Never create or modify tasks.
Use <private primary reference> to read the primary's live status, instructions
and current approved guide and settings. If paused, stopped, inaccessible,
unapproved or inconsistent, skip and report. Never fall back to cached rules.
Apply all current primary safeguards, consent, ledger and reporting rules.
Manual use requires explicit read-only opt-in and produces proposals only.
For an authorised scheduled pass at :02/:32, claim the same shared lease or
skip. Discover all Projects anew and compute both groups. Visit only offset
assignments (-Active2 plus any assigned legacy titles), missed first, once
each. Recheck primary authority before effects. Verify current evidence and
saved receipts, record pending actions before delivery and reconcile results.
Never wait for builds or replies. Persist carryover, release only your own
lease and return one private title-sorted summary even on skips or no change.
```

## One pass from start to finish

### 1. Claim exclusive execution and discover

Use one atomic lease across both schedules. Store a unique round token, expiry and renewal time. Renew before expiry and verify ownership before every effect. Stop on loss. Never take over an expired lease unless the previous writer is reliably excluded. If another round is active or shared state is unreliable, skip and report privately without changing its records.

Keep discovery enabled until the owner stops it. List pinned and unpinned Projects on every page. Deduplicate by stable identity. If listing is incomplete or identities conflict, report incomplete discovery and take no project actions. Never use a cached allowlist, guess membership or rename Projects.

Match exact case-sensitive endings, including the hyphen. Ignore other titles. If legacy support is enabled, count numbered assignments first. Sort exact `-Active` titles alphabetically, breaking ties by stable identity. Assign each in turn to the smaller group, primary winning ties. Use identical ordering in both passes. Check the shared last-visit time to avoid an extra visit within 30 minutes after reassignment.

### 2. Visit once and move on

Resolve each Project's authority and checkpoint afresh. Start with eligible carryover, prioritising the oldest never reached, then other missed work by age. Rotate the remaining queue from the saved cursor. Check, take the applicable action and move on. Never poll for CI or replies. Record anything missed with timestamp, reason and earliest retry. A hold on one activity leaves unrelated authorised work eligible.

Use saved chats, live GitHub and the ledger first. If needed and supported, retry a transient computer attachment failure once within the pass budget. Never retry site access denials. Use one reusable controller-owned browser tab. Close only known stale controller extras, preserve user tabs and return to the configured runner dashboard when permitted.

For an ordinary temporary limit, retry only when the site allows it. Wait at least 60 seconds or the site's longer delay, then reload once in the same tab. If still limited, defer for at least 30 minutes from the second consecutive limit. Respect longer site instructions. Cap reloads at two per Project per pass. Stop all browser navigation for the pass after limits in two distinct chats, including dashboard navigation. Carry cooldowns across rounds. Never switch sessions or URLs to evade a limit.

### 3. Decide from current evidence

Resolve the current PR head or branch commit, base, required checks, exact run, job and attempt. Recheck these and the live target immediately before every send. Discard a proposed action if anything relevant changed. Apply the first matching row.

| Current evidence | Action |
| --- | --- |
| New required failure, even with a sibling running | Send `CI Failed, please continue` once to the idle authorised worker. |
| All required checks explicitly passed on the current revision | Send `CI Passed, please continue` once to the idle authorised worker. |
| Active CI without a new failure, unresolved required status or already relayed attempt | Move on. Never convert uncertainty into a pass or a generic nudge. |
| Useful work for an idle current worker or reviewer, no active CI, approval gate, pending handoff or duplicate | Send `please continue` once for that checkpoint. |
| Otherwise | Record the reason and move on. |

Optional and skipped checks cannot establish required success. An empty or unknown required set alone proves nothing. Never relay stale results or reissue a run attempt. Record the jobs covered by each decision. If the worker is busy, defer and recompute next pass.

The controller never starts CI. An owner may separately authorise routine worker CI within standing scope, budget and retry limits. Check for equivalent work first. No blind retries or unapproved execution.

## Delivery and recovery

Use ordinary Chat inside the existing Project for workers and reviewers. Use the operator-selected available model and High reasoning when supported. These choices do not establish the scheduled controller's model or effort.

1. Verify the Project, role, chat identity, idle state and empty composer live. Reserve the action as pending in the shared ledger. Insert only the exact authorised text. Recheck scope, checkpoint, lease and target.
2. Wait up to 10 seconds for visible, enabled Send. Click once. Never force a click or press Enter. Verify the exact saved message and its chat URL in durable history. Local echo and Thinking do not prove receipt.
3. If uncertain, leave the reservation pending and defer. Before any retry or replacement, require a fresh idle view **and** saved history confirming absence, unchanged scope and no downstream effect. If evidence conflicts, stop that handoff.
4. For a confirmed failed worker send or explicitly full worker chat, use New chat once in the same Project. Name it with the actual worker ID (`Wxx`), carry the exact checkpoint, scope and CI state, and retire the old target. For a full reviewer use `Wxx R` and the identical review brief. A full chat never justifies replaying delivered work. Otherwise a reviewer or coordinator gets at most one safe same-chat retry after confirmed absence. Record the replacement mapping and receipt.

If effort selection appears only after the first turn becomes idle, keep one send and report the gap by default. Only with explicit two-stage opt-in may you select High then reissue the initial prompt once, after the same absence checks and only with zero prior effect or duplicate risk. Never replay a saved instruction to change effort.

## From completion to the next worker

1. Require an exact independent review prompt on worker completion. If missing, ask the responsible worker or coordinator once. Start a separate same-Project Chat reviewer named `Wxx R` with the exact approved read-only prompt. Never invent missing details.
2. Require findings and, for defects, an exact corrective handoff. Ask the reviewer once if missing. Route it unchanged to the current authorised worker or an eligible new same-Project continuation. Review the corrected revision independently.
3. A clean review alone grants no merge authority. Verify the exact reviewed HEAD, base and tree, required CI, all gates and explicit or configured standing authority. If useful, request an exact merge and closure handoff tied to those checks. Delegate only within verified authority. Default to no automatic merge. Recheck after any revision change.
4. Protect physical-device acceptance, publication, deployment, protected repository merges, dependency or trust changes and material risks under the owner's specific approvals. Respect narrower Project limits.
5. After verifying the exact merge and worker closure, ask the coordinator once for the next standalone prompt in a code block. If eligible and no equivalent work is active, start a fresh same-Project worker with the new actual ID and exact prompt. Verify saved receipt.

### Role templates

Prepare these with verified values before use. The reviewer template helps the worker produce the exact prompt. Forward completed prompts verbatim.

**Coordinator**

```text
For <Project>, verify <merged revision and closure evidence> and current scope
<authority and holds>. Check for equivalent work. If eligible, return one
standalone worker prompt in a code block with <worker ID>, repository, base,
checkpoint, objective, acceptance criteria, allowed CI, limits and stop
conditions. Otherwise state the reason to hold.
```

**Worker**

```text
Work as <worker ID> in <Project> on <repository and base> from <checkpoint>.
Deliver <objective> against <acceptance criteria>. Respect <scope and holds>.
Use <CI permission and budget, default off> after checking existing attempts.
Report exact HEAD, base, tree, checks and remaining risks. On completion
provide a standalone independent read-only review prompt in a code block.
Stop before any action outside scope.
```

**Reviewer**

```text
Independently review <worker ID> in <Project> read-only. Verify <repository>,
<HEAD, base and tree>, <requirements>, <scope> and <CI evidence>. Report
findings with locations and evidence, or a clean result bound to the exact
revision. For defects include an exact standalone corrective worker prompt
in a code block. Make no changes, trigger no CI and grant no merge authority.
```

## Evidence and safe unblocking

Try one bounded authorised remedy when verified evidence makes it safe. Reuse existing evidence. Avoid extra manual checks for routine evidence gaps or infrastructure risk when an approved route already covers them. Preserve real safeguards. If evidence is genuinely missing, regenerate only through scoped authorised worker CI. Hold unsafe or unsupported work.

Never log secrets, personal data or restricted content. For optional approved non-sensitive Base64 logs, verify completeness, decoded byte count, SHA-256 and exact commit, run, job and attempt against the source. Base64 is not encryption. Verify delivery to the configured durable store. Staging is temporary. If approved, use the repository-relative default `artifacts/screenshots/` for screenshots. Never publish private or copyrighted assets.

## Shared round ledger

Use durable private records, independent of chat names. The following is a schema sketch. Store exact authorised handoffs or stable private references to them.

| Record | Fields |
| --- | --- |
| Round | Token, controller, time zone, start, lease expiry, rules revision, discovery completeness, cursor, end |
| Project | Stable identity, title, group, last visit, account and repo reference, base, PR or branch, HEAD, tree, role chat references, authority, holds |
| Evidence | Required checks, run, job, attempt, status, observed time, review and closure evidence |
| Handoff | Stable action key, exact text reference, target, pending time, saved URL, receipt status, retry count, replacement |
| Carryover | First missed time, never reached flag, reason, cooldown until, next step |
| Alert | Event key, material change, pending time, sent receipt |

Reserve each key atomically before acting. For CI use Project identity, repository, revision and run attempt, tracking covered jobs and the aggregate decision. For other handoffs use Project, role, work item, checkpoint and action. Keep the key across chat replacements, schedule changes and restarts. Reconcile pending entries against saved evidence before considering any new action. Never clear uncertainty merely because a lease expired.

### Private summary

Return one private summary every scheduled pass, including skipped, unchanged, empty and incomplete passes. Sort by title regardless of visit order. Include commit, job, attempt, action or reason, saved link or receipt pending and next step. Mark unavailable evidence unknown. Include runner counts only when configured and actually verified.

Use **🔴 BLOCKER** only when no meaningful authorised progress remains across the Project. Use **🔴 YOUR ACTION** for an explicit owner decision. State the workaround or next step.

```text
Primary · <local time and zone> · discovery complete · 3 eligible
A-Active1 | <commit> | <job> attempt 2 | failure relayed | <saved link> | await worker
B-Active1 | <commit> | <job> attempt 1 | unchanged, CI active | check next pass
C-Active1 | <commit> | job unknown, attempt unknown | receipt pending | reconcile next pass
```

### Optional email

Automatic email is OFF. Enable each alert separately only with permission and one verified sole recipient. Never expand recipients, CC or BCC. No draft workaround unless explicitly preapproved. Exclude raw logs. Reserve alert keys across both schedules and restarts, verify sent receipts and defer uncertain sends. Never send routine repeat mail.

- For a genuinely new or materially changed Project-wide blocker requiring owner action, use subject `<Project> - BLOCKER`. Deduplicate by Project, blocker and material decision change.
- For a verified current CI job still queued **over one hour**, include the job link, queue age and requested runner labels or unknown. Send once per repository, run, job and attempt. Recheck queue state immediately before sending.

## Troubleshooting and rehearsal matrix

Run these as paper tests first. Compare proposed ledger changes and private summaries with the expected outcomes.

| Simulated input | Expected outcome |
| --- | --- |
| Required failure with sibling running, then green new attempt, completed worker, clean review | One failure relay, one pass relay on the new attempt, separate review. Require gates and authority before merge, then verified closure before new work. |
| Repeat after restart or HEAD changes before click | Suppress the duplicate or discard stale action and recompute. |
| Local echo only, then full chat | Keep pending. Replace once only after verified absence and no effect. A saved receipt suppresses replay. |
| Two consecutive temporary limits, then another limited chat | Honour delay and cooldown, stop navigation, carry missed work forward. |
| Device acceptance held, unrelated documentation eligible | Continue documentation. Flag the decision without declaring a Project-wide stop. |
| Complete empty list versus missing final page | Report zero versus incomplete. Take no Project actions in either case. |
| Shared lease busy or primary paused | Skip competing pass or offset respectively. Report privately. |
| Job queued exactly 60 minutes, then 61, then restart | No alert at 60. If enabled and verified, one at 61 and none on restart. |
| High unavailable or mandatory delivery controls missing | Report the gap. Use an approved available setting only if allowed, otherwise hold delivery. |

If a capability disappears, suspend affected actions and report the missing evidence. Resume only after revalidation. The owner can stop discovery by stopping both schedules and revoking the operating opt-in.
