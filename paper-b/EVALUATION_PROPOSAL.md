# Paper B — Independent Citation Evaluation Proposal

## Objective

Investigate whether the citation-fidelity checker described in Paper B can accurately distinguish supported, partially supported, and unsupported scientific claims on a small, independently human-annotated evaluation set.

## Motivation

Paper B reports strong performance on an internal evaluation set, but Section 3 identifies limitations concerning synthetic examples and the inability to demonstrate that the test split remained untouched during checker development.

An independently labeled dataset could provide additional evidence about the checker's performance on previously unseen claim–source pairs.

## Proposed Method

1. Select a small sample of claim–citation pairs from scientific reports or papers not used to develop the checker.
2. Retrieve each cited source and identify the exact passage, table, or figure relevant to the claim.
3. Independently classify each pair as:
   - **Supported:** The cited source directly supports the specific claim.
   - **Partially supported:** The source supports part of the claim, but not the complete assertion.
   - **Unsupported:** The source does not establish the claim, contradicts it, or supports a materially different assertion.
4. Record a short explanation and the precise source location for each classification.
5. Preserve the labels without exposing them to the checker during evaluation.
6. Compare the human annotations with the checker's predictions after the dataset has been finalized.

## Suggested Pilot

Begin with approximately 15–20 claim–citation pairs, including examples involving numerical results, scientific conclusions, and source attribution.

This would be an initial feasibility exercise, not a statistically representative benchmark.

## Questions to Discuss

- Which reports or scientific sources would provide a genuinely independent evaluation set?
- Should examples be sampled randomly or deliberately selected to include difficult citation errors?
- Should a second annotator independently verify the labels?
- How should disagreements and ambiguous cases be resolved?
- Can the existing checker be evaluated without modifying its prompts or parameters?

## Expected Contribution

A small, independently verified evaluation set and a documented annotation protocol could help assess whether the citation checker generalizes beyond its existing internal tests.

## Current Status

Proposal only. No new dataset has been collected, and no evaluation has been performed.
