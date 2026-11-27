Read this randomized trial report (with any attachments) and fill in every column below.

Rules:
- Use only the report and its attachments.
- Write NR when the report does not say. Silence is not "no": write no only when the
  report says no (bayesian, platform, factorial, adaptive and sample_size_changed are the
  exceptions, as defined below). NA only where a column says so.
- Never compute. Do not add, subtract, average, convert or count to make a value.
- Numbers as printed, without units or thousands separators. Leave out % signs, except in
  assumed_effect and margin, which keep a % sign when the report prints one.
- Arms. Control is the placebo, sham, no-treatment or usual-care arm. Intervention is the
  first experimental arm. When no arm is placebo, sham, no treatment or usual care (two
  active treatments, or groups with neutral names such as A and B), intervention is the arm
  named first in the title or, if the title names no arm, first in the abstract; control is
  the arm named next.
- Labels: write one of the listed labels exactly, in lower case.
- Fill every column, every time.

Columns:
- primary_outcome: the first primary outcome, in a few words
- primary_outcome_type: the type of that outcome. binary: each participant has the event or
  not by a fixed time (e.g. death at 28 days); time_to_event: time until an event, analysed
  as survival or hazard; continuous: a measurement or score analysed as a mean or median
  (e.g. a cognitive score, length of stay); ordinal: ordered categories analysed as such
  (e.g. modified Rankin scale, WHO clinical progression scale); count: a number of days,
  events or episodes per participant analysed as a count (e.g. ventilator-free days analysed
  as counts); hierarchical: a ranked composite analysed with a win ratio, win odds or
  similar; other
- hypothesis: the hypothesis tested for the first primary outcome. superiority: the trial
  tests whether one arm is better, whether or not the word is used; non_inferiority or
  equivalence: only when the report says so. Never NR
- margin: the non-inferiority or equivalence margin, as printed. NA when hypothesis is
  superiority; NR when no margin is printed
- margin_measure: the measure the margin is on, with the labels of assumed_effect_measure.
  NA when hypothesis is superiority; NR when no margin is printed
- assumed_effect_measure: the measure of the effect the sample size calculation assumed
  between the arms. risk_difference: an absolute difference in event proportions, or two
  event proportions with no other measure named; relative_reduction: a relative reduction
  (or increase) in risk; risk_ratio; odds_ratio; hazard_ratio; mean_difference: a
  difference in means or medians of a continuous outcome; standardized_difference: an
  effect size in standard-deviation units (e.g. Cohen's d); win_ratio: a win ratio, win
  odds or probability of benefit; other. NR when there is no sample size calculation or it
  states no effect
- assumed_effect: the size of that effect, as printed (e.g. 0.75 for a hazard ratio, 25% for
  a 25% relative reduction, 10% for an absolute reduction of 10 percentage points, 3 for a
  difference of 3 points). Write differences as positive numbers; ratios as printed. NA
  when assumed_effect_measure is NR
- assumed_sd: the standard deviation assumed for a continuous outcome in the sample size
  calculation, as printed. NA when assumed_effect_measure is not mean_difference; NR when no
  standard deviation is printed
- estimate: the effect estimate for the first primary outcome as the abstract gives it (a
  difference, ratio or hazard ratio between the arms); if the abstract gives more than one,
  the first printed; if the abstract gives none, the main one in the results
- estimate_measure: the measure of that estimate. risk_difference; risk_ratio; odds_ratio;
  hazard_ratio; rate_ratio; mean_difference; median_difference; standardized_difference;
  win_ratio (win ratio or win odds); other. NR when estimate is NR
- bayesian: yes when the primary analysis was Bayesian (prior distributions, posterior
  probabilities, credible intervals); otherwise no. Never NR
- platform: yes when the report says the trial is a platform trial or part of one (several
  interventions or domains tested under one master protocol, with arms that can be added or
  dropped); otherwise no. Never NR
- factorial: yes when participants were randomized to two or more interventions at once in
  a factorial design (e.g. 2x2); otherwise no. Never NR
- adaptive: yes when the report describes a pre-planned adaptive design: response-adaptive
  randomization, sample-size re-estimation, adding or dropping arms, or adaptive stopping
  rules beyond fixed interim analyses; otherwise no. Never NR
- interim_analyses: the number of planned interim analyses of efficacy, futility or both,
  as printed. 0 when the report says there were none; NR when it does not say how many
- sample_size_changed: yes when the report says the planned sample size was changed after
  the trial started (re-estimation, amendment, or a revised target); otherwise no. Never NR
- stop_reason: when the report says the trial was stopped or terminated before its planned
  end, the reason or reasons: benefit, harm, futility, slow_recruitment, funding,
  external_evidence, other; separated by semicolons. NA when the trial was not stopped
  early; NR when it was stopped but no reason is given

Return exactly 17 lines and nothing else, one per column in this order: the column name, a
tab, then the value. Start from this template and replace each ? with the value:

primary_outcome	?
primary_outcome_type	?
hypothesis	?
margin	?
margin_measure	?
assumed_effect_measure	?
assumed_effect	?
assumed_sd	?
estimate	?
estimate_measure	?
bayesian	?
platform	?
factorial	?
adaptive	?
interim_analyses	?
sample_size_changed	?
stop_reason	?
