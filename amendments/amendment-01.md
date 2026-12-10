# Amendment 1 to the protocol

*Sample size assumptions and their realization in critical care randomized trials. Registered
protocol: doi:10.17605/OSF.IO/7YNBT (version 1, 26 November 2026). Amendment dated 27 November to 9 December 2026.*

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

**12. Exploratory figures.** Three further descriptions were made from the extracted data, without new extraction. First, trends by publication year, for general and critical care journals, in the reporting of a planned sample size and of an assumed control-group rate, under-enrolment, early stopping, an observed control-group rate below the assumed rate, and a primary result with P < 0.05 (logistic regression on year). Second, for binary and time-to-event superiority trials with assumed and observed event rates, the power at the achieved standard error and, for trials with a significant result favouring the intervention, the expected exaggeration of the estimate (type M error) if the true effect were 100%, 50% or 25% of the effect assumed in the sample-size calculation. Third, the distribution of z values of primary results in superiority trials, taken from printed P values (inequalities as censored values) and fitted with a zero-mean normal model of the signal-to-noise ratio (van Zwet, Schwab and Senn, 2021), with the power across trials and the exaggeration of significant results that the fit implies.

**13. Additional data items suggested by co-investigators (post hoc).** After reading the first analysis, co-investigators asked for further trial characteristics. A seventh extraction prompt, applied to all included reports with the same two-extractor, panel and adjudication procedure and read with the article's back matter, records the countries where participants were enrolled and the country leading the trial, the disease area and the type of intervention (drug, device, procedure, care strategy or nutrition), whether earlier pilot or feasibility work was cited, and, for trials stopped early, whether the stop followed a pre-specified rule or a data monitoring committee recommendation. It also scores the nine PRECIS-2 domains from 1 (explanatory) to 5 (pragmatic); these scores are exploratory. A first pass averaged the two extractors without adjudication. A second pass, after the outcome results had been seen, replaced the second extractor with a newer model (GPT 6.2 Astra in place of GPT 6.1 Sol); domains on which the two extractors were two or more points apart were settled by the adjudicator, and the rest are the mean of the two. Two domains were set aside: recruitment, on which the extractors agreed poorly (weighted kappa 0.34 in the first pass, 0.52 in the second), and adherence, which did not apply in most reports. Reports without an open licence were scored by the panel, to which a ninth model (Qwen 4 35B-A3B) was added. A trial's PRECIS-2 summary is the mean of the other seven domains, analysed in thirds, because the extractors ranked trials alike but used the 1-5 scale differently. The first rule (mean of all nine domains, split at 3) is reported alongside, together with each domain on its own, models adjusted for sample size, and a sensitivity score of four pragmatic design features recorded as facts. The prompt was piloted on 15 reports and revised once. Further post hoc analyses: early stopping for slow recruitment or funding without benefit, harm or futility (operational stops); outcomes by funding type, disease area, intervention type, number of countries and PRECIS-2; under-enrolment below 80% of the planned size as a sensitivity analysis; and a comparison of included and excluded reports on registry records (ClinicalTrials.gov, ISRCTN and the registry's home country: sponsor class and site countries), because the open-access sample may over-represent some funders and countries. A list of all eligible reports, with the reason each was or was not included, is shared with the study materials.
