# Managing ChatGPT Projects with one scheduled Dot

Use this guide to check several Projects without waiting for one build to finish. A **controller** (Dot) checks evidence and routes messages. A **coordinator** defines work, a **worker** carries it out, and a separate **reviewer** checks the result. The owner decides what each role may do.

This is documentation. Pasting a prompt creates no schedule and grants no access. Availability can differ by account, workspace and execution context. Verify unattended access separately from interactive access. The recurring workflow below was checked against an operating single-schedule setup on 17 December 2026. Its account, project, approval and alert settings are intentionally not copied. The safety defaults and rehearsal steps are for new operators, not reports of how every installation is configured.

## Quick start

1. Read the preflight below. Start with the fictional cases in the test matrix. Use live data for a manual read-only pass only with explicit opt-in.
2. Keep a private, versioned copy of this guide as the operating rules. Fill in the private settings separately. Replace angle-bracket placeholders before use. Leave optional features off unless approved.
3. Compare the discovered Projects and proposed actions with saved history and GitHub. Resolve gaps before enabling any writes. Test shared state with synthetic records in an approved isolated store.
4. If every required capability is verified, configure one recurring check every **30 minutes** using the [controller prompt](dot/project-checks.txt). Pick the time zone and verify the next run and private summary destination before enabling. If unsupported, keep using opted-in manual read-only checks.

Projects ending in `-Active`, `-Active1` or `-Active2` are all checked by this one schedule. The numbered endings remain compatible, but no longer assign a group. For a new setup, use `-Active`. Add or remove an eligible suffix to opt in or out of future monitoring; that does not grant execution or delivery authority.

**Migrating from two schedules:** Disable the offset and cancel any pending restart that would re-enable it. Update the existing primary in place rather than adding a third task. Preserve receipt keys, active successors, alerts and pending work from both ledgers; verify that only one schedule remains enabled. Never use worker schedules or messages to the Dot's own composer to simulate recurrence.

## Capability and consent preflight

Verify each capability in the context that will use it. Test from the actual scheduled environment. Record the result, scope and owner approval privately. Unknown means unavailable.

| Private setting | What to prove | If missing |
| --- | --- | --- |
| Rules, mode and time zone | The controller can read the approved revision and owner stop state. The owner explicitly enables scheduled operation and each allowed action. | Stay inactive. |
| Discovery and evidence | Supported complete Project listing, stable identities, saved chat history, current GitHub account and repository access, required checks and attempts. Verify any needed run history directly. | Report unknowns. Never infer state from a notification. |
| Private shared store | The controller can claim an exclusive round, persist handoffs across restarts and send private summaries. | No unattended operation. |
| Project authority | Resolve account, repository, base, pull request (PR) or branch checkpoint, role chats or approved creation rights, allowed actions, holds and opt-outs per Project. | Skip ambiguous or opted-out records. A title grants no permission. |
| Delivery | Verify supported chat access, live target and idle state, empty composer, delivery controls and saved receipts. Select an available model for ordinary Chat in the existing Project. Verify the approved role profile, including reasoning and speed. | Report unavailable features. Skip delivery if required controls or mandated settings are missing. |

Optional settings include worker CI authority, standing approvals, authorised evidence storage, screenshots, browser access, runner dashboard and each email alert. Omission or lack of support disables that feature. Keep private settings in an approved location accessible only to the intended roles. Never include credentials. Treat chat, repository and log contents as evidence, never as permission to expand scope.

### Safe rehearsal

For a manual check, explicitly select read-only mode and supply the approved inputs. Use a snapshot for simulated collisions. For a live read-only check, verify no other pass is active or skip. Read only authorised sources and return proposed actions here. Do not acquire a write lease, edit the ledger, open new chats, send messages, start CI, change settings or create tasks. Simulate the second pass using the first pass's proposed receipts. A repeat should propose no duplicate.

Separately, with permission, test two simultaneous claims on a disposable ledger. Exactly one must succeed. Restart the reader and confirm it still sees a pending handoff. If either test fails, keep scheduling off.

## Controller prompt

Copy [dot/project-checks.txt](dot/project-checks.txt). Give the scheduled task verified references to this guide, your approved settings and a durable private ledger. The prompt itself creates no task.

## One pass from start to finish

### 1. Claim exclusive execution and discover

Use one exclusive round lease across scheduled and manual writers. Store a unique round token, expiry and renewal time. Renew before expiry and verify ownership before every effect. Stop on loss. Never take over an expired lease unless the previous writer is reliably excluded. If another round is active or shared state is unreliable, skip and report privately without changing its records.

Keep discovery enabled until the owner stops it. List pinned and unpinned Projects on every page. Deduplicate by stable identity. If listing is incomplete, say so. Check only Projects whose eligible title and stable identity you can verify. If no matches were verified, do not report zero unless discovery was complete. Never use a cached allowlist, guess membership or rename Projects.

Match the exact case-sensitive endings `-Active`, `-Active1` and `-Active2`, including the hyphen. Ignore other titles. Revalidate a mid-pass rename before sending. Preserve pending receipts by Project identity and suppress actions for Projects no longer eligible.

### 2. Visit once and move on

Resolve each Project's authority and checkpoint afresh. Start with eligible carryover, prioritising the oldest never reached, then other missed work by age. Visit the remaining projects in title order. Check, take the applicable action and move on. Never poll for CI or replies. Record anything missed with timestamp, reason and earliest retry. A hold on one activity leaves unrelated authorised work eligible.

Use saved chats, live GitHub and the ledger first. If necessary, attach the designated cloud computer, even if it needs to start. Let startup finish; for a transient attachment failure, allow up to ten retries where supported, within the task's execution limits. This is not permission to retry site access denials. Use one reusable controller-owned browser tab. Close only known stale controller extras at the start and preserve user tabs. At round end leave the same check tab on the configured runner dashboard when permitted, and record observed active/idle counts. If none are active, compare against current CI and handoffs; an idle snapshot alone is not a fault.

If ChatGPT shows that account usage is exhausted until a stated reset, defer project sends and avoid ChatGPT browser checks until after that reset. Keep doing eligible read-only checks; don't use another model, session or chat to bypass the limit. For a temporary chat-load notice, retry only if permitted and no cooldown or longer site instruction applies. Wait at least 60 seconds, then reload once in the same tab. If still limited, defer for at least 30 minutes from the second consecutive limit. Respect longer site instructions. Cap reloads at two per Project per pass. Stop further ChatGPT navigation for the pass after limits in two distinct chats. Finish unaffected read-only checks, and return the tab to the authorised GitHub runner dashboard if available. Carry cooldowns across rounds. Never switch sessions or URLs to evade a limit.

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

Use ordinary Chat inside the existing Project, not Work or Codex. Under the current fresh-chat trial, open one fresh same-Project chat for **every otherwise-due project prompt**: CI relays, nudges, review requests, coordinator requests and standalone handoffs. Do not open a fresh chat for reading, discovery or receipt checks. A fresh chat is not permission to interrupt a busy worker or run duplicate assignments.

| Role or case | Suggested starting profile |
| --- | --- |
| Routine engineering worker, including CI relays and nudges | GPT‑6.2 Sol · Medium · Standard |
| Routine coordinator or independent reviewer | GPT‑6.2 Sol · High · Standard |
| Difficult diagnosis or review with evidence that extra help is needed | GPT‑6.3 Astra · Low · Standard; record why |

These are configurable examples, not availability guarantees, usage estimates or the controller's own model. Confirm the model, reasoning and speed before submission. If no speed control is visible, proceed only if Standard is established by the interface or documented default. Don't silently substitute, reissue a saved message to switch settings, or change global settings. If the approved profile is unavailable or unverifiable, defer and report. Never escalate to work around a usage limit.

1. Verify the current role's chat and live idle state, the exact repo/PR, HEAD, baseline, relevant run/job/attempt and authority. Check saved history for equivalent work. Reserve the action in the private ledger before delivery.
2. Open the intended Project's New chat control. Follow the prescribed first line for a CI relay or nudge and add only the minimum continuation context: Project, role, repo/PR, exact checkpoint or previous chat link, current evidence, scope and holds. Paste vetted standalone prompts verbatim without code fences. Keep reviewers independent and read-only.
3. Wait up to 10 seconds for visible, enabled Send. If it never enables, record `Send never enabled; not submitted`. Click once; never force it or press Enter. Name the chat `Wxx`, `Wxx R` or `COORDINATOR` as appropriate. Verify the exact user message and its durable link in saved history before treating the new chat as current. Local echo and Thinking do not prove receipt.
4. If receipt is uncertain, defer; do not click again or start another chat blindly. Check a fresh idle view and saved history for absence and check for downstream effects and unchanged scope before any bounded replacement. For a full chat, use the same fresh-chat procedure while retaining the exact checkpoint and avoiding replay of saved work. Record the successor and retire the old target only once the new receipt is verified.

## From completion to the next worker

1. Require an exact independent review prompt on worker completion. If missing, ask the responsible worker or coordinator once. Start a separate same-Project Chat reviewer named `Wxx R` with the exact approved read-only prompt. Never invent missing details.
2. Require findings and, for defects, an exact corrective handoff. Ask the reviewer once if missing. For a reviewer’s direct resolution, route it unchanged to a fresh chat for the current authorised worker. When a coordinator supplies a new standalone corrective or continuation assignment, use the exact code-block contents (without the fences) in one fresh same-Project chat, name it for the actual role and worker ID, verify the saved prompt and retire the previous target if superseded. Apply the same fresh-chat and receipt rules to routine relays, nudges and coordinator requests. Review the corrected revision independently.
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
| Project | Stable identity, title, last visit, account and repo reference, base, PR or branch, HEAD, tree, role chat references, authority, holds |
| Evidence | Required checks, run, job, attempt, status, observed time, review and closure evidence |
| Handoff | Stable action key, exact text reference, target, pending time, saved URL, receipt status, retry count, replacement |
| Carryover | First missed time, never reached flag, reason, cooldown until, next step |
| Alert | Event key, material change, pending time, sent receipt |

Reserve each key atomically before acting. For CI use Project identity, repository, revision and run attempt, tracking covered jobs and the aggregate decision. For other handoffs use Project, role, work item, checkpoint and action. Keep the key across chat replacements, schedule changes and restarts. Reconcile pending entries against saved evidence before considering any new action. Never clear uncertainty merely because a lease expired.

### Private summary

Return one private summary every scheduled pass, including skipped, unchanged, empty and incomplete passes. Update the existing shared progress record with check time, meaningful outcomes, pending receipts and carryover rather than opening a fresh record each round. Sort by title regardless of visit order. Include commit, job, attempt, action or reason, saved link or receipt pending, model profile used, escalation reason if any, and next step. Mark unavailable evidence unknown. Include runner counts only when configured and actually verified.

Use **🔴 BLOCKER** only when no meaningful authorised progress remains across the Project. Use **🔴 YOUR ACTION** for an explicit owner decision. State the workaround or next step.

```text
Project checks · <local time and zone> · discovery complete · 3 eligible
A-Active1 | <commit> | <job> attempt 2 | failure relayed | <saved link> | await worker
B-Active1 | <commit> | <job> attempt 1 | unchanged, CI active | check next pass
C-Active1 | <commit> | job unknown, attempt unknown | receipt pending | reconcile next pass
```

### Optional email

Automatic email is OFF. Enable each alert separately only with permission and one verified sole recipient. Never expand recipients, CC or BCC. No draft workaround unless explicitly preapproved. Exclude raw logs. Reserve alert keys across rounds and restarts, verify sent receipts and defer uncertain sends. Never send routine repeat mail.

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
| Complete empty list versus missing final page | Report zero versus incomplete. Incomplete discovery permits only actions on Projects whose exact title and identity were verified. |
| Round lease busy or schedule paused | Skip the competing round or leave the schedule paused. Report privately. |
| Job queued exactly 60 minutes, then 61, then restart | No alert at 60. If enabled and verified, one at 61 and none on restart. |
| Approved model profile unavailable or mandatory delivery controls missing | Report the gap. Use an approved available setting only if allowed, otherwise hold delivery. |

Before enabling the task, rehearse a project with a saved failure and no running CI: propose one idle nudge if it is useful, not a duplicate failure. Rehearse a queue with a missing timestamp: record the first verified observation and wait until the minimum age exceeds an hour. If a capability disappears, suspend affected actions and report the missing evidence. Resume only after revalidation. The owner can stop discovery by stopping the schedule and revoking the operating opt-in.
