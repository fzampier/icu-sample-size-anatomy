<!-- Input: PubMed titles and abstracts, numbered, without the journal, the year or whether the report was included. Amendment 3, items 2 and 3 (28 December 2026). -->

Below are the PubMed titles and abstracts of randomized trials in critically ill patients, each headed by its number.
Fill one row of the table for each.

Rules:
- Use only the title and the abstract. Write NR when they do not say.
- Never compute. Do not add the groups up to make a total.
- One row per trial, in the order given, every column filled. No tabs or line breaks inside a cell.

Columns:
- id: the number that heads the abstract
- n_randomized: total number of participants randomized, as printed, digits only. When only a number enrolled,
  included or analysed is printed as the total, give that number. In a cluster trial, the participants, not the
  clusters. NR when only group sizes are printed.
- primary_named: yes when an outcome is called primary (or main, or the endpoint of the sample-size calculation);
  otherwise no
- outcome: the first primary outcome as written, kept short; when none is called primary, the
  first outcome compared between the groups in the results
- category: one label for that outcome, the first that fits:
  - ventilator_free_days: days alive and free of mechanical ventilation
  - other_free_days: any other count of days alive and free of something, or days alive at home or out of hospital
  - mortality: death or survival alone, at any time point, including time to death
  - composite_with_death: death combined with other events or states, or an ordinal or ranked scale with death as a level
  - duration_or_stay: time on a support or in a place, time to extubation, weaning or discharge, length of stay
  - clinical_event: a non-fatal clinical or procedural event or state, as occurring or not, or its time of onset
  - physiological_or_laboratory: a measured physiological, laboratory, imaging or drug-level variable
  - score_or_patient_reported: a severity or organ dysfunction score without death as a level, pain, sedation,
    function, cognition, strength, quality of life, symptoms
  - other: anything else (recruitment and feasibility, quality of care or protocol adherence), or too vague to tell
- hypothesis: noninferiority or equivalence when stated; otherwise superiority
- result: for that outcome, comparing the randomized groups:
  - favours_intervention: a difference in favour of the intervention, stated as significant, or with P < .05, or with
    an interval that excludes no effect. A process or physiological target moved in the intended direction counts.
  - favours_comparator: the same in favour of the comparator
  - no_difference: compared, and none of the above
  - NR: no comparison is given, or only group values with no test, interval or statement on the difference
  Two active treatments: the first named in the title is the intervention. More than two groups: the comparison given
  first. More than one primary outcome: the first. Primary analysis over per-protocol. For noninferiority or equivalence, judge
  the difference in the same way, not whether the margin was met.
- stopped_early: yes when the abstract says that the trial or comparison ended before its planned completion;
  otherwise NR

Return the header line and the rows, columns separated by tabs, and nothing else.

id	n_randomized	primary_named	outcome	category	hypothesis	result	stopped_early
