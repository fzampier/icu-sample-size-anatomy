# Amendment 1 to the protocol

*Sample size assumptions and their realization in critical care randomized trials. Registered
protocol: doi:10.17605/OSF.IO/7YNBT (version 1, 26 November 2026). Amendment dated 27 November to 8 December 2026.*

**1. Additional data item: planned sample size per group.** The first extraction prompt recorded the
planned sample size as not reported when a report printed only a number per group. A further
extraction prompt, applied to all 671 included reports with the same two-extractor, panel and
adjudication procedure, records the planned total, the planned number per group and the number of
randomized groups. Where no total is printed, the total is derived as the number per group times the
number of groups, or the sum of the group numbers. Results are reported for printed totals and,
separately, for printed or derived totals. The prompt will be shared with the study materials.

**2. Re-checks after an audit.** An audit of the decision trail by a second AI coding agent (OpenAI
Codex, from the developer of the second extractor), working from the saved model answers and final
values, identified three patterns, each re-checked by the adjudicating model with the report and the
candidate values presented in random order: (a) assumed risk or mean differences recorded as the two
arm values rather than their difference; (b) cells where both extractors recorded "not reported" but
at least six of the eight panel models gave the same number, restricted to the columns used in the
analysis; (c) internally inconsistent cells (early stopping, arm assignment, events exceeding the
number analysed, planned size inconsistent with the stated assumptions). These re-checks show the
candidate values; where only one candidate was shown, a confirmation is weaker than a blind
re-extraction, and the adjudication instruction, written for disagreements, was used unchanged.
Contradictions that remain (for example between the two early-stopping items) are settled by an
investigator in one decision per report. Early stopping refers to the randomized comparison the report
describes: in a platform or multi-arm trial, a comparison closed at an interim analysis (for example
a control arm closed for benefit) counts as stopped early even when the platform continued. An event-driven trial that reached its target number of events counts as completed. Changed values are flagged by
source, and the original values are kept for comparison.

**3. Additional analysis: derived assumed intervention-group rates.** For binary superiority trials
that state an assumed control-group rate and an assumed effect but not the intervention-group rate,
the implied rate is derived from the effect and accepted only when a blind reading of the report by
the adjudicating model gives the same rate. Effect ratios including these trials are reported as an
additional analysis; the primary analysis uses rates as printed.

**4. Verification.** The adjudicating model's blind re-extraction of the openly licensed reports in
the verification sample is extended to the funding and back-matter items and to the new planned
sample size item.

**5. Units check for continuous effect comparisons.** For each continuous comparison contributing an
effect ratio, the adjudicating model reads the report blind and gives the assumed difference and the
reported estimate with their units. A ratio is kept only when both numbers match the extracted ones and
their units are identical or convertible within a fixed table (time, volume, mass, percentage points
against proportions); otherwise it is excluded with its reason. An availability table reports which
trials contribute an effect ratio and why the others do not.

**6. Eligibility correction.** One included report was found on reading to be a simulation trial (the
units randomized were not patients) and was excluded after extraction, as the eligibility criteria
require. The analysed sample is 670 of 1,663 eligible reports.

**7. Consistency checks on agreed values.** Values on which both extractors agreed were checked against
other values in the same report, in reports that contribute to a main estimate: assumed rates against the
assumed difference, superiority trials with equal assumed rates, enrolment against early stopping, number
analysed against arm size, p value against confidence interval, and significance levels outside 0.001 to
0.2. Flagged values were re-read blind by the adjudicating model, or by a zero-retention model for reports
without a reuse licence, and contradictions were settled by an investigator (a few remained open at the time
of writing). Trials enrolling under 90% of the planned number but coded as not stopped early were re-read
blind for the same purpose. Three coding rules were
made explicit: the planned sample size is the number of participants the trial planned to enrol, including
any allowance for dropout, as first specified; a trial stopped early when it ended before the target in
force at the time, including an interim stop and the end of a fixed recruitment period short of the
target; and when the planned number counts clusters, enrolment is compared in clusters.

**8. Additional data item: randomization design and matched planned and randomized numbers.** Cluster,
multi-arm, factorial, crossover and platform designs, and reports covering part of a larger trial, can
state the planned and the randomized number over different groups or units. A further extraction prompt,
applied to all included reports with the same two-extractor, panel and adjudication procedure, records
the design, the number of arms, whether the report covers the whole trial, and the planned and randomized
numbers of participants (and of clusters) for the comparison reported. For reports with a design other
than a two-arm parallel trial, or covering part of a trial, enrolment is compared on these matched
numbers; the previous comparison is reported as a sensitivity analysis. Investigator decisions take
precedence. The prompt will be shared with the study materials. The prompt was piloted on 15 reports, 2 of them in the verification sample; the blind re-extraction of
this item is reported with and without those 2 reports.

**9. Supplements in old Word format.** Supplements saved as old Word files (.doc) were not read in the first extraction. After the first analysis, the 52 reports with such supplements were extracted again with them, by the same procedure; one report moved to the panel alone because its supplements had no open licence.

**10. Planned totals re-read.** Where the design-matched numbers and the totals of the first and fifth extraction prompts put a two-arm trial in different enrolment categories (15 reports), the investigator decided the planned and randomized numbers after a blind re-read, counting the planned total after the dropout allowance. Because a total taken before that allowance makes a trial look over-enrolled, 41 trials enrolling 10-35% above plan were also re-read blind; 40 were confirmed and 1 was corrected.

**11. Posterior probabilities in Bayesian trials.** The 15 reports coded as using a Bayesian primary analysis were re-read blind for the posterior probabilities of benefit and harm on the primary outcome, with the credible interval, the probability set in advance for success and the prior. One used Bayesian analysis for secondary outcomes only and was recoded. Where only the probability of benefit was printed, the probability of harm was taken as its complement.
