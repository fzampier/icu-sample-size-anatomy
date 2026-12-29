# Sample size assumptions and their realization in critical care randomized trials

Materials for the protocol registered on OSF, doi:[10.17605/OSF.IO/7YNBT](https://doi.org/10.17605/OSF.IO/7YNBT)
(registered 27 November 2026).

Fernando G. Zampieri, Justin A. Ezekowitz, Sean M. Bagshaw. University of Alberta, Edmonton, Canada.

## Contents

- `protocol/`: the registered protocol (version 1, 26 November 2026), in Word and Markdown.
- `amendments/`: dated amendments to the registered protocol. Amendment 1 (27 November to
  9 December 2026): an additional data item (planned sample size per group), re-checks after an audit
  of the decision trail (with the early-stopping rule for platform trials), derived assumed
  intervention-group rates as an additional analysis, the extended verification, a units check for
  continuous effects, an eligibility correction, consistency checks on agreed values, randomization
  design with matched planned and randomized numbers, supplements in old Word format, blind
  re-reads of planned totals, posterior probabilities of benefit and harm in Bayesian trials,
  exploratory figures (trends by year, type M error, distribution of z values), and further data
  items suggested by co-investigators (countries, disease area, intervention type, pilot work,
  how early stops were decided, and PRECIS-2 scores).
  Amendment 2 (9 to 12 December 2026): the effect ratio reported for all trials in which it can be
  calculated, values of the primary outcome in each group as a further source of the ratio, a check
  of the direction of assumptions in trials with a significant result, categories of the primary
  outcome and change over time, reporting across more than one paper, changes after internal review,
  eligibility after reading the full text and reports left out, a screen of extreme and inconsistent
  values, and a further extraction of the flow of participants (read with the figures of the
  report where these were held), recruitment and the basis of the sample-size calculation.
  Amendment 3 (22 to 28 December 2026): included and other eligible reports compared on their PubMed abstracts and
  on funding, and three reports excluded and four values corrected after a further review.
  Amendment 4 (27 and 28 December 2026): continuous outcomes compared through the P value (sensitivity analysis),
  whether confidence intervals excluded the assumed effect, and a Bayesian hierarchical model of the true effect
  as a fraction of the assumed effect.
- `amendments/clarification-search-queries.md` (13 December 2026): the two PubMed queries in full for each
  journal group; in the registration form the second query shows empty parentheses in place of the journal terms.
- `amendments/methods-note-2026-12-13.md` (13 December 2026): two procedures not described in the protocol or
  its amendments, with their dates: the comparison of included and other eligible reports on registry records
  (one registry record per report), and the re-read of pilot work in seven reports.
- `prompts/screening/`: the prompts given to the language models that screened PubMed records:
  primary trial report (v0.3), human participants (v0.1) and critically ill at randomization (v0.3).
- `prompts/extraction/`: the prompts given to the language models that extracted data from full
  texts: sample size and results (v0.6), governance and safety (v0.7), design and assumed effects
  (v0.1), funding and back matter (v0.2), and, under amendment 1, planned sample size per group (v0.1),
  design and matched planned and randomized numbers (v0.1), and trial characteristics and PRECIS-2
  (v0.2); under amendment 2, values of the primary outcome in each group (v0.1), flow of
  participants and recruitment (v0.3), basis of the sample-size calculation (v0.1) and PRECIS-2 scored from the introduction and methods sections of the report alone (v0.1); under amendment 3, the comparison of PubMed abstracts (v0.1).
- `prompts/checks/`: the instructions for the adjudicating model and for the consistency checks
  (outcome direction, event polarity, effect direction, assumed intervention-group rate, units of
  continuous effects, early stopping, number randomized, the planned-totals re-read, posterior
  probabilities in Bayesian trials and, under amendment 2, the direction of the assumptions in trials
  with a significant result, the category of the primary outcome and, on 13 December 2026, pilot work cited in seven reports). The first line of each file states what input followed the
  instructions.
- `reports/eligible_reports.csv`: the 1,648 eligible reports (PubMed ID, DOI, journal, year, registry
  numbers, journal group), whether each was included (642) and, if not, why (no open-access full
  text found, 981; full text not verifiable as the published or accepted version, 12; full text held
  but its terms of reuse could not be confirmed, 13). Twelve reports of the earlier list were excluded
  after the full text was read (amendment 2, item 7), and three more after a further review (amendment 3, item 8). Reports are identified by PubMed ID. The
  registry numbers are those in the PubMed record of each report; a blank field (646 reports) means
  that the record carries none, not that the trial was unregistered. Twenty-five records lack a DOI in this list.

- `docs/`: the online versions of Figures 4 and 5B of the article, with the assumed and observed effects of 256 trials
  and the estimated true effects of 41:
  <https://fzampier.github.io/icu-sample-size-anatomy/>.

Each prompt is the instruction given to the models, as a template: the text of the report, the names of its files or images, and the wording a given model's interface needs around them were added at each call. Code and the remaining extracted data and
results will be added at publication. Article text is not shared.

## Versions

- 1.0.0 (27 November 2026): registered protocol and the screening and extraction prompts.
- 1.1.0 (9 December 2026): amendment 1, the three extraction prompts added under it, the check
  prompts, and the list of eligible reports.
- 1.2.0 (12 December 2026): amendment 2, extraction prompts 8 to 11, check prompts 11 and 12, and the
  list of eligible reports after the exclusions of amendment 2.
- 1.2.1 (13 December 2026): wording of amendment 2 revised (its last paragraph describes the revisions), the two
  PubMed search queries in full, a methods note on the registry comparison and on the re-read of pilot work in
  seven reports, check prompt 13, and descriptions of the prompts as instruction templates. The list of
  eligible reports is unchanged.
- 1.2.2 (18 December 2026): same content as 1.2.1, issued again because version 1.2.1 was not archived on
  Zenodo. Only this entry and the version number of the record changed.
- 1.3.0 (28 December 2026): amendments 3 and 4, extraction prompt 12, and the list of eligible reports after the
  exclusions of amendment 3 (1,648 eligible, 642 included).
- 1.3.1 (28 December 2026): shorter wording of amendment 3 (item 8) and amendment 4 (item 10). No other change.
- 1.3.2 (28 December 2026): same content as 1.3.1, issued again for archiving on Zenodo.

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.

## Citation

Please cite the OSF registration (doi:10.17605/OSF.IO/7YNBT) and the archived release of this
repository.
