# Sample size assumptions and their realization in critical care randomized trials

Materials for the protocol registered on OSF, doi:[10.17605/OSF.IO/7YNBT](https://doi.org/10.17605/OSF.IO/7YNBT)
(registered 27 November 2026).

Fernando G. Zampieri, Justin A. Ezekowitz, Sean M. Bagshaw. University of Alberta, Edmonton, Canada.

## Contents

- `protocol/`: the registered protocol (version 1, 26 November 2026), in Word and Markdown.
- `amendments/`: dated amendments to the registered protocol. Amendment 1 (27 November to
  8 December 2026): an additional data item (planned sample size per group), re-checks after an audit
  of the decision trail (with the early-stopping rule for platform trials), derived assumed
  intervention-group rates as an additional analysis, the extended verification, a units check for
  continuous effects, an eligibility correction, consistency checks on agreed values, randomization
  design with matched planned and randomized numbers, supplements in old Word format, blind
  re-reads of planned totals, and posterior probabilities of benefit and harm in Bayesian trials.
- `prompts/screening/`: the prompts given to the language models that screened PubMed records:
  primary trial report (v0.3), human participants (v0.1) and critically ill at randomization (v0.3).
- `prompts/extraction/`: the prompts given to the language models that extracted data from full
  texts: sample size and results (v0.6), governance and safety (v0.7), design and assumed effects
  (v0.1), funding and back matter (v0.2), and, under amendment 1, planned sample size per group (v0.1)
  and design and matched planned and randomized numbers (v0.1).
- `prompts/checks/`: the instructions for the adjudicating model and for the consistency checks (9: the planned-totals re-read; 10: posterior probabilities in Bayesian trials)
  (outcome direction, event polarity, effect direction, assumed intervention-group rate, units of
  continuous effects, early stopping, number randomized). The first line of each file states what input followed the instructions.

Each prompt is the exact text given to the models. Code, extracted data and results will be added
at publication. Article text is not shared.

## Versions

- 1.0.0 (27 November 2026): registered protocol and the screening and extraction prompts.
- 1.1.0: amendment 1, the call 5 and call 6 extraction prompts and the check prompts (including the units check, early stopping and number randomized).

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). See `LICENSE`.

## Citation

Please cite the OSF registration (doi:10.17605/OSF.IO/7YNBT) and the archived release of this
repository.
