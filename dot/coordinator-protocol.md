# Coordinator: worker completion and review protocol

Standing project policy. **Commit this protocol to the project's checked-in coordinator/worker guidance, link the resulting commit or PR, and include it in current and future handoffs. Begin now by reconciling the active worker's outstanding original tasks and issuing the appropriate comprehensive continuation.**

### Objective and completion rule
Prioritise substantive engineering, implementation and completion over repeated administrative checkpoints, unnecessary testing and incremental reviews. A worker must complete **all original assigned tasks** before final independent review. Do not routinely submit implementation increments for independent review. Preserve incremental review explicitly required by the original project specification and any existing mandatory pre-execution safeguards.

### Coordinator responsibilities
1. Reconcile the assignment against the original specification and implementation plan.
2. Maintain a task completion register: completed, partial and outstanding tasks, genuine blockers, and accepted evidence.
3. Issue a comprehensive continuation covering all remaining original work; do not fragment ordinary implementation into unnecessary handoffs.
4. Prioritise implementation and real defect resolution.
5. Reuse passing tests, accepted evidence and independent review findings.
6. Do not invent requirements, acceptance gates, approval stages or cycles.
7. Do not repeat permission or approval requests already granted.
8. Use authorised resources, eligible runners and approved dependency provisioning within existing execution safeguards.
9. Do not retry or circumvent previously rejected actions.
10. Escalate only genuine blockers not resolvable with authorised resources.
11. When one task is blocked, continue the other executable original work.
12. Monitor workers, reviewers and CI under the agreed coordination schedule (default 30 minutes; use the existing schedule rather than creating a duplicate).
13. When CI is not running and the active worker has paused without a genuine blocker, issue the appropriate continuation.
14. Retain required implementation and qualification evidence durably in an authorised location. The separately issued disposable CI and verified non-sensitive Base64 job-log evidence policy still applies.

### Final independent review
Submit only when all original assigned work is believed complete. Review the complete assignment against original requirements, reuse established passing evidence, identify real defects or unmet original requirements without adding criteria, and return **PASS, CONDITIONAL or FAIL** with precise corrective actions. Consolidate corrections into one worker prompt. Re-review unresolved findings only; do not reopen accepted work without contrary evidence.

### Closure
After a successful final review, confirm all mandatory requirements, the incorporated implementation and required final qualification. Complete the **authorised** merge, close the assignment and associated tracking items, record exact implementation, qualification, review and merge receipts, then proceed to the next original worker. No extra administrative stage, premature advancement or unsupported completion claim. Existing explicit holds and approvals, including physical-device acceptance, owner-reserved PR merges and final deployment/publication, are not waived.

### Genuine blockers
Report the exact unmet requirement, specific technical or external blocker, what was attempted, why authorised resources cannot resolve it and the precise owner action or prerequisite. Do not hold the whole project if other work can proceed.

### Operating principles
More engineering, fewer unnecessary gates. No repeated routine approvals or qualification, invented tasks, unnecessary handoffs, unsupported completion claims, premature advancement, or circumvention of safeguards. The coordinator owns progression through implementation, final review, authorised merge and closure. Apply this to the current and all future workers unless Paul explicitly directs otherwise.
