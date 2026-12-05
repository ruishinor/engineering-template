# Lessons learned

These are reusable lessons adapted from previous engineering work, not claims that this new project has already experienced failures or demonstrated improvements.

| Failure pattern | Retained practice |
| --- | --- |
| Repeated work from stale state | Inspect live refs, actual checks and existing work before changing anything. |
| One-error-per-push remediation | Inspect the affected source and test family; preflight relevant inputs and consumers together. |
| Accidental data or draft loss | Preserve recoverable work and verify restore/retry at relevant boundaries. |
| Ambiguous remote writes | Read back state before another mutation. |
| Tests passing but users blocked | Check real task behavior and meaningful failure modes, not only assertions or screenshots. |
| False completion claims | Separate implementation, validation, merge and release; record actual evidence and limits. |
| Excessive deployments | Use CI for routine changes, consolidate preview and production releases, respect quota holds. |
| Governance becoming its own product | Keep the ordinary path small; add infrastructure only when a real recurring need justifies it. |

Green Core exposed three repeatable failure modes. A probe stub retained an old field list, a browser test's request interception never ran, and parallel tests raced to create one shared fixture. The fixes were to use real exports in the probe, check that fault injection ran, and create the shared fixture once before parallel workers start. The parallel jobs shortened feedback while the post-merge run still caught an intermittent browser failure. Use the controls in [Verify](../.agents/skills/verify-change/SKILL.md) and [Recurring failure](../.agents/playbooks/recurring-failure.md) if those failure modes apply. [Corrective iterations](https://github.com/ruishinor/green-core/pull/162) · [Worker experiment](https://github.com/ruishinor/green-core/pull/163) · [Post-merge result](https://github.com/ruishinor/green-core/actions/runs/47559482754).

ProgressPal binds review and certification to the tested tree and authenticates evidence before reusing a comprehensive PR run. Keep the existing [Ship](../.agents/skills/ship-change/SKILL.md) equivalence rules. The certificate machinery is justified only when repeated certification is costly, the inputs and results can be authenticated, and the project can retain its required gates and fresh checks. [ProgressPal release validation at `0e8ab4c`](https://github.com/ruishinor/ProgressPal/blob/0e8ab4cd8915851fe59ca08ba894ef6c7eaad4a4/docs/ci.md).

For new lessons, record the observed event and source, causal mechanism (or uncertainty), correction, verification and remaining limit. Prefer one durable actionable change over repeated retrospective documents. Revisit a rule when it creates unnecessary work or no longer addresses the actual problem.
