# Gate Checklist

Use this before moving a work item to the next phase.

## Common Checks

- [ ] Current tracker status and gate were re-queried.
- [ ] Owner AI and Review AI are aligned.
- [ ] Target document/source commit is identified.
- [ ] Evidence path is current.
- [ ] START log exists.
- [ ] Outcome log will be written.
- [ ] Indexes are current.
- [ ] Active handoff inboxes are clean or explicitly blocked.

## Build Readiness

- [ ] Parameter sheet exists or N/A reason recorded.
- [ ] DB-ER/data impact exists or N/A reason recorded.
- [ ] Service interaction diagram exists or N/A reason recorded.
- [ ] Dependency diagram exists.
- [ ] State transition table/diagram exists when lifecycle changes.
- [ ] Acceptance criteria are clear.

## Self Test to Formal Review

- [ ] Self Test evidence exists.
- [ ] Owner-side third-party pre-review exists.
- [ ] All High/Medium/Low findings are fixed or formally resolved.
- [ ] Affected checks were re-run.
- [ ] Review target is frozen by commit/tag.
- [ ] Tracker, evidence, and handoff all name the same target.

## Wiki Close to User Approval

- [ ] Formal review is approved or approval-blocked with explicit non-release blocker.
- [ ] Approval-readiness check passed.
- [ ] Evidence, target wiki, indexes, and logs are synchronized.
- [ ] Completed handoffs are archived.
- [ ] User-visible blockers or follow-up work are linked.

