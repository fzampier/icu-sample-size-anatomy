Read this randomized trial report (with any attachments) and fill in every column below.

Rules:
- Use only the report and its attachments.
- Write NR when the report does not say; NA only where a column says so.
- Never compute. Do not add, subtract, average, convert or count to make a value.
- Numbers as printed, digits only, without units, % signs or thousands separators. A negative
  value keeps its minus sign.
- Arms. Control is the placebo, sham, no-treatment or usual-care arm. Intervention is the
  first experimental arm. When no arm is placebo, sham, no treatment or usual care (two
  active treatments, or groups with neutral names such as A and B), intervention is the arm
  named first in the title or, if the title names no arm, first in the abstract; control is
  the arm named next.
- Labels: write one of the listed labels exactly, in lower case.
- A quote column holds a phrase copied exactly from the report, at most 15 words, that supports
  the columns before it; no tabs or line breaks. NR when those columns are all NR or NA.
- Fill every column, every time.

The outcome: the first primary outcome, at the time point of the primary analysis, in the population
of the primary analysis.

Columns:
- primary_outcome: the first primary outcome, in a few words
- outcome_summary: how the report summarizes that outcome in each group. mean; median;
  proportion: the percentage or proportion of participants with an event; other; NR when no
  value per group is printed
- higher_is: for patients, is a higher value of this summary better or worse? better (e.g.
  ventilator-free days, survival, a function score where high is good); worse (e.g. deaths,
  days of ventilation, pain, a severity score); NR when the report does not let you tell
- value_intervention: that summary in the intervention group, as printed (for a proportion, the
  percentage; if only a count of participants with the event is printed, NR)
- value_control: that summary in the control group, as printed
- value_unit: the unit of those two values, in one or two words as printed (e.g. days, mmHg,
  points, %, hours, mL/kg); NR when no unit is given
- sd_intervention: the standard deviation of the outcome in the intervention group, as printed;
  NA when outcome_summary is not mean; NR when no standard deviation is printed (a standard
  error or confidence interval is not a standard deviation)
- sd_control: the same, in the control group
- values_quote
- assumed_difference: the difference between the groups that the sample size calculation was
  designed to detect, as one positive number as printed (e.g. 2 for a difference of 2 days, 10
  for an absolute difference of 10 percentage points, 25 for a 25% relative reduction, 0.5 for an
  effect size of 0.5 standard deviations). If the report prints only the two values assumed for
  the groups and no difference, NR. NR when there is no sample size calculation or it states no
  difference
- assumed_kind: what that number is. absolute: a difference in the unit of the outcome
  (including percentage points for a proportion); relative: a percentage of the control
  group's value; standardized: in standard-deviation units; ratio: a ratio between the groups
  (hazard, risk, odds or rate ratio); other. NA when assumed_difference is NR
- assumed_unit: the unit of assumed_difference, in one or two words as printed (e.g. days,
  mmHg, points, %); sd for a standardized difference; NA when assumed_difference is NR
- assumed_better: the group the sample size calculation expected to do better: intervention;
  control; NR when the report does not let you tell
- same_outcome: are the outcome and time point of the sample size calculation the same as
  those of value_intervention and value_control? yes; no; NR when the report does not let you
  tell or there is no sample size calculation
- assumed_quote

Return exactly 15 lines and nothing else, one per column in this order: the column name, a
tab, then the value. Start from this template and replace each ? with the value:

primary_outcome	?
outcome_summary	?
higher_is	?
value_intervention	?
value_control	?
value_unit	?
sd_intervention	?
sd_control	?
values_quote	?
assumed_difference	?
assumed_kind	?
assumed_unit	?
assumed_better	?
same_outcome	?
assumed_quote	?
