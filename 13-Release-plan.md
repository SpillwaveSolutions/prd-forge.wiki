# Release plan

![The release line](prd-forge/release-line.png)

| ID | Release | Stages | Target |
| --- | --- | --- | --- |
| [REL-001](13-Release-plan#rel-001) | Single-expert PRD authoring | [ST-001](5-User-journeys#st-001)..[ST-006](5-User-journeys#st-006) | 2027-03-31 |
| [REL-002](13-Release-plan#rel-002) | Backlog derivation | [ST-009](5-User-journeys#st-009), [ST-007](5-User-journeys#st-007), [ST-008](5-User-journeys#st-008) | 2027-06-30 |
| [REL-003](13-Release-plan#rel-003) | More than one author | none | none |

## Why this order

[REL-001](13-Release-plan#rel-001) is exactly the release line in section 6. It is the smallest release in
which anyone gets anything: an expert reaching an approved PRD with its buildability review.

[REL-002](13-Release-plan#rel-002) is deferred rather than cut because the PRD [REL-001](13-Release-plan#rel-001) produces already has
to carry everything a backlog needs, and [FR-012](7-Functional-requirements#fr-012) checks precisely that. Deferring the
derivation costs nothing; deferring what it needs would have cost a rewrite.

[REL-003](13-Release-plan#rel-003) waits for evidence that one author's path works at all. Building for two
authors before one is proven would be building on [A-001](11-Assumptions-risks-and-dependencies#a-001) and [A-002](11-Assumptions-risks-and-dependencies#a-002) before either is
tested.

## How you know each release worked

[REL-001](13-Release-plan#rel-001) exits when the pilot PRDs meet the three objective targets in section 3:
at least 4 of the 5 pilot PRDs, 80%, pass the buildability review on first
submission, the median reaches
approval in under 5 working days, and 95% of `must` requirements are testable as
written. [REL-002](13-Release-plan#rel-002) exits when every derived story names its requirement and a
delivery lead runs a workshop from the backlog without re-deriving it.

Both target dates are indicative, not committed. The schedule problem below is
the reason.

## The schedule problem, stated plainly

[REL-001](13-Release-plan#rel-001) targets 2027-03-31. [D-002](11-Assumptions-risks-and-dependencies#d-002) and [D-003](11-Assumptions-risks-and-dependencies#d-003) in section 11, the ten observed
experts and the three engineering leads, are due by 2027-01-31 and are only
*requested*. The questions they answer are due by 2027-02-28, a month before
[REL-001](13-Release-plan#rel-001), so [REL-001](13-Release-plan#rel-001) can use what they find. If either slips, [REL-001](13-Release-plan#rel-001) moves or
ships knowingly as an experiment. [Q-019](12-Open-questions#q-019) decides whether the date holds, [Q-022](12-Open-questions#q-022)
decides what happens if it does not, and Richard Hightower decides both by
2027-01-31.

[REL-002](13-Release-plan#rel-002) carries no requirements yet. Section 7 holds none for [ST-007](5-User-journeys#st-007), [ST-008](5-User-journeys#st-008), or
[ST-009](5-User-journeys#st-009), and they are written when [REL-002](13-Release-plan#rel-002) is planned.

## Not in this section, deliberately

No tasks, no estimates, no sizing, no team assignments, and no technology
milestone. Those come from engineering design and iteration planning.

<!-- prd-forge:details -->

## Details

Every item in this document, with each of its fields.

**Roadmap link:** none yet

### REL-001

**Name:** Single-expert PRD authoring

**Outcomes:**

- An expert with no product training, a domain expert or a product manager who speaks for one, can take one product idea to an approved PRD. Only the sponsor's decision at [ST-006](5-User-journeys#st-006) happens outside the product.
- The expert can see, before anyone estimates, which parts of their own PRD a development team could not build from.
- A sponsor can see what they are approving, what is still open, and who decides each open question, in one document.

**Journey stages:** [ST-001](5-User-journeys#st-001), [ST-002](5-User-journeys#st-002), [ST-003](5-User-journeys#st-003), [ST-004](5-User-journeys#st-004), [ST-005](5-User-journeys#st-005), [ST-006](5-User-journeys#st-006)

**Requirements:** [FR-001](7-Functional-requirements#fr-001), [FR-002](7-Functional-requirements#fr-002), [FR-003](7-Functional-requirements#fr-003), [FR-004](7-Functional-requirements#fr-004), [FR-005](7-Functional-requirements#fr-005), [FR-006](7-Functional-requirements#fr-006), [FR-007](7-Functional-requirements#fr-007), [FR-008](7-Functional-requirements#fr-008), [FR-009](7-Functional-requirements#fr-009), [FR-010](7-Functional-requirements#fr-010), [FR-011](7-Functional-requirements#fr-011), [FR-012](7-Functional-requirements#fr-012), [FR-013](7-Functional-requirements#fr-013), [FR-014](7-Functional-requirements#fr-014), [FR-015](7-Functional-requirements#fr-015), [FR-016](7-Functional-requirements#fr-016), [FR-017](7-Functional-requirements#fr-017), [FR-018](7-Functional-requirements#fr-018), [FR-019](7-Functional-requirements#fr-019), [FR-020](7-Functional-requirements#fr-020), [FR-021](7-Functional-requirements#fr-021)

**Objectives:** [O-001](3-Business-objectives-and-success-metrics#o-001), [O-002](3-Business-objectives-and-success-metrics#o-002), [O-003](3-Business-objectives-and-success-metrics#o-003)

**Depends on:** [D-002](11-Assumptions-risks-and-dependencies#d-002), [D-003](11-Assumptions-risks-and-dependencies#d-003), [Q-019](12-Open-questions#q-019), [Q-022](12-Open-questions#q-022)

**Exit criteria:**

1. At least 4 of the 5 pilot PRDs, 80%, pass the buildability review on first submission, where a pass is the verdict `buildable`, or `buildable with gaps` with every gap closed or owned ([O-001](3-Business-objectives-and-success-metrics#o-001)). The pilot PRDs are as [O-001](3-Business-objectives-and-success-metrics#o-001) defines them: the first 5 PRDs written with release 1 by people other than the product's author, between 2027-03-31 and 2027-09-30.
2. The median pilot PRD reaches a recorded approval in under 5 working days from the first interview question ([O-002](3-Business-objectives-and-success-metrics#o-002)).
3. An engineer who was not in the interview judges 95% of the pilot PRDs' `must` requirements testable as written ([O-003](3-Business-objectives-and-success-metrics#o-003)).

**Target date:** 2027-03-31

**Date status:** indicative

### REL-002

**Name:** Backlog derivation

**Outcomes:**

- A delivery lead can walk into a story-mapping workshop with features and a release line already derived from the approved PRD.
- A delivery lead sees every story name the requirement id it came from, so nobody has to ask why it exists.
- An engineering lead can record their own verdict on whether an approved set can be built from, with the report of its buildability review kept beside it.

**Journey stages:** [ST-009](5-User-journeys#st-009), [ST-007](5-User-journeys#st-007), [ST-008](5-User-journeys#st-008)

**Objectives:** [O-001](3-Business-objectives-and-success-metrics#o-001)

**Exit criteria:**

1. Every story derived from a pilot PRD names the requirement id it came from.
2. A delivery lead runs a story-mapping workshop from a derived backlog without re-deriving any feature from the PRD.

**Target date:** 2027-06-30

**Date status:** indicative

### REL-003

**Name:** More than one author

**Outcomes:**

- Two experts can work on different sections of the same set without overwriting each other.
- A reviewer, such as the engineering lead ([PER-002](4-Users-and-personas#per-002)), can comment on a section without being able to change it.

**Objectives:** [O-002](3-Business-objectives-and-success-metrics#o-002)

**Depends on:** [A-001](11-Assumptions-risks-and-dependencies#a-001), [A-002](11-Assumptions-risks-and-dependencies#a-002)

<!-- /prd-forge:details -->
