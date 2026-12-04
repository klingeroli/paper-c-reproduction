# Paper C — Claim Audit and Reproducibility Notes

## Objective

Evaluate the main token-distribution, cost-saving, and quality-comparison claims in *Where the Tokens Go*, distinguishing published results that can be independently recalculated from findings that require access to the original experimental artifacts.

## 1. Token Distribution

**Paper's claim:** Research agents account for approximately 83.8% of total token usage, while decision agents account for 16.2%.

**Verification approach:** Recalculate the proportions using the rounded token counts provided in Section 3.

**Status:** Partially reproduced from the rounded token figures reported in Paper C, Section 3.

Using the published values, research agents account for approximately 83.75% of the total tokens, compared with the paper's reported 83.8%. The difference is consistent with rounding of the published token counts. This calculation verifies the arithmetic but does not independently verify the original transcript measurements.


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

**Paper's claim:** The tiered configuration (Opus for decision-making and Sonnet for research) achieves comparable report quality to the all-Opus configuration, with an estimated cost reduction of 27–40% (Paper C, Sections 6–7).

### Reported Results

| Measurement | Initial comparison | Updated comparison |
|---|---:|---:|
| Mean quality difference (tiered − all-Opus) | +3.57 | +0.36 |
| Mean integrity difference (out of 46) | +2.35 | +0.33 |
| Topics where tiered performed better | 8 of 12 | 7 of 12 |

The initial comparison used tiered reports generated on July 11, 2026, against all-Opus reports generated eight days earlier, on July 3, 2026.

Because the reports were produced on different dates, the comparison could be influenced by differences in available information and run-to-run variation.

The authors therefore generated a fresh all-Opus baseline and compared it against the tiered reports in a new judging session.

The reported mean quality difference decreased from +3.57 to approximately +0.36 points out of 100.

### Interpretation

The initial apparent quality advantage largely disappeared after the baseline was updated.

However, the reduction cannot be attributed entirely to the age of the baseline. The paper reports that the judging session itself contributed approximately 0.70 points to the change, while the remaining difference combines baseline age and regeneration variability.

The paper also reports a 95% confidence interval of approximately [-2.16, +2.89] for the updated quality difference.

Using two one-sided equivalence tests, the authors report equivalence within a 3-point margin, but not within a 2-point margin.

The confidence interval and equivalence tests address different statistical questions. A non-significant difference alone would not demonstrate equivalence; the equivalence conclusion also depends on the chosen margin.

Importantly, the paper acknowledges that the 3-point margin was chosen after examining the results. This makes the equivalence claim exploratory rather than a fully pre-specified test.

### Limitations

- The original per-report judging records and verification logs were not available for independent reproduction.
- The study used one generation per topic per configuration, limiting its ability to measure run-to-run variability.
- The judging process relied on a single model family.
- The updated comparison used reports generated on the same day, but not at exactly the same time.
- The equivalence margin was selected after inspecting the observed results.

**Status:** The published quality results and methodological limitations have been reviewed. The statistical calculations and underlying judgments have not been independently reproduced.

## 4. Reproducibility Limitations

### Work Completed

The current reproduction independently recalculates the token distribution and estimated inference costs reported in Paper C using a Python script (`check_costs.py`).

The calculations closely reproduce the published values, with small numerical differences consistent with rounding in the reported token counts.

The paper's quality comparison has also been reviewed, including the impact of the stale baseline, judging-session variability, and the reported equivalence margin.

However, this work represents a partial reproduction of published calculations, not an independent replication of the complete experimental pipeline.

### Data and Artifacts Required

A complete reproduction would require access to:

1. **Original agent transcripts or usage records:** To independently extract input, output, cache-creation, and cache-read token counts.

2. **Original pricing script:** `citation_fidelity/price_tiered.py`, to compare its token extraction, streaming deduplication, and pricing calculations against the independent Python implementation.

3. **Original experimental reports:** The generated reports from both the tiered and all-Opus configurations, including topic identifiers and relevant execution settings.

4. **Judging and verification artifacts:** Per-topic quality scores, citation-verification logs, and the scripts used to calculate quality differences and equivalence statistics.
   
5. **Experimental configuration details:** Model versions, prompts, routing settings, execution dates, and other parameters required to reproduce the comparisons.

## 5. Questions for Further Investigation and Recommended Next Steps

The partial reproduction confirms that the published token proportions and cost estimates can be closely reconstructed from the reported figures. However, several questions remain before the experimental results can be independently verified.

### 5.1. Original Token Accounting

**Research question:** Can the published token distribution be reproduced directly from the original agent transcripts?

**Proposed approach:**
- Obtain the original transcripts and `citation_fidelity/price_tiered.py`.
- Independently extract input, output, cache-creation, and cache-read tokens.
- Verify that streaming usage updates are correctly deduplicated.
- Compare the reconstructed counts with the published totals.

**Expected contribution:** Establish whether the reported 83.8% research-token share can be reproduced from the underlying data rather than rounded published figures.

### 5.2. Measured vs. Counterfactual Cost

**Research question:** How would the estimated savings change if actual token usage from the fresh all-Opus runs were used?

**Proposed approach:**
- Reconstruct the token usage of the fresh all-Opus runs described in Section 6.
- Calculate their costs using the same historical pricing assumptions.
- Compare measured configuration costs with the published rate-card counterfactual.

**Expected contribution:** Distinguish savings attributable purely to model pricing from savings also influenced by differences in token consumption.

### 5.3. Quality Comparison and Statistical Reliability

**Research question:** How robust is the reported quality equivalence between the tiered and all-Opus configurations?

**Proposed approach:**
- Obtain the original per-topic scores and judging artifacts.
- Recalculate the reported paired quality differences and confidence interval.
- Reproduce the equivalence tests using the reported margins.
- Investigate how the conclusions change under alternative equivalence margins and when influential topics are examined separately.

**Expected contribution:** Clarify how strongly the available evidence supports the quality-equivalence claim and identify which conclusions depend on statistical assumptions.

### 5.4. Repeated Runs and Generalizability

**Research question:** How much do token consumption, cost savings, and report quality vary between repeated executions?

**Proposed approach:**
- Repeat selected experiments using fixed prompts, model configurations, and evaluation criteria.
- Measure variability in token usage, estimated cost, and quality scores.
- Compare the results across different research topics.

**Expected contribution:** Determine whether the reported cost-quality relationship remains stable beyond a single execution per configuration.

### Recommended Immediate Priority

The most practical next step is to obtain the original agent transcripts and pricing script and complete the token-accounting reproduction.

This builds directly on the existing `check_costs.py` implementation without requiring an entirely new experimental pipeline.

The quality-analysis and repeated-run investigations can then be considered in collaboration with the research team, depending on available artifacts, computational resources, and publication priorities.

**Overall status:** The published cost arithmetic has been partially reproduced, the quality claims have been critically reviewed, and the remaining requirements for full verification have been identified.
