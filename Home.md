# prd-forge PRD

A domain expert knows exactly what their product must do, but what they can write
down is a feature list with no named users, no pass-or-fail criteria and the
technology already chosen. The team cannot build from it, and the expert is asked
the same questions again by each engineer who tries. The users are product
managers who are, or speak for, the domain expert, the engineering leads who
build from what they write, the sponsors who approve it, and the delivery leads
who derive a backlog from it. In October 2025, 98%
of 117 product managers surveyed said they use AI at work, and only 39% had
received job-specific AI training (General Assembly, 6 Nov 2025). A PRD that reads well but cannot be
built from costs more than no PRD at all, because it is believed.

The bet is one outcome: the expert, with no product management training, reaches
an approved PRD in which every section is graded with no blocking defect and
every buildability gap is closed or owned before anyone estimates. We will know it
worked when at least 4 of the 5 pilot PRDs, 80%, pass the buildability review on
first submission by 2027-09-30. The pilot PRDs are the first 5 written with
release 1, between [REL-001](13-Release-plan#rel-001) on 2027-03-31 and 2027-09-30, by people other than the
product's author. The target is provisional until [Q-001](12-Open-questions#q-001) sets the baseline, by
2027-02-28.

## Contents

| Section | Document |
| --- | --- |
| 1 | [Problem and opportunity](1-Problem-and-opportunity) |
| 2 | [Target customer and market](2-Target-customer-and-market) |
| 3 | [Business objectives and success metrics](3-Business-objectives-and-success-metrics) |
| 4 | [Users and personas](4-Users-and-personas) |
| 5 | [User journeys](5-User-journeys) |
| 5 | [Scenarios](5-Scenarios) |
| 6 | [Scope](6-Scope) |
| 7 | [Functional requirements](7-Functional-requirements) |
| 7 | [Wireframes](7-Wireframes) |
| 8 | [Non-functional requirements](8-Non-functional-requirements) |
| 9 | [Constraints](9-Constraints) |
| 10 | [Decision rights and trust rules](10-Decision-rights-and-trust-rules) |
| 11 | [Assumptions, risks and dependencies](11-Assumptions-risks-and-dependencies) |
| 12 | [Open questions](12-Open-questions) |
| 13 | [Release plan](13-Release-plan) |
| 14 | [Glossary](14-Glossary) |
| 15 | [Change log and approvals](15-Change-log-and-approvals) |

## How this document set is numbered

A PRD has **fifteen numbered sections** and this set has **seventeen section
documents**, because section 5 holds two of them, journeys and scenarios, and
section 7 holds two, functional requirements and wireframes. The two section 7
files share the prefix `08`. From section 5 onward, the file prefix and the
section number differ: `07-scope.md` is section 6, and `16-change-log.md` is
section 15. **Every cross-reference in this set
is by section number, never by file number.** Three independent reviewers misread
this, so it is stated here rather than left to be inferred.

## A note on this PRD

This is prd-forge's PRD, written with prd-forge's own conventions. The
requirements in section 7 describe only what a person does and sees, and section
15 records what each version changed.

<!-- prd-forge:details -->

## Details

Every item in this document, with each of its fields.

**Version:** 0.9.0

**Owner:** Richard Hightower

**Stakeholders:**

- Product managers who are, or speak for, the domain expert
- Engineering leads who build from the resulting PRD
- Sponsors who approve the PRD for a release. For this PRD the approver is Richard Hightower, the owner of the place where it is kept, named under [FR-021](7-Functional-requirements#fr-021).
- Delivery leads who run story-mapping workshops

**Created:** 2026-10-23

**Golden thread:** [J-001](5-User-journeys#j-001)

**Primary persona:** [PER-001](4-Users-and-personas#per-001)

**Approvers:** [PER-003](4-Users-and-personas#per-003)

**Summary:**

- **Problem:** A domain expert knows exactly what their product must do, but what they can write down is a feature list with no named users, no pass-or-fail criteria and the technology already chosen. The team cannot build from it, and the expert is asked the same questions again by each engineer who tries.
- **Users:** Product managers who are, or speak for, the domain expert, the engineering leads who build from what they write, the sponsors who approve it, and the delivery leads who derive a backlog from it.
- **Why now:** In October 2025, 98% of 117 product managers surveyed said they use AI at work, and only 39% had received job-specific AI training (General Assembly, 6 Nov 2025). A PRD that reads well but cannot be built from costs more than no PRD at all, because it is believed.
- **Bet:** A domain expert, or a product manager who speaks for one, with no product management training, reaches an approved PRD in which every section is graded with no blocking defect and every buildability gap is closed or owned before anyone estimates.
- **Objective:** [O-001](3-Business-objectives-and-success-metrics#o-001)
- **Measure:** Share of the 5 pilot PRDs that pass the buildability review on first submission, where a pass is the verdict `buildable`, or `buildable with gaps` with every gap closed or owned. The pilot PRDs are written between [REL-001](13-Release-plan#rel-001), on 2027-03-31, and 2027-09-30. Target: 80%, at least 4 of 5, by 2027-09-30, provisional until [Q-001](12-Open-questions#q-001) sets the baseline, by 2027-02-28.

<!-- /prd-forge:details -->
