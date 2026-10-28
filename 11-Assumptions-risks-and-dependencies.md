# Assumptions, risks and dependencies

## Assumptions

| ID | Assumption | If false |
| --- | --- | --- |
| [A-001](11-Assumptions-risks-and-dependencies#a-001) | An expert will answer 50-100 questions across a few sittings | The method fails; sections 5-7 change completely |
| [A-002](11-Assumptions-risks-and-dependencies#a-002) | An expert will act on a grade they did not produce | The grading is decoration |
| [A-003](11-Assumptions-risks-and-dependencies#a-003) | An engineering lead accepts a PRD naming no technology | Test 5 becomes a liability |
| [A-004](11-Assumptions-risks-and-dependencies#a-004) | Organizations permit drafting inside an assistant session | Section 6's separate-application non-goal and [A-005](11-Assumptions-risks-and-dependencies#a-005) have to change, and [FR-002](7-Functional-requirements#fr-002), [FR-015](7-Functional-requirements#fr-015), and [FR-018](7-Functional-requirements#fr-018) with them |
| [A-005](11-Assumptions-risks-and-dependencies#a-005) | Organizations accept that domain content stays in the session and the documents | [NFR-008](8-Non-functional-requirements#nfr-008), [NFR-010](8-Non-functional-requirements#nfr-010), and [NFR-012](8-Non-functional-requirements#nfr-012) have to change |

[A-001](11-Assumptions-risks-and-dependencies#a-001) and [A-002](11-Assumptions-risks-and-dependencies#a-002) are the two the product stands on, and neither has been tested.
Both are validated by the same ten observed sittings ([D-002](11-Assumptions-risks-and-dependencies#d-002)), which makes [D-002](11-Assumptions-risks-and-dependencies#d-002)
the single most load-bearing dependency in this PRD.

[A-005](11-Assumptions-risks-and-dependencies#a-005) was constraint C-003 in section 9 until 0.8.1. It moved here because it is
a belief about what customers accept, which a customer can falsify, and not a
rule imposed from outside.

## Risks

| ID | Risk | L | I | Response | Mitigated by | Status | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [R-001](11-Assumptions-risks-and-dependencies#r-001) | High score becomes false assurance | high | high | reduce | 2027-01-31 | open | Richard Hightower |
| [R-002](11-Assumptions-risks-and-dependencies#r-002) | Unsupported findings destroy trust in all findings | high | high | reduce | 2027-01-31 | open | Richard Hightower |
| [R-003](11-Assumptions-risks-and-dependencies#r-003) | A beautifully graded PRD for the wrong product | medium | high | reduce | none | open | Richard Hightower |
| [R-004](11-Assumptions-risks-and-dependencies#r-004) | Interview too long, and sets abandoned | medium | medium | reduce | none | open | Richard Hightower |
| [R-005](11-Assumptions-risks-and-dependencies#r-005) | A version change strands an expert's set | low | high | avoid | none | open | Richard Hightower |

[R-001](11-Assumptions-risks-and-dependencies#r-001) and [R-002](11-Assumptions-risks-and-dependencies#r-002) are high and high, and both mitigations must be in place by
2027-01-31, two months before [REL-001](13-Release-plan#rel-001).

**[R-003](11-Assumptions-risks-and-dependencies#r-003) is not closed.** The mitigations listed reduce it and do not solve it.
Nothing in this product checks whether the product being specified should exist.
This section states it rather than hide it behind a mitigation that sounds adequate.

## Dependencies

| ID | Need | From | By | Status | Owner |
| --- | --- | --- | --- | --- | --- |
| [D-001](11-Assumptions-risks-and-dependencies#d-001) | An assistant session able to carry the interview | The assistant platform the customer already uses | 2027-01-31 | delivered | Richard Hightower |
| [D-002](11-Assumptions-risks-and-dependencies#d-002) | 10 observed first-time experts | Early customers and the professional network | 2027-01-31 | requested | Richard Hightower |
| [D-003](11-Assumptions-risks-and-dependencies#d-003) | 3 engineering leads to read a set cold | Early customers | 2027-01-31 | requested | Richard Hightower |

[D-001](11-Assumptions-risks-and-dependencies#d-001) is delivered: this PRD was written and graded with prd-forge inside an
assistant session, which carried the interview and read and wrote the documents.

[D-002](11-Assumptions-risks-and-dependencies#d-002) and [D-003](11-Assumptions-risks-and-dependencies#d-003) are both requested and both due by 2027-01-31, two months
before [REL-001](13-Release-plan#rel-001)'s target in section 13. The questions they answer are due by
2027-02-28, so [REL-001](13-Release-plan#rel-001) can use the results. [Q-019](12-Open-questions#q-019) and [Q-022](12-Open-questions#q-022) decide, by
2027-01-31, whether [REL-001](13-Release-plan#rel-001) keeps its date and what happens to it if either
slips.

<!-- prd-forge:details -->

## Details

Every item in this document, with each of its fields.

### Assumptions in detail

#### A-001

**Assumption:** A domain expert will answer fifty to a hundred questions about their own field across a few sittings, if each one is clearly worth answering.

**If false:** The whole method fails. The product would have to produce a usable partial PRD from perhaps fifteen answers, which changes sections 5, 6 and 7 completely and makes the grading thresholds meaningless.

**Validated by:** Observed sittings with 10 first-time experts, counting where they stop, the same sittings [NFR-005](8-Non-functional-requirements#nfr-005) uses ([D-002](11-Assumptions-risks-and-dependencies#d-002)).

**Owner:** Richard Hightower

**Category:** usability

**Evidence:** none

**Validate by:** 2027-02-28

#### A-002

**Assumption:** An expert will act on a grade they did not produce, rather than dismissing it.

**If false:** The grading is decoration, and [O-001](3-Business-objectives-and-success-metrics#o-001) to [O-003](3-Business-objectives-and-success-metrics#o-003) and [FR-009](7-Functional-requirements#fr-009) to [FR-011](7-Functional-requirements#fr-011) measure something nobody uses. The product reduces to a structured interview.

**Validated by:** In the same observed sittings, whether the expert answers the one question or moves on regardless ([D-002](11-Assumptions-risks-and-dependencies#d-002)).

**Owner:** Richard Hightower

**Category:** value

**Evidence:** some

**Validate by:** 2027-02-28

#### A-003

**Assumption:** An engineering lead will accept a PRD that names no technology, rather than reading the absence as incompleteness.

**If false:** Test 5 becomes a liability rather than a discipline, and the candidate architecture decisions list in [FR-007](7-Functional-requirements#fr-007) has to become a first-class output rather than a hand-over note.

**Validated by:** Three engineering leads reading a completed set cold and saying what they would ask for first ([D-003](11-Assumptions-risks-and-dependencies#d-003)).

**Owner:** Richard Hightower

**Category:** usability

**Evidence:** none

**Validate by:** 2027-02-28

#### A-004

**Assumption:** Organizations will let a PRD for their product be drafted inside an assistant session.

**If false:** The separate-application non-goal in section 6 and [A-005](11-Assumptions-risks-and-dependencies#a-005) are unacceptable as written and the delivery model has to change, which invalidates [FR-002](7-Functional-requirements#fr-002), [FR-015](7-Functional-requirements#fr-015), and [FR-018](7-Functional-requirements#fr-018), because each assumes the expert's own session.

**Validated by:** The information security review of the first three client contracts.

**Owner:** Richard Hightower

**Category:** viability

**Evidence:** none

#### A-005

**Assumption:** Organizations accept that the domain content an expert enters stays in the expert's own session and in the documents. This product sends it nowhere else and keeps it nowhere else.

**If false:** An organization whose information policy needs more than this cannot adopt the product as written, and [NFR-008](8-Non-functional-requirements#nfr-008), [NFR-010](8-Non-functional-requirements#nfr-010), and [NFR-012](8-Non-functional-requirements#nfr-012), which are measured against this boundary, have to change.

**Validated by:** The information security review of the first three client contracts, the same review that tests [A-004](11-Assumptions-risks-and-dependencies#a-004).

**Owner:** Richard Hightower

**Category:** viability

**Evidence:** none

**Validate by:** 2027-03-15

### Risks in detail

#### R-001

**Risk:** The expert accepts a weak PRD because the score was high. The grade becomes false assurance, which is worse than no grade.

**Likelihood:** high

**Impact:** high

**Mitigation:** Blocking defects are counted and reported separately from the score and no score clears them ([FR-009](7-Functional-requirements#fr-009)); the non-goal in section 6 says explicitly that a grade is evidence, not a warrant; [FR-012](7-Functional-requirements#fr-012) puts a buildability verdict in front of the expert before approval.

**Owner:** Richard Hightower

**Trigger:** An expert approves a set with a high score while its buildability review still reports a gap that is neither closed nor owned.

**Response:** reduce

**Mitigation by:** 2027-01-31

**Status:** open

#### R-002

**Risk:** The grading reports findings that are not in the document. The expert catches one, stops trusting all of them, and the grading becomes noise they skip.

**Likelihood:** high

**Impact:** high

**Mitigation:** Every finding must quote the document, and anything unsupported is dropped before the expert sees it ([FR-016](7-Functional-requirements#fr-016), [TR-003](10-Decision-rights-and-trust-rules#tr-003), [TR-006](10-Decision-rights-and-trust-rules#tr-006)); a refuted finding the document does not support is acknowledged as dropped rather than defended ([SC-004](5-Scenarios#sc-004)).

**Owner:** Richard Hightower

**Trigger:** An expert refutes a finding and the document does not support it.

**Response:** reduce

**Mitigation by:** 2027-01-31

**Status:** open

#### R-003

**Risk:** A fluent, well-structured, well-graded PRD is produced for the wrong product, and the structure makes the error harder to see rather than easier.

**Likelihood:** medium

**Impact:** high

**Mitigation:** Section 3 asks what would move the objectives without this product at all; section 1 requires evidence per problem and names what is unmeasured. Neither is sufficient, and this risk is not closed. A reader should say so.

**Owner:** Richard Hightower

**Trigger:** A sponsor or an engineering lead says that an approved set specifies the wrong product.

**Response:** reduce

**Status:** open

#### R-004

**Risk:** The interview is too long to finish, so sets are abandoned half-written and the product is remembered as the thing that asked a hundred questions.

**Likelihood:** medium

**Impact:** medium

**Mitigation:** [FR-005](7-Functional-requirements#fr-005) lets the expert end any section and records what was left; [FR-015](7-Functional-requirements#fr-015) makes resumption cheap; the working order in the method, which [Q-007](12-Open-questions#q-007) tests, puts the sections that unlock the others first, and an abandoned set is still useful.

**Owner:** Richard Hightower

**Trigger:** An expert stops a set with sections still pending and does not resume it ([Q-006](12-Open-questions#q-006) and [Q-020](12-Open-questions#q-020) count this).

**Response:** reduce

**Status:** open

#### R-005

**Risk:** A set written by one version cannot be read or graded by a later one, and an expert loses weeks of thinking to an upgrade.

**Likelihood:** low

**Impact:** high

**Mitigation:** [NFR-004](8-Non-functional-requirements#nfr-004) makes every set readable with no part of the product running; [NFR-009](8-Non-functional-requirements#nfr-009) requires older sets to stay gradable within a major version.

**Owner:** Richard Hightower

**Trigger:** A set written by one version fails to read or grade in a later version with the same major number.

**Response:** avoid

**Status:** open

### Dependencies in detail

#### D-001

**Need:** An assistant session the expert is already working in, able to carry a long interview and read and write the documents.

**From:** The assistant platform the customer already uses

**By:** 2027-01-31

**Status:** delivered

**Owner:** Richard Hightower

**Blocks:** [ST-001](5-User-journeys#st-001), [ST-002](5-User-journeys#st-002)

#### D-002

**Need:** Ten first-time domain experts willing to be observed completing a PRD.

**From:** Early customers and the professional network

**By:** 2027-01-31

**Status:** requested

**Owner:** Richard Hightower

**Blocks:** [A-001](11-Assumptions-risks-and-dependencies#a-001), [A-002](11-Assumptions-risks-and-dependencies#a-002), [NFR-005](8-Non-functional-requirements#nfr-005)

#### D-003

**Need:** Three engineering leads willing to read a completed set cold and report what they would ask for first.

**From:** Early customers

**By:** 2027-01-31

**Status:** requested

**Owner:** Richard Hightower

**Blocks:** [A-003](11-Assumptions-risks-and-dependencies#a-003), [O-001](3-Business-objectives-and-success-metrics#o-001)

<!-- /prd-forge:details -->
