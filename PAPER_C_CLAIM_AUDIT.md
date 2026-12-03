# Paper C — Claim Audit and Reproducibility Notes

## Objective

Evaluate the main token-distribution, cost-saving, and quality-comparison claims in *Where the Tokens Go*, distinguishing published results that can be independently recalculated from findings that require access to the original experimental artifacts.

## 1. Token Distribution

**Paper's claim:** Research agents account for approximately 83.8% of total token usage, while decision agents account for 16.2%.

**Verification approach:** Recalculate the proportions using the rounded token counts provided in Section 3.

**Status:** Partially reproduced from the rounded token figures reported in Paper C, Section 3.

Using the published values, research agents account for approximately 83.75% of the total tokens, compared with the paper's reported 83.8%. The difference is consistent with rounding of the published token counts. This calculation verifies the arithmetic but does not independently verify the original transcript measurements.

## 2. Cost Savings

**Paper's claim:** Using Sonnet for research agents and Opus for decision agents reduces the calculated cost by approximately 27–40%, depending on the pricing tier.

**Verification approach:** Compare the published cost figures against the output of `check_costs.py`.

**Important limitation:** These estimates represent a pricing counterfactual using the same measured token volumes, not independently measured costs from two configurations.

**Status:** Pending documentation of the comparison.

## 3. Quality Comparison

**Paper's claim:** The tiered configuration achieves quality equivalence with the all-Opus configuration within a 3-point margin.

**Verification approach:** Examine the reported quality differences, statistical analysis, and limitations in Sections 6–7.

**Important limitation:** The original per-report scores, judging logs, and underlying experimental artifacts are required for independent verification.

**Status:** Not independently verified.

## 4. Reproducibility Limitations

The current reproduction is based on rounded token vectors published in the paper. A complete reproduction requires the original agent transcripts, the pricing script, and relevant experimental artifacts.

## 5. Questions for Further Investigation

- Can the published token totals be reconstructed directly from the original transcripts?
- How much do the results change when using unrounded token counts?
- Would measured all-Opus token usage change the estimated savings?
- How stable is the quality comparison across repeated runs?
- Would a different judging model produce similar results?
