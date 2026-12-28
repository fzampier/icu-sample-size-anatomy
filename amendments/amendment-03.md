# Amendment 3 to the protocol

*Sample size assumptions and their realization in critical care randomized trials. Registered protocol:
doi:10.17605/OSF.IO/7YNBT (version 1, 26 November 2026). Amendment dated 22 to 28 December 2026. Amendments 1 and 2 are unchanged.*

**1. Comparison of included and other eligible reports.** The study includes only reports with a legally accessible
full text (642 of 1,648 eligible). The protocol planned to describe this selection by journal, journal group and
period, and registry records were also compared (methods note of 13 December 2026). The comparison is extended to what the PubMed abstract gives for both groups of reports.

**2. Data.** The title and abstract of every eligible report were retrieved from PubMed (abstract available for 1,630
of 1,648: 639 of 642 included, 991 of 1,006 others). For both groups, all values come from the abstract; full-text
values of included reports are not used in the comparison.

**3. Extraction.** For each abstract: the number of participants randomized, whether a primary outcome is named, the
first primary outcome (the first outcome compared when none is named) and its category (the same categories as in the
main analysis), the hypothesis, whether the result favours the intervention, favours the comparator or shows no
significant difference, and whether the trial is said to have stopped early. Two models from different developers (Claude Fable 5.2 and
GPT-6.3 Astra) read each abstract independently, without journal, year or inclusion status, and a third (Claude Opus 5.5)
settled the values on which they differed without knowing their source. In a first run one model had made all the readings; the article uses
the second run and reports the main difference from the first. Prompt: `prompts/extraction/12-abstract-comparison-v0.1.md`.

**4. Analysis.** Each measure is given for included and other reports, in all journals, in the journals that have both,
by journal group and by 5-year period, with Wilson 95% confidence intervals for proportions. Adjusted differences come
from a linear regression on inclusion, journal and 5-year period with HC3 standard errors (number randomized on the
log scale). A second method averages the differences within journal and period.

**5. Accuracy.** Values read from the abstract are compared with the full-text values of included reports.

**6. Limits.** Assumed effects are not given in abstracts, so the ratio of the observed to the assumed effect cannot be
calculated for reports that were not included. Early stopping is not always mentioned in an abstract.

**7. Funding of included and other reports.** Funding was extracted from the full text of included reports only. For both
groups, three other sources are used: the research support publication types in PubMed, the lead sponsor and
collaborators of the linked ClinicalTrials.gov record with the registry's sponsor class, and the funding line that four
journals print in the abstract. U.S. federal support (any source) and company involvement (registry or abstract) are
compared as in item 4, and the differences in item 4 are repeated with U.S. federal support added to
the model (given in the article) and, in reports with registry or abstract information on companies, with both added. The registry class
was corrected for 15 records (8 with no company, 7 naming a company but classed otherwise).

**8. Reports excluded and values corrected after a further review (22 December 2026).** A model from a third developer (Gemini, Google)
reviewed the manuscript and the analysis and compared the extracted values with the text of 90 reports under a Creative
Commons licence, 60 of them drawn at random. After the passages concerned had been checked in the reports, an investigator
excluded three included reports: one that allocated participants by odd or even number (PubMed ID 20426834), an earlier
report of the same programme with the same registration number (19814793), and one that randomized participants at or after
the end of intensive care (38689346). Two P values were corrected (36226977, a one-sided value of .029 doubled to .058;
34981245, .11) and two recruitment targets (29784057, 134; 40608082, 345). The analysed sample is 642 of 1,648 eligible
reports, in place of the 645 of 1,651 given in amendment 2, and the list of eligible reports follows it. The rule that a
trial whose fixed recruitment period ended short of the target then in force counts as stopped early, applied before this review, is now
stated in the article.
