# Sample size assumptions and their realization in critical care randomized trials: protocol for a meta-research study

*Fernando G. Zampieri, Justin A. Ezekowitz, Sean M. Bagshaw. University of Alberta, Edmonton, Canada. Version 1, 26 November 2026.*

## Background

Randomized trials in critical care often end without demonstrating a difference between the
interventions compared. Whether a trial can detect a clinically important effect depends largely
on the assumptions made when its sample size is calculated, most importantly the expected event
rate in the control group and the size of the treatment effect. When these assumptions are
optimistic, trials are underpowered for the effects that are actually plausible, and neutral
results become difficult to interpret.

Earlier studies have described optimistic effect-size assumptions in critical care trials,
mostly in mortality trials and in limited samples [1-3]. A broader description is needed: one
that covers all outcome types and effect measures, follows trials from planning through
enrolment and early stopping to their observed results, and compares general medical with
critical care journals over two decades. Large language models now make it feasible to extract
these data from full texts at scale, provided that extraction is checked systematically.

This study is the critical care part of a larger meta-research project on randomized trials
published between 2006 and 2025. Parallel studies of cardiology trials and of trials published in
general medical journals share the same identification, screening and extraction methods; their
protocols are in development and will be posted separately.

## Objectives

Primary objective: to describe how randomized trials in critical care planned their sample size
(reporting of the calculation, assumed control event rate, assumed treatment effect and planned
sample size) and how the observed trial compared with its plan.

Secondary objectives:

- To describe enrolment against the planned sample size, early stopping and the reasons given
  for it.
- To compare the observed control event rate and the observed treatment effect with those
  assumed, across outcome types and effect measures.
- To describe design features relevant to sample size: hypothesis (superiority, non-inferiority,
  equivalence), Bayesian analysis, platform, factorial and adaptive designs, planned interim
  analyses and changes to the planned sample size.
- To compare these characteristics between general medical and critical care journals and
  across publication periods.

## Methods

### Design

Meta-research cross-sectional study of published reports of randomized controlled trials.

### Eligibility criteria

We include primary reports of randomized controlled trials that enrolled critically ill patients
(intensive or coronary care) at randomization, published between 2006 and 2025 in eight general
medical journals (New England Journal of Medicine, The Lancet, JAMA, BMJ, Annals of Internal
Medicine, JAMA Network Open, PLOS Medicine, BMC Medicine) or nine critical care and respiratory
journals (Critical Care Medicine, American Journal of Respiratory and Critical Care Medicine,
Intensive Care Medicine, Chest, Critical Care, Lancet Respiratory Medicine, Journal of Critical
Care, Critical Care and Resuscitation, Annals of Intensive Care). Secondary analyses, protocols,
and reports of non-randomized studies are excluded. Reports published online in 2025 with a 2026
print date are included.

### Information sources and selection

Reports were identified in PubMed and screened for eligibility as part of a larger project on
randomized trials in these journals. The search combines PubMed randomized-trial publication
types with a search of untagged records using randomization terms and trial registry
identifiers. Two language models from different developers (GPT-6 Luna, OpenAI; GLM 5.3 Flash,
Z.ai) classified each title and abstract independently as a primary trial report or not,
whether the endpoints apply to people (excluding animal, laboratory and wholly simulated
studies), and whether patients were critically ill at randomization (intensive or coronary
care). Disagreements went to a blind third classification by a model of another developer
(Claude, Anthropic), and the remaining ties to the investigators. Full texts were obtained only
from legally accessible sources: PubMed Central and Europe PMC, institutional and indexed
repositories, and openly licensed publisher copies. Of 1,664 eligible reports of trials in
critically ill patients, 671 (40%) had a legally accessible full text and form the sample.

### Validation of identification and screening

These steps were validated before data extraction:

- Search recall: an independent reference set of 140 critical care trials from a systematic
  review (PROSPERO CRD42024523786) was used to check the search. All 136 reference trials within
  the scope of the search were found (all 81 in the eight general journals).
- Primary trial reports: the two classifiers agreed on 97.8% of records in the general journals.
  An investigator audit of 150 randomly drawn records found no inclusion or exclusion error after
  reconciliation (weighted error 0.0%, 95% CI 0.0-4.0; 0.8%, 0.0-3.8, before reconciliation). An
  audit of 130 records from the critical care journals agreed with the screen in 126 (weighted
  inclusion or exclusion error 1.5%, 95% CI 0.2-5.3), and in all 130 after reconciliation.
- Human participants: the two classifiers agreed on 99.7% of 13,528 records, and all reference
  trials were classified as human. An investigator audit of 150 records found 1.2% (95% CI
  0.0-9.4) wrongly excluded after reconciliation; the frame was corrected accordingly.
- Critically ill at randomization: the two classifiers agreed on 95.6% of 12,782 primary
  reports; the labels were checked against an investigator's blinded audit of the 130 critical
  care records, and the audit answer was used where they differed.

### Data items

- Trial characteristics: journal, publication year, number randomized, participants per arm,
  cluster randomization, funding sources and industry support.
- Governance and risk-of-bias inputs: ethics approval, consent model (prior, deferred, waived),
  data monitoring committee, allocation concealment, blinding and blinded outcome assessment,
  analysis population.
- Sample-size calculation: whether reported; planned sample size; significance level; power;
  sidedness; hypothesis and non-inferiority or equivalence margin; the assumed control and
  intervention event rates; the measure and size of the assumed treatment effect (absolute or
  relative risk difference, risk ratio, odds ratio, hazard ratio, mean or standardized
  difference, win ratio); assumed standard deviation.
- Conduct: number randomized and analysed per arm, early stopping and its reasons, planned
  interim analyses, changes to the planned sample size, adaptive, platform, factorial and
  Bayesian designs.
- Results for the first primary outcome: outcome type; number of participants with the event per
  arm; person-time and event rates per unit of person-time, when reported, so that annualized
  rates can be compared across trials; the reported effect estimate, its measure, confidence
  interval and P value.
- Safety: participants with serious adverse events, deaths from any cause and discontinuations
  for adverse events, per arm; the period these cover; whether safety is listed among the
  outcomes; the primary safety endpoint and its result.

### Data extraction

Data are extracted from full texts with large language models using standardized prompts that
define each data item; the prompts are available as supplementary files. Two models (Claude Opus
5.5, Anthropic; GPT-6.1, OpenAI) extract each openly licensed report independently. Where they
disagree, the value given by a majority of a panel of eight further models (Table 1) is accepted
if it matches one of the two. Remaining disagreements are adjudicated by a third model (Claude Fable
5.2, Anthropic), which reads the report and chooses among the candidate values presented in
random order without their source, or provides its own value. Reports without an open licence
are processed only through services that do not retain data, and are extracted by the panel
alone, with a majority value required. Models are accessed under terms that exclude training on
the submitted content. Extracted values are standardized before analysis (numbers, "not
reported", "not applicable" and category labels). For items that require judgement (ethics
approval, consent, data monitoring committee, allocation concealment, blinding and funding),
the extracting models also record a short verbatim quote from the report, so that each value can
be traced to its source. Items usually reported at the end of an article (funding, data sharing,
availability of the protocol and statistical analysis plan, data monitoring committee, ethics
approval and consent) are extracted in a separate pass from text that includes the
acknowledgements, funding and declarations sections.

*Table 1. Language models used for data extraction.*

| Role | Model | Developer | Model identifier | Access |
|---|---|---|---|---|
| Extractor | Claude Opus 5.5 | Anthropic | claude-opus-5-5 | Claude subscription, no training on inputs |
| Extractor | GPT-6.1 | OpenAI | gpt-6.1-sol | Codex subscription, no training on inputs |
| Adjudicator and checks | Claude Fable 5.2 | Anthropic | claude-fable-5-2 | Claude subscription, no training on inputs |
| Panel | GPT-6 Luna | OpenAI | openai/gpt-6-luna | OpenRouter, zero data retention (Azure) |
| Panel | MiMo v2.6 Flash | Xiaomi | xiaomi/mimo-v2.6-flash | OpenRouter, zero data retention (DeepInfra) |
| Panel | MiMo v2.6 Pro | Xiaomi | xiaomi/mimo-v2.6-pro | OpenRouter, zero data retention (DeepInfra) |
| Panel | MiniMax M3.1 Flash | MiniMax | minimax/minimax-m3.1-flash | OpenRouter, zero data retention (Together) |
| Panel | MiniMax M3 | MiniMax | minimax/minimax-m3 | OpenRouter, zero data retention (Parasail) |
| Panel | DeepSeek V4.1 Flash | DeepSeek | deepseek/deepseek-v4.1-flash | OpenRouter, zero data retention (DeepInfra) |
| Panel | Beam 1.0 | Reflection AI | reflection/beam-1.0-501b-a23b | OpenRouter, zero data retention (Nebius) |
| Panel | Kimi K3.1 Pro | Moonshot AI | moonshotai/kimi-k3.1-pro | OpenRouter, zero data retention (Relace) |

Prompts were developed on separate sets of trial reports; 105 of the 671 included reports were
used during prompt development and are excluded from the verification sample.

### Consistency checks

Three checks address errors that each data item could pass individually. For trials with both an
assumed and an observed control event rate, the adjudicating model judges whether the assumed
rates and the counted events refer to the same event, its complement (for example, assumed
survival and counted deaths; observed rates are then inverted), or a different outcome or time
point (excluded from the control-rate and effect analyses). It also judges whether the event is
one patients wish to avoid or to reach; rates of desirable events are expressed as their
complements, so that all rates refer to adverse events. For superiority trials whose assumed
effect and reported estimate are on comparable measures, it judges whether the estimate went in
the assumed direction, in the opposite direction, showed no difference, or referred to a
different outcome, time point or unit (excluded). For reports without an open licence, these
checks are made by one panel model.

### Verification

Forty reports are drawn at random from those not used in prompt development, half from trials
with both an assumed and an observed control event rate. The adjudicating model re-extracts the
openly licensed reports independently, and agreement with the final values is reported for the
main analysis items. An investigator then verifies the final values of up to 20 of these
reports, taken in random order (25 sample-size, outcome and design values each), against the
full text; values judged incorrect are adjudicated by the third model, blinded to the source of
each value. Agreement is reported with 95% confidence intervals.

### Definitions

- Observed event rate per arm: participants with the primary-outcome event divided by
  participants analysed (or randomized, when the number analysed is not reported), for binary
  and time-to-event primary outcomes.
- Control event rate difference: observed minus assumed control event rate.
- Effect ratio: the observed effect divided by the assumed effect. For event rates, absolute
  risk differences are compared; for ratio measures, the logarithms of the observed and assumed
  ratios; for continuous outcomes, the observed and assumed mean (or standardized) differences.
  A ratio of 1 indicates an effect as large as assumed; a negative ratio, an effect in the
  opposite direction. Trials assuming no difference are excluded.
- Under-enrolment: fewer than 90% of the planned sample size randomized; over-enrolment: more
  than 110%.
- Statistically significant primary result: reported P < 0.05.

### Statistical analysis

The analysis is primarily descriptive. Proportions are reported with 95% Wilson confidence intervals and
continuous measures as medians with interquartile ranges. Results are presented overall, by
journal group (general medical vs critical care) and by publication period (2006-2010,
2011-2015, 2016-2020, 2021-2025). To describe selection by full-text access, the included
reports are compared with the eligible reports without an accessible full text by journal,
journal group and publication period. Denominators exclude missing values; items not reported are
counted as not reported. In a sensitivity analysis, all analyses are repeated using only values
on which the two primary extracting models agreed.

## Limitations

The study is restricted to reports with a legally accessible full text, which depends on journal
policy, funder mandates and publication year; results may not apply to trials published behind
paywalls. The comparison with eligible reports without full text describes, but cannot remove,
this selection. Values are extracted by language models; the agreement and verification
estimates describe the remaining error. Only what reports state can be captured: items not
reported are counted as such and not inferred.

## Updates and extensions

The study is designed to grow. Further reports can be added, from later publication years, from
additional journals, or as more full texts become legally accessible; they pass through the same
identification, screening, labelling, extraction, checks and verification. New data items can be
added through further extraction prompts applied to all included reports with the same
two-extractor, adjudication and verification procedure. Each extension is dated in the version
history, with its prompts, and results are reported for the original and the extended sample.

## Ethics and dissemination

The study uses published trial reports only and involves no human participants; ethics approval
is not required. Results will be submitted for publication in a peer-reviewed journal. Code,
prompts and extracted data (without article text) will be made publicly available on OSF at
publication. Full texts are not shared.

## Use of language models

Language models are the data extraction instruments described above. Claude (Anthropic) also
assisted with code and with drafting this protocol, which the authors reviewed and approved.

## Acknowledgements

We thank Josh Butcher for the reference set of critical care trials from his systematic review
(PROSPERO CRD42024523786), used to check the search.

## Funding and competing interests

No specific funding. The authors declare no competing interests.

## Status and version history

The study is exploratory and ongoing; data extraction and analyses are in progress.
Any change to this protocol will be dated and described here.

- Version 1, 26 November 2026.

## References

1. Aberegg SK, Richards DR, O'Brien JM. Delta inflation: a bias in the design of randomized
   controlled trials in critical care medicine. Crit Care. 2010;14(2):R77.
   doi:10.1186/cc8990
2. Harhay MO, Wagner J, Ratcliffe SJ, et al. Outcomes and statistical power in adult critical
   care randomized trials. Am J Respir Crit Care Med. 2014;189(12):1469-1478.
   doi:10.1164/rccm.201401-0056CP
3. Ridgeon EE, Bellomo R, Aberegg SK, et al. Effect sizes in ongoing randomized controlled
   critical care trials. Crit Care. 2017;21(1):132. doi:10.1186/s13054-017-1726-x
