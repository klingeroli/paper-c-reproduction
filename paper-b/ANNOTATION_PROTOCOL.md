Paper B — Human Annotation Protocol

1. Objective

Develop a consistent procedure for independently evaluating claim–citation fidelity, using the terminology and methodological findings of Paper B.

2. Existing Benchmark Cases

Case

Reported failure

Error category

B2

Incorrect attribution of a skeptical argument

Attribution

E1

128.5M reported instead of 98.6M

Magnitude

U4

Methane detection claim linked to an inappropriate source

Attribution

B4

0.038 versus 0.008 photons per MAC, complicated by conflation of two publications

Attribution and magnitude

These cases are drawn from Sections 2 and 7 of Paper B. They serve as calibration examples and must not be included in the independent evaluation set.

3. Annotation Categories

supported: The cited source establishes the specific claim.

partial: The cited source establishes only part of the claim.

unsupported: The cited source contradicts or fails to establish the claim.

Cases where the source cannot be accessed or identified should be recorded separately as unresolved rather than automatically classified as unsupported.

4. Mismatch Types

The following categories follow the existing checker:

magnitude: Incorrect numerical value.

wrong_figure: Incorrect figure or quantitative result.

wrong_source: The cited publication does not provide the claimed evidence.

wrong_attribution: A finding or conclusion is incorrectly attributed to a source.

The precise boundaries between these categories should be confirmed against the original checker prompt before formal annotation.

5. Verification Procedure

Record the original claim without modifying its wording.

Identify the corresponding bibliography entry.

Confirm the identity of the cited source using its title, authors, DOI or URL.

Check for citation-number mismatches or conflated references.

Locate the relevant evidence in the original source.

For numerical claims, extract the source value before comparing it with the claimed value, where practical.

Check units, experimental conditions, approximations and uncertainty.

Assign an annotation label and mismatch type, where applicable.

Record the supporting evidence and justification.

Finalize the human annotation before examining the checker's prediction.

6. Annotation Record

Each example should contain:

Unique claim ID

Report identifier

Original claim

Citation number

Source title

DOI or URL

Source location

Extracted evidence

Human verdict

Mismatch type

Justification

Source accessibility

Review status

7. Evaluation Integrity

The independent evaluation set should exclude examples previously used to develop or calibrate the checker.

Human annotations should be completed without access to the checker's predictions or existing verdicts. Ambiguous cases should be documented and, where possible, reviewed by a second annotator.

8. Current Status

Preliminary annotation protocol drafted with AI assistance and based on the methodological findings of Paper B.

The original benchmark sources have not yet been independently verified. No new evaluation dataset has been collected, and no checker evaluation has been performed.
