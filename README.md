# ChatGPT Project Coordinator

A GitHub-first workflow for coordinating active ChatGPT Projects with one scheduled Dot. GitHub provides the current pull request, commit, checks and checkpoints. Use ordinary ChatGPT Chat to request missing handoffs and issue verified prompts inside their Projects.

## Set up

1. Name eligible Projects `<Project Name>-Active`. Match the exact, case-sensitive `-Active` suffix. Discover Projects afresh each round, from both the pinned and unpinned lists, and deduplicate them by Project identity. Ignore every other suffix. The name opts a Project into discovery; it does not grant permission to act.
2. Verify access to the intended GitHub repositories and ChatGPT Projects. Keep repository mappings, owner approvals, blocked actions, a private handoff log and the private reporting destination outside this public repository. Check access from the scheduled environment as well as interactively.
3. Create or update **one Dot schedule that runs every 30 minutes** in the owner's timezone. Copy the [task list](dot/project-checks.txt) into its instructions. Do not use an offset schedule, per-worker schedules or messages to the Dot itself. Verify that the schedule is enabled and that its next local run time is correct. An enabled schedule is not proof of a successful run.
4. Use **Instant** only to ask for a prompt. Use **GPT-6.2 Sol · Medium · Standard** to issue work, review, CI-result or authorised closeout prompts. Use ordinary Chat in the existing Project, not Work or Codex. If the required settings aren't available, defer rather than substituting another model.
5. Do a read-only rehearsal before the first unattended round. Confirm the exact Project, PR head, required checks and target role. Test that a repeated round wouldn't duplicate a pending request or a delivered prompt. Never use the rehearsal to start CI, send a prompt or merge a PR.

## What one round does

- Start with eligible Projects carried over from a previous round, then visit the rest once. Check GitHub for the draft or open PR, exact HEAD, required workflow, job and attempt, and latest checkpoint. Don't wait for CI or worker completion.
- Relay a **new required CI failure** once, even if another job is still running. Relay a **pass** only when all required checks passed on the current HEAD. Include enough verified evidence to act without guessing. Never relay stale results, and don't treat skipped or unknown checks as passes.
- If there is **no queued or running CI** and the worker, reviewer and coordinator chats have all stopped, ask that Project's Coordinator in **Instant** for the next work or applicable independent-review prompt if no current, authorised continuation is ready. Paused chats count as stopped. Reconcile any earlier paused assignment without duplicating it, and preserve genuine holds. Wait for the completed reply or exact hold. Don't send a generic nudge. If you can't verify the reply, carry the request into the next round instead of asking again.
- If GitHub confirms all relevant runners are idle, explicitly recheck each eligible Project's latest worker, reviewer and Coordinator prompts. When a stopped worker or reviewer has an unfinished, authorised next step, issue one comprehensive “Please continue” covering the worker’s remaining authorised original work and citing current evidence. Otherwise use the Coordinator handoff path. Do not repeat an unchanged continuation, interrupt active work or override a hold.
- Once the prompt is ready, recheck HEAD, activity and approvals. Issue the exact verified prompt once in a fresh same-Project Chat at **6.2 Medium, Standard**. Name it `Wxx` for the actual worker number or `Wxx R` for an independent reviewer. Verify that the exact prompt appears in saved history and that ChatGPT started work before moving on. If you can't verify delivery or start, record the attempt and check it first next round without resending blindly. Keep the current worker moving until its entire original assignment is ready for final independent review.
- Report the result privately by Project. Include the role, commit, CI, action or reason for holding, and a saved-chat link where a prompt was sent. For a genuine blocker, send at most one authorised email with the Coordinator link and the specific owner action, and keep checking without repeating the alert. Keep approvals, private URLs and project-specific evidence out of public documentation.

## Finish the whole worker assignment

Maintain a task register against the original specification and plan: complete, partial, outstanding, genuinely blocked, and the accepted evidence for each. Continue all other executable work when one task is blocked. Submit for final independent review only when all original assigned work is believed complete. Review individual increments only when the original specification explicitly requires it. The final reviewer assesses the whole assignment against its original criteria, reuses accepted evidence, and returns PASS, CONDITIONAL or FAIL with precise findings. Send one consolidated correction if needed, then review only unresolved findings.

After a successful final review, verify incorporation and mandatory final qualification. Complete the authorised merge and close the worker and its tracking items. Keep exact implementation, CI, review and merge receipts. Before issuing the next worker’s prompt, verify in GitHub that the preceding worker was actually merged into the intended target and confirm the resulting baseline. A green check, review pass or closed-but-unmerged PR is not a merge.

## Provision CI and retain evidence

Provision required software, toolchains and dependencies inside eligible, authorised CI jobs. Use isolated, job-owned containers or VMs where appropriate. A missing preinstalled dependency or unavailable local development tool is not a blocker when the job can supply it. Run the minimum applicable original tests, reuse passing evidence, and keep real physical-device tests separate. Preserve existing authorisation, runner security and execution safeguards; do not retry or bypass rejected actions.

Retain non-sensitive evidence durably in approved locations, including exact runner logs. Record the commit, run, job and attempt; for evidence encoded in Base64, verify completeness, byte length and SHA-256. Do not log secrets or personal data. Durable runner logs can provide evidence without a duplicate upload. Ask Coordinators to record applicable standing guidance in their repository’s contributor or CI instructions via the authorised process, then verify the file and commit or PR separately from message delivery.

## Pause and resume

Pause on owner request. When a usage notice gives an explicit reset time, pause recurring checks and schedule exactly one dated restart at that time. Verify the reset, honour any newer owner direction, and restore the original 30-minute cadence without duplicate catch-up runs. Do not publish live pause times or private rollout details. Stop when no eligible Project has ongoing or planned work; leave unrelated schedules unchanged.
