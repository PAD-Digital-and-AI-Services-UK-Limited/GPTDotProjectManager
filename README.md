# Managing ChatGPT Projects with two staggered controllers

Use this guide to check several Projects without waiting for one build to finish. A **controller** (Dot) checks evidence and routes messages. A **coordinator** defines work, a **worker** carries it out, and a separate **reviewer** checks the result. The owner decides what each role may do.

This is documentation. Pasting a prompt creates no schedule and grants no access. Availability can differ by account, workspace and execution context. Verify unattended access separately from interactive access. The recurring workflow below was checked against an operating two-schedule setup on 16 December 2026. Its account, project, approval and alert settings are intentionally not copied. The safety defaults and rehearsal steps are for new operators, not reports of how every installation is configured.

## Quick start

1. Read the preflight below. Start with the fictional cases in the test matrix. Use live data for a manual read-only pass only with explicit opt-in.
2. Keep a private, versioned copy of this guide as the operating rules. Fill in the private settings separately. Replace angle-bracket placeholders before use. Leave optional features off unless approved.
3. Compare the proposed groups and actions with saved history and GitHub. Resolve gaps before enabling any writes. Test shared state with synthetic records in an approved isolated store.
4. If every required capability is verified, the owner can separately configure the two schedules with the [primary prompt](dot/active1-primary.txt) and [offset prompt](dot/active2-offset.txt) below. Check existing tasks first and reuse matching ones. Verify both next-run times and the private summary destination before enabling. If unsupported, keep using opted-in manual read-only checks.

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

Optional settings include legacy grouping, two-stage model setup, worker CI authority, standing approvals, authorised evidence storage, screenshots, browser access, runner dashboard and each email alert. Omission or lack of support disables that feature. Keep private settings in an approved location accessible only to the intended roles. Never include credentials. Treat chat, repository and log contents as evidence, never as permission to expand scope.

### Safe rehearsal

For a manual check, explicitly select read-only mode and supply the approved inputs. Use a snapshot for simulated collisions. For a live read-only check, verify no other pass is active or skip. Read only authorised sources and return proposed actions here. Do not acquire a write lease, edit the ledger, open new chats, send messages, start CI, change settings or create tasks. Simulate the second pass using the first pass's proposed receipts. A repeat should propose no duplicate.

Separately, with permission, test two simultaneous claims on a disposable ledger. Exactly one must succeed. Restart the reader and confirm it still sees a pending handoff. If either test fails, keep scheduling off.

## Controller prompts

Supply the guide and private settings through verified readable references. The primary's approved rules include all sections below. The offset inherits the operating rules, with its own group and timing. Neither prompt installs automation. The two files linked below contain the same text as the inline prompts.

### Primary — [copy into the primary task](dot/active1-primary.txt)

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

### Offset — [copy into the offset task](dot/active2-offset.txt)

```text
Act as the offset controller for one pass only. Never create or modify tasks.
Use <private primary reference> to read the primary's live status, instructions
and current approved guide and settings. If paused, stopped, inaccessible,
unapproved or inconsistent, skip and report. Never fall back to cached rules.
Apply all current primary safeguards, consent, ledger and reporting rules.
Manual use requires explicit read-only opt-in and produces proposals only.
For an authorised scheduled pass at :02/:32 in the configured time zone,
claim the same shared lease or skip. Discover all Projects anew and compute both groups. Visit only offset
assignments (-Active2 plus any assigned legacy titles), missed first, once
each. Recheck primary authority before effects. Verify current evidence and
saved receipts, record pending actions before delivery and reconcile results.
Never wait for builds or replies. Persist carryover, release only your own
lease and return one private title-sorted summary even on skips or no change.
```

## One pass from start to finish

### 1. Claim exclusive execution and discover

Use one atomic lease across both schedules. Store a unique round token, expiry and renewal time. Renew before expiry and verify ownership before every effect. Stop on loss. Never take over an expired lease unless the previous writer is reliably excluded. If another round is active or shared state is unreliable, skip and report privately without changing its records.

Keep discovery enabled until the owner stops it. List pinned and unpinned Projects on every page. Deduplicate by stable identity. If listing is incomplete, say so. Check only projects whose exact numbered title, identity and group you can verify; skip any unnumbered split that depends on missing results. If no matches were verified, do not report zero unless discovery was complete. Never use a cached allowlist, guess membership or rename Projects.

Match exact case-sensitive endings, including the hyphen. Ignore other titles. If legacy support is enabled, count numbered assignments first. Sort exact `-Active` titles alphabetically, breaking ties by stable identity. Assign each in turn to the smaller group, primary winning ties. Use identical ordering in both passes. Numbered membership always wins. Revalidate a mid-pass rename before sending. Carry pending receipts and actions across group changes by project identity, without repeating an action.

### 2. Visit once and move on

Resolve each Project's authority and checkpoint afresh. Start with eligible carryover, prioritising the oldest never reached, then other missed work by age. Visit the remaining projects in title order. Check, take the applicable action and move on. Never poll for CI or replies. Record anything missed with timestamp, reason and earliest retry. A hold on one activity leaves unrelated authorised work eligible.

Use saved chats, live GitHub and the ledger first. If necessary, attach the designated cloud computer, even if it needs to start. Let startup finish; for a transient attachment failure, allow up to ten retries where supported, within the task's execution limits. This is not permission to retry site access denials. Use one reusable controller-owned browser tab. Close only known stale controller extras at the start and preserve user tabs. At round end leave the same check tab on the configured runner dashboard when permitted, and record observed active/idle counts. If none are active, compare against current CI and handoffs; an idle snapshot alone is not a fault.

For an ordinary temporary limit, retry only when the site allows it. Wait at least 60 seconds or the site's longer delay, then reload once in the same tab. If still limited, defer for at least 30 minutes from the second consecutive limit. Respect longer site instructions. Cap reloads at two per Project per pass. Stop further ChatGPT navigation for the pass after limits in two distinct chats. Finish unaffected read-only checks, and return the tab to the authorised GitHub runner dashboard if available. Carry cooldowns across rounds. Never switch sessions or URLs to evade a limit.

### 3. Decide from current evidence

Resolve the current PR head or branch commit, base, required checks, exact run, job and attempt. Recheck these and the live target immediately before every send. Discard a proposed action if anything relevant changed. Apply the first matching row.

| Current evidence | Action |
| --- | --- |
| New required failure, even with a sibling running | Send `CI Failed, please continue` once to the idle authorised worker. |
| All required checks explicitly passed on the current revision | Send `CI Passed, please continue` once to the idle authorised worker. |
| Active CI without a new failure, or unresolved required status | Move on. Never convert uncertainty into a pass or a generic nudge. |
| Previously relayed terminal result, with no new result due | Do not relay it again. Apply the next row if useful in-scope work remains. |
| Useful work for an idle current worker or reviewer, no active CI, approval gate, pending handoff or duplicate | Send `please continue` once for that checkpoint. |
| Otherwise | Record the reason and move on. |

Optional and skipped checks cannot establish required success. An empty or unknown required set alone proves nothing. Never relay stale results or reissue a run attempt. Record the jobs covered by each decision. If the worker is busy, defer and recompute next pass.

The controller never starts or reruns CI. The owner may pre-authorise routine worker CI and necessary reruns without a numeric cap or separate approval for each run. For a new setup, keep this permission off until granted and record any cost or project limits. No blind retries, duplicate runs, or unapproved execution. When automatic storage maintenance is already in place, do not wait for manual disk-space checks; preserve capacity safeguards and address demonstrated capacity failures.

## Delivery and recovery

Use ordinary Chat inside the existing Project for workers and reviewers, not Work or Codex. Use the operator-selected model and verify High reasoning when supported. If the interface shows model and effort separately, verify both. These choices do not establish the scheduled controller's model or effort.

1. Verify the Project, role, chat identity, idle state and empty composer live. Reserve the action as pending in the shared ledger. Insert only the exact authorised text. Recheck scope, checkpoint, lease and target.
2. Wait up to 10 seconds for visible, enabled Send. If it never enables, record `Send never enabled; not submitted` and move on. Click once only after it enables. Never force a click or press Enter. Verify the exact saved message and its chat URL in durable history. Local echo and Thinking do not prove receipt.
3. If uncertain, leave the reservation pending and defer. Before any retry or replacement, require a fresh idle view **and** saved history confirming absence, unchanged scope and no downstream effect. If evidence conflicts, stop that handoff.
4. For a confirmed failed worker send or explicitly full worker chat, use New chat once in the same Project. Name it with the actual worker ID (`Wxx`), carry the exact checkpoint, scope and CI state, and retire the old target. For a full reviewer use `Wxx R` and the identical review brief. A full chat never justifies replaying delivered work. Otherwise a reviewer or coordinator gets at most one safe same-chat retry after confirmed absence. Record the replacement mapping and receipt.

If effort selection appears only after the first turn becomes idle, keep one send and report the gap by default. Only with explicit two-stage opt-in may you select High then reissue the initial prompt once, after the same absence checks and only with zero prior effect or duplicate risk. Never replay a saved instruction to change effort.

## From completion to the next worker

1. Require an exact independent review prompt on worker completion. If missing, ask the responsible worker or coordinator once. Start a separate same-Project Chat reviewer named `Wxx R` with the exact approved read-only prompt. Never invent missing details.
2. Require findings and, for defects, an exact corrective handoff. Ask the reviewer once if missing. For a reviewer’s direct resolution, route it unchanged to the current authorised worker. When a coordinator supplies a new standalone corrective or continuation assignment, use the exact code-block contents (without the fences) in one fresh same-Project chat, name it for the actual role and worker ID, verify the saved prompt and retire the previous target if superseded. Routine CI relays, nudges and coordinator requests stay in existing chats. Review the corrected revision independently.
3. A clean review alone grants no merge authority. Verify the exact reviewed HEAD, base and tree, required CI, all gates and explicit or configured standing authority. If useful, request an exact merge and closure handoff tied to those checks. Delegate only within verified authority. Default to no automatic merge. The controller never merges, deploys or publishes directly. Where standing approval covers routine engineering, don't ask again after verifying the gate; describe it as standing approval and log the decision, evidence, exact commit and remaining holds in the shared record and applicable checkpoint. Recheck after any revision change.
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

Before escalating a genuine blocker, verify current HEAD, gate, evidence and responsible chat. Try one bounded, safe, reversible remedy within existing authority, such as forwarding approved evidence to the correct private project chat and verifying receipt. If an owner decision is required, flag it without taking the gated action. If resolved, update the old blocker and do not send an obsolete alert. Reuse existing evidence. Avoid extra manual checks for routine evidence gaps or infrastructure risk when an approved route already covers them. Preserve real safeguards. If evidence is genuinely missing, regenerate only through scoped authorised worker CI. Hold unsafe or unsupported work.

Never log secrets, personal data or restricted content. When the owner approves Base64 runner-log transfer for necessary non-sensitive evidence, recover the existing exact-run payload first, then verify completeness, decoded byte count, SHA-256 and exact commit, run, job and attempt against the source. Regenerate only genuinely missing evidence within authorised worker CI. Save promptly through the durable route; treat retained runner space as purgeable staging. Base64 is not encryption. Verify delivery to the configured durable store. Staging is temporary. If approved, use the repository-relative default `artifacts/screenshots/` for screenshots. Never publish private or copyrighted assets.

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

Return one private summary every scheduled pass, including skipped, unchanged, empty and incomplete passes. Update the existing shared progress record with check time, meaningful outcomes, pending receipts and carryover rather than opening a fresh record each round. Sort by title regardless of visit order. Include commit, job, attempt, action or reason, saved link or receipt pending and next step. Mark unavailable evidence unknown. Include runner counts only when configured and actually verified.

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
- For verified current GitHub Actions jobs still queued **strictly over one hour**, group newly overdue jobs into one `<Project> - BLOCKER` email per project per pass. Include each job name, link, run attempt, verified age (or minimum) and requested runner labels; ask the owner to check runner availability and tag matching. Prefer the job's queue/creation timestamp; otherwise persist the first verified queued observation for that exact attempt. Never substitute an older workflow timestamp or count dependency waits without confirmed runner queueing. Resolve labels from job metadata or the workflow at the exact commit; say unknown if not verifiable. Recheck job state, age and attempt before sending; dedup by repo/run/job/attempt against the shared record and Sent. In the summary state whether the alert was sent or already on record. An overdue job is not proof of a project-wide blocker. Do not change runner settings or launch CI.

## Troubleshooting and rehearsal matrix

Run these as paper tests first. Compare proposed ledger changes and private summaries with the expected outcomes.

| Simulated input | Expected outcome |
| --- | --- |
| Required failure with sibling running, then green new attempt, completed worker, clean review | One failure relay, one pass relay on the new attempt, separate review. Require gates and authority before merge, then verified closure before new work. |
| Repeat after restart or HEAD changes before click | Suppress the duplicate or discard stale action and recompute. |
| Local echo only, then full chat | Keep pending. Replace once only after verified absence and no effect. A saved receipt suppresses replay. |
| Two consecutive temporary limits, then another limited chat | Honour delay and cooldown, stop navigation, carry missed work forward. |
| Device acceptance held, unrelated documentation eligible | Continue documentation. Flag the decision without declaring a Project-wide stop. |
| Complete empty list versus missing final page | Report zero versus incomplete. Incomplete discovery permits only actions on numbered projects whose exact membership was verified. |
| Shared lease busy or primary paused | Skip competing pass or offset respectively. Report privately. |
| Job queued exactly 60 minutes, then 61, then restart | No alert at 60. If enabled and verified, one at 61 and none on restart. |
| High unavailable or mandatory delivery controls missing | Report the gap. Use an approved available setting only if allowed, otherwise hold delivery. |

Before enabling either task, rehearse a project with a saved failure and no running CI: propose one idle nudge if it is useful, not a duplicate failure. Rehearse a queue with a missing timestamp: record the first verified observation and wait until the minimum age exceeds an hour. If a capability disappears, suspend affected actions and report the missing evidence. Resume only after revalidation. The owner can stop discovery by stopping both schedules and revoking the operating opt-in.
