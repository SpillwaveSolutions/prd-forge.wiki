# Scope

## Release line

[ST-001](5-User-journeys#st-001) through [ST-006](5-User-journeys#st-006) for one expert, one PRD, one golden-thread journey. The
expert reaches [J-001](5-User-journeys#j-001)'s end state: the set approved at a named version, every
section graded with no blocking defects, every open question with a decider and
a date, and no buildability gap that is neither closed nor owned.

[ST-006](5-User-journeys#st-006) happens outside the product in [REL-001](13-Release-plan#rel-001). The sponsor reads the root
document or an exported copy and gives a decision. The expert records it in
section 15 under [FR-014](7-Functional-requirements#fr-014), with the sponsor's name, role, and date.

| ID | In scope | Stage | Requirements |
| --- | --- | --- | --- |
| [IN-001](6-Scope#in-001) | State the idea and vocabulary once, and see every section and its state | [ST-001](5-User-journeys#st-001) | [FR-001](7-Functional-requirements#fr-001), [FR-002](7-Functional-requirements#fr-002) |
| [IN-002](6-Scope#in-002) | Be taught each section, be asked one or two questions at a time, end early with gaps recorded, and stop once it would meet the gate | [ST-002](5-User-journeys#st-002) | [FR-003](7-Functional-requirements#fr-003), [FR-004](7-Functional-requirements#fr-004), [FR-005](7-Functional-requirements#fr-005), [FR-019](7-Functional-requirements#fr-019) |
| [IN-003](6-Scope#in-003) | Record no invented fact, and convert a stated technology into the need beneath it | [ST-002](5-User-journeys#st-002) | [FR-006](7-Functional-requirements#fr-006), [FR-007](7-Functional-requirements#fr-007) |
| [IN-004](6-Scope#in-004) | Read the draft with its grade, refute a finding, move to any section, refresh, and see one item stated two ways | [ST-003](5-User-journeys#st-003) | [FR-008](7-Functional-requirements#fr-008), [FR-009](7-Functional-requirements#fr-009), [FR-016](7-Functional-requirements#fr-016), [FR-017](7-Functional-requirements#fr-017), [FR-018](7-Functional-requirements#fr-018), [FR-020](7-Functional-requirements#fr-020) |
| [IN-005](6-Scope#in-005) | Answer one question, see the section re-graded, and resume without repeating an answer | [ST-004](5-User-journeys#st-004) | [FR-010](7-Functional-requirements#fr-010), [FR-011](7-Functional-requirements#fr-011), [FR-015](7-Functional-requirements#fr-015) |
| [IN-006](6-Scope#in-006) | See which release-line stages no requirement covers and which requirements cannot be tested | [ST-005](5-User-journeys#st-005) | [FR-012](7-Functional-requirements#fr-012) |
| [IN-007](6-Scope#in-007) | Name each approver, give the sponsor one document, and let the expert record their decision against a named version | [ST-006](5-User-journeys#st-006) | [FR-013](7-Functional-requirements#fr-013), [FR-014](7-Functional-requirements#fr-014), [FR-021](7-Functional-requirements#fr-021) |

## Out of scope for REL-001

| ID | Out of scope | Revisit |
| --- | --- | --- |
| [OUT-001](6-Scope#out-001) | Deriving the backlog ([J-002](5-User-journeys#j-002)) | [REL-002](13-Release-plan#rel-002); the PRD already carries what it needs |
| [OUT-002](6-Scope#out-002) | Two experts on one set at once | When three real engagements have each passed the buildability review on first submission |
| [OUT-003](6-Scope#out-003) | Any view beyond reading the documents and stepping through them beside the conversation | When two of the three sponsors in [Q-005](12-Open-questions#q-005)'s spike say the root document is not enough |
| [OUT-004](6-Scope#out-004) | An engineering lead's own recorded confirmation | [REL-002](13-Release-plan#rel-002), with [J-002](5-User-journeys#j-002) |

## Non-goals

| Non-goal | Why not |
| --- | --- |
| Supplying domain knowledge | The expert has it; the product supplies product management |
| Deciding scope, priority, or whether to build | The expert decides; the product shows the consequences |
| A backlog's tasks, subtasks, estimates, or sizing | They come from engineering design, not from a PRD |
| Replacing the document store, issue tracker, or approval system, or being the system of record | The organization already stores and approves documents, and the PRD stays readable with no part of this product running ([NFR-004](8-Non-functional-requirements#nfr-004)) |
| A separate application to open, install, or log into | The expert works in short bursts, and a second place to open would split the work ([D-001](11-Assumptions-risks-and-dependencies#d-001)) |
| Certifying a PRD | A grade is evidence for the expert's judgement, never a warrant |

The first is the one that defines the product: **we do not supply domain
knowledge.** Someone without the domain is not served by this and should not buy
it. The last is the one that protects its users: **a grade is evidence, not a
warrant.** A high score on a PRD for the wrong product is still the wrong product.

Two non-goals were constraints C-002 and C-001 in section 9 until 0.8.1. Product
teams new to a domain, once segment S-003 in section 2, fall under the first
non-goal: the product never supplies the domain.

<!-- prd-forge:details -->

## Details

Every item in this document, with each of its fields.

**Release:** [REL-001](13-Release-plan#rel-001), single-expert PRD authoring

**Release line:** [ST-001](5-User-journeys#st-001) through [ST-006](5-User-journeys#st-006) for one expert writing one PRD with one golden-thread journey. The expert reaches [J-001](5-User-journeys#j-001)'s end state: the set approved at a named version, every section graded with no blocking defects, every open question with a decider and a date, and no buildability gap that is neither closed nor owned. [ST-006](5-User-journeys#st-006) happens outside the product.

**Non-goals:**

- We are not supplying domain knowledge. The expert has it; this product supplies product management. A user who lacks the domain is not served, including a product team entering a domain it does not know.
- We are not deciding scope, priority, or whether the product should be built. The expert decides; the product makes the consequences visible.
- We are not generating a backlog's tasks, subtasks, estimates or sizing at any release. Those come from engineering design, not from a PRD.
- **Statement:** We are not replacing the organization's document store, issue tracker, or approval system, and we are not the system of record for a PRD. The output is plain text documents the organization stores wherever it already stores documents.
  - **Reason:** The organization already stores and approves documents, and a PRD in plain text stays readable with no part of this product running ([NFR-004](8-Non-functional-requirements#nfr-004)).
- **Statement:** We are not building a separate application. The expert has nothing to open, install, or log into beyond the session they are already working in.
  - **Reason:** The expert works in short bursts weeks apart (section 4), and a second place to open would split that work in two. The session they already use is dependency [D-001](11-Assumptions-risks-and-dependencies#d-001) in section 11.
- We are not certifying a PRD. A grade is evidence for the expert's judgement, never a warrant that the product will succeed.

**Outside product:**

- **Stage:** [ST-006](5-User-journeys#st-006)
  - **Workaround:** The sponsor reads the root document or an exported copy and gives a decision. The expert records it in section 15 under [FR-014](7-Functional-requirements#fr-014), with the sponsor's name, role, and date.

### In scope in detail

#### IN-001

**Summary:** State the idea and the domain's vocabulary once, and see every section of the set and its state

**Journey stage:** [ST-001](5-User-journeys#st-001)

**Requirements:** [FR-001](7-Functional-requirements#fr-001), [FR-002](7-Functional-requirements#fr-002)

#### IN-002

**Summary:** Be taught each section before its interview, be asked one or two questions at a time with follow-ups, end a section early with its gaps recorded, and stop being asked once the section would meet the gate

**Journey stage:** [ST-002](5-User-journeys#st-002)

**Requirements:** [FR-003](7-Functional-requirements#fr-003), [FR-004](7-Functional-requirements#fr-004), [FR-005](7-Functional-requirements#fr-005), [FR-019](7-Functional-requirements#fr-019)

#### IN-003

**Summary:** Record no invented domain fact, and convert a stated technology into the need beneath it, kept for the engineering lead

**Journey stage:** [ST-002](5-User-journeys#st-002)

**Requirements:** [FR-006](7-Functional-requirements#fr-006), [FR-007](7-Functional-requirements#fr-007)

#### IN-004

**Summary:** Read the draft as prose with its grade and every blocking defect, refute a finding, move to any section, refresh to see a change, and be told when the set states one item two ways

**Journey stage:** [ST-003](5-User-journeys#st-003)

**Requirements:** [FR-008](7-Functional-requirements#fr-008), [FR-009](7-Functional-requirements#fr-009), [FR-016](7-Functional-requirements#fr-016), [FR-017](7-Functional-requirements#fr-017), [FR-018](7-Functional-requirements#fr-018), [FR-020](7-Functional-requirements#fr-020)

#### IN-005

**Summary:** Answer one question about the weakest part, see the section re-graded against the same rubric, and resume after a break without repeating an answer

**Journey stage:** [ST-004](5-User-journeys#st-004)

**Requirements:** [FR-010](7-Functional-requirements#fr-010), [FR-011](7-Functional-requirements#fr-011), [FR-015](7-Functional-requirements#fr-015)

#### IN-006

**Summary:** Get a buildability review of the whole set, read as an engineer would, and see which release-line stages no requirement covers and which requirements cannot be tested

**Journey stage:** [ST-005](5-User-journeys#st-005)

**Requirements:** [FR-012](7-Functional-requirements#fr-012)

#### IN-007

**Summary:** Let the expert name each approver, give the sponsor one document with the summary, the scope, the grades, and the open questions, and let the expert record the sponsor's decision, given outside the product, with any conditions, against a named version

**Journey stage:** [ST-006](5-User-journeys#st-006)

**Requirements:** [FR-013](7-Functional-requirements#fr-013), [FR-014](7-Functional-requirements#fr-014), [FR-021](7-Functional-requirements#fr-021)

### Out of scope in detail

#### OUT-001

**Summary:** Deriving features, epics and stories from the approved PRD - journey [J-002](5-User-journeys#j-002)

**Revisit:** [REL-002](13-Release-plan#rel-002). The PRD must already carry what [J-002](5-User-journeys#j-002) needs, which [FR-012](7-Functional-requirements#fr-012) checks, and nothing is lost by deferring the derivation itself.

#### OUT-002

**Summary:** More than one expert working on the same set at the same time

**Revisit:** Once the single-expert path is proven: three real engagements have each reached an approved set that passed the buildability review on first submission.

#### OUT-004

**Summary:** An engineering lead reading the set and recording their own confirmation that it can be built from

**Revisit:** [REL-002](13-Release-plan#rel-002), with [J-002](5-User-journeys#j-002). [REL-001](13-Release-plan#rel-001) gives the expert the buildability review ([FR-012](7-Functional-requirements#fr-012)), and the gaps are found before anyone estimates. A named lead's own confirmation is a second person's time, which [REL-001](13-Release-plan#rel-001) does not ask for.

#### OUT-003

**Summary:** Any view of the document set other than reading the documents themselves and stepping through them beside the conversation

**Revisit:** When at least two of the three sponsors in [Q-005](12-Open-questions#q-005)'s spike say the root document is not enough to decide. Until then the sponsor reads one document, the root document, which [FR-013](7-Functional-requirements#fr-013) says carries everything they need.

<!-- /prd-forge:details -->
