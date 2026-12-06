# Release verification checklist

## Scope and protection
- [ ] Acceptance criteria are clear.
- [ ] Existing project state inspected.
- [ ] Untracked files and backups preserved.
- [ ] Appropriate checkpoint/backup considered.
- [ ] Required approvals obtained.

## Functionality and quality
- [ ] Essential user journeys tested.
- [ ] Responsive layouts checked.
- [ ] Loading, empty, and error states reviewed.
- [ ] Accessibility basics reviewed.
- [ ] Security and privacy implications reviewed.
- [ ] Performance risks reviewed.

## Engineering evidence
- [ ] Lint run or reason skipped documented.
- [ ] Type check run or reason skipped documented.
- [ ] Tests run or reason skipped documented.
- [ ] Build run or reason skipped documented.
- [ ] Git diff reviewed.
- [ ] Git status reviewed.
- [ ] Secrets not committed.

## Delivery
- [ ] Deployment performed only if authorized.
- [ ] Deployment result verified if performed.
- [ ] Known issues documented.
- [ ] Handover prepared.
- [ ] Final summary distinguishes verified facts from assumptions.

## Final comparison against user-defined quality
- [ ] Current request, approved scope, and acceptance criteria re-read.
- [ ] Relevant prior working agreements and user-provided examples considered.
- [ ] Applicable criteria marked PASS, FAIL, or NOT VERIFIED with evidence.
- [ ] Every safe, in-scope failure fixed and affected checks rerun.
- [ ] Unresolved failures, skipped checks, assumptions, and approvals disclosed.
- [ ] Final report states what was checked and the evidence supporting readiness.

