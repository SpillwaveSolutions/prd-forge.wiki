# Constraints

This section holds no constraints. No rule imposed from outside the team binds
prd-forge itself. Each rule that this section once held was a decision of our
own, a belief about customers, or the product's chosen response to a risk. The
team could change each one by agreeing among themselves, so each one now lives
where that kind of item belongs. The ids C-001 to C-004 are not reused.

An expert who uses prd-forge can still be bound by a professional code, a
contract, or a firm policy. Those constraints belong in that expert's own PRD,
not in this one.

## Where the rules live now

At version 0.8.1, C-001 to C-003 left this section.

- C-001, no separate application for the expert to open, install, or log into,
  is a non-goal in section 6. The session it needs is dependency [D-001](11-Assumptions-risks-and-dependencies#d-001) in
  section 11.
- C-002, the output is plain documents and the product is not the system of
  record, is a non-goal in section 6.
- C-003, domain content stays in the expert's session and in the documents, is
  assumption [A-005](11-Assumptions-risks-and-dependencies#a-005) in section 11.

At version 0.9.0, C-004 left this section.

- C-004, no regulation, standard, clause, or statistic is stated as fact unless
  the expert supplied it or it was checked against its source, is trust rule
  [TR-005](10-Decision-rights-and-trust-rules#tr-005) in section 10 and requirement [FR-006](7-Functional-requirements#fr-006) in section 7. [TR-005](10-Decision-rights-and-trust-rules#tr-005) makes the
  expert the only one who can state such a fact as true, and it is never
  delegated. [FR-006](7-Functional-requirements#fr-006) records a fact the expert does not know as an open question
  with a decider and a date.
