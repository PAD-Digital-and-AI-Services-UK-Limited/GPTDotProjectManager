# ChatGPT Project Coordinator

A GitHub-first workflow for coordinating active ChatGPT Projects with one scheduled Dot. GitHub provides the current pull request, commit, checks and checkpoints. Use ordinary ChatGPT Chat only to request a missing prompt or issue a verified prompt inside its Project.

## Set up

1. Name eligible Projects `<Project Name>-Active`. Match the exact, case-sensitive `-Active` suffix. Discover Projects afresh each round, from both the pinned and unpinned lists, and deduplicate them by Project identity. Ignore every other suffix. The name opts a Project into discovery; it does not grant permission to act.
2. Verify access to the intended GitHub repositories and ChatGPT Projects. Keep repository mappings, owner approvals, blocked actions, a private handoff log and the private reporting destination outside this public repository. Check access from the scheduled environment as well as interactively.
3. Create or update **one hourly Dot schedule** in the owner's timezone. Copy the [task list](dot/project-checks.txt) into its instructions. Do not use an offset schedule, per-worker schedules or messages to the Dot itself. Verify that the schedule is enabled and that its next local run time is correct. An enabled schedule is not proof of a successful run.
4. Use **Instant** only to ask for a prompt. Use **GPT-6.2 Sol · Medium · Standard** to issue work, review, CI-result or authorised closeout prompts. Use ordinary Chat in the existing Project, not Work or Codex. If the required settings aren't available, defer rather than substituting another model.
5. Do a read-only rehearsal before the first unattended round. Confirm the exact Project, PR head, required checks and target role. Test that a repeated round wouldn't duplicate a pending request or a delivered prompt. Never use the rehearsal to start CI, send a prompt or merge a PR.

## What one round does

- Start with eligible Projects carried over from a previous round, then visit the rest once. Check GitHub for the draft or open PR, exact HEAD, required workflow, job and attempt, and latest checkpoint. Don't wait for CI or worker completion.
- Relay a **new required CI failure** once, even if another job is still running. Relay a **pass** only when all required checks passed on the current HEAD. Include enough verified evidence to act without guessing. Never relay stale results, and don't treat skipped or unknown checks as passes.
- If there is **no queued or running CI** and the worker, reviewer and coordinator chats have all stopped, ask that Project's Coordinator in **Instant** for the next work or independent-review prompt. Paused chats count as stopped. Reconcile any earlier paused assignment without duplicating it, and preserve genuine holds. Wait for the completed reply or exact hold. Don't send a generic nudge. If you can't verify the reply, carry the request into the next round instead of asking again.
- Once the prompt is ready, recheck HEAD, activity and approvals. Issue the exact verified prompt once in a fresh same-Project Chat at **6.2 Medium, Standard**. Name it `Wxx` for the actual worker number or `Wxx R` for an independent reviewer. Verify that the exact prompt appears in saved history and that ChatGPT started work before moving on. If you can't verify delivery or start, record the attempt and check it first next round without resending blindly. Review, resolution and merge steps keep their existing gates.
- Report the result privately by Project. Include the role, commit, CI, action or reason for holding, and a saved-chat link where a prompt was sent. For a genuine blocker, send at most one authorised email with the Coordinator link and the specific owner action, and keep checking without repeating the alert. Keep approvals, private URLs and project-specific evidence out of public documentation.

Pause on owner request and stop when no eligible Project has ongoing or planned work. Do not alter unrelated schedules.
