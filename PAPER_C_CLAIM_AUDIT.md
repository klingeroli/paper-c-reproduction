# Paper C — Claim Audit and Reproducibility Notes

## Objective

Evaluate the main token-distribution, cost-saving, and quality-comparison claims in *Where the Tokens Go*, distinguishing published results that can be independently recalculated from findings that require access to the original experimental artifacts.

## 1. Token Distribution

**Paper's claim:** Research agents account for approximately 83.8% of total token usage, while decision agents account for 16.2%.

**Verification approach:** Recalculate the proportions using the rounded token counts provided in Section 3.

**Status:** Partially reproduced from the rounded token figures reported in Paper C, Section 3.

Using the published values, research agents account for approximately 83.75% of the total tokens, compared with the paper's reported 83.8%. The difference is consistent with rounding of the published token counts. This calculation verifies the arithmetic but does not independently verify the original transcript measurements.

## 2. Cost Savings

## 2. Cost Savings

**Paper's claim:** Routing research agents to Sonnet while retaining Opus for decision-making reduces the calculated cost by approximately 27–40%, depending on the pricing tier (Paper C, Section 5).

**Verification approach:** Independently recalculate the published costs using `check_costs.py`, the rounded token counts from Section 3, and the pricing assumptions described in Section 4.

### Reproduced Results

| Configuration | Paper C | Python Recalculation |
|---|---:|---:|
| All-Opus counterfactual | $201.67 | $201.68 |
| Tiered — Sonnet standard pricing | $148.10 | $148.08 |
| Tiered — Sonnet introductory pricing | $121.32 | $121.29 |

The Python calculations produce approximate savings of 26.6% using standard Sonnet pricing and 39.9% using introductory pricing, consistent with the paper's reported 27–40% range.

### Interpretation

The research stage accounts for the majority of token usage, making it a potential target for cost optimization. Assigning a lower-priced model to research tasks while keeping a stronger model for decision-making reduces estimated costs under the paper's pricing assumptions.

However, the all-Opus comparison is a **pricing counterfactual**: the tiered configuration's measured token volumes are priced using Opus rates. It does not independently measure the token consumption or actual bill of a separate all-Opus execution.

### Limitations

- The reproduction uses rounded token counts published in the PDF rather than raw agent transcripts.
- Small discrepancies between the Python results and published costs are consistent with rounding.
- The calculation validates the rate-card arithmetic but does not independently establish the measured token totals.
- Full verification requires the original usage records and the pricing script (`citation_fidelity/price_tiered.py`).

**Status:** Cost calculations partially reproduced. The arithmetic agrees closely with the published results, but the original token measurements remain unverified.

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
