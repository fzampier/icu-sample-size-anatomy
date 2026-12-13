<!-- Input: three instructions used to give each report one category of primary outcome (amendment 2, item 4). The first was followed by the names of the primary outcomes as the extractors had recorded them, one per line, without the reports. The second was followed by the names that two coders had labelled differently, each with the two candidate labels. The third was followed by a report in which the two extractors' names led to different categories; %s stands for the two names. -->

## 1. Labels from the name of the outcome

Each line below is the name of the primary outcome of a randomized trial in critically ill patients,
as a number, a tab, then the name. Give each name one label.

Labels, in order of precedence (give the first that fits):
- ventilator_free_days: days alive and free of mechanical ventilation
- other_free_days: any other count of days alive and free of something (organ support, vasopressors, intensive
  care, hospital, delirium or coma), or days alive at home or out of hospital
- mortality: death (any or a specific cause) or survival, alone, at any time point, including time to death; not
  combined with any other event or state
- composite_with_death: death combined with other events or states in one outcome: "death or X"; alive without X
  or alive with a good functional state; an ordinal or ranked scale with death as a level
- duration_or_stay: time on a support or in a place: duration of ventilation or other organ support, time to
  extubation, weaning or discharge, length of stay
- clinical_event: a non-fatal clinical or procedural event or state, as occurring or not, or its time of onset
  (infection, kidney injury, delirium, reintubation, first-attempt success, need for a treatment)
- physiological_or_laboratory: a measured physiological, laboratory, imaging or drug-level variable
- score_or_patient_reported: a severity or organ dysfunction score without death as a level, pain, sedation,
  function, cognition, strength, quality of life, symptoms
- other: anything else (process, feasibility, adherence, amount of a treatment delivered, cost, family or staff
  outcomes) or a name too vague to tell

Return one line per name and nothing else: the number, a tab, then the label, exactly as written above.

## 2. Choice between candidate labels

Each line below is the name of the primary outcome of a randomized trial in critically ill
patients, with two candidate labels: a number, a tab, the name, a tab, the first label, a tab, the second label.
Pick the label that fits the name better.

Labels, in order of precedence (give the first that fits):
- ventilator_free_days: days alive and free of mechanical ventilation
- other_free_days: any other count of days alive and free of something (organ support, vasopressors, intensive
  care, hospital, delirium or coma), or days alive at home or out of hospital
- mortality: death (any or a specific cause) or survival, alone, at any time point, including time to death; not
  combined with any other event or state
- composite_with_death: death combined with other events or states in one outcome: "death or X"; alive without X
  or alive with a good functional state; an ordinal or ranked scale with death as a level
- duration_or_stay: time on a support or in a place: duration of ventilation or other organ support, time to
  extubation, weaning or discharge, length of stay
- clinical_event: a non-fatal clinical or procedural event or state, as occurring or not, or its time of onset
  (infection, kidney injury, delirium, reintubation, first-attempt success, need for a treatment)
- physiological_or_laboratory: a measured physiological, laboratory, imaging or drug-level variable
- score_or_patient_reported: a severity or organ dysfunction score without death as a level, pain, sedation,
  function, cognition, strength, quality of life, symptoms
- other: anything else (process, feasibility, adherence, amount of a treatment delivered, cost, family or staff
  outcomes) or a name too vague to tell

Return one line per name and nothing else: the number, a tab, then the label you pick (one of the two given).

## 3. Label from the report

Read this randomized trial report and give one label to its first primary outcome, at the time
point of the primary analysis. Two readers named the outcome differently: "%s" and "%s".

Labels, in order of precedence (give the first that fits):
- ventilator_free_days: days alive and free of mechanical ventilation
- other_free_days: any other count of days alive and free of something (organ support, vasopressors, intensive
  care, hospital, delirium or coma), or days alive at home or out of hospital
- mortality: death (any or a specific cause) or survival, alone, at any time point, including time to death; not
  combined with any other event or state
- composite_with_death: death combined with other events or states in one outcome: "death or X"; alive without X
  or alive with a good functional state; an ordinal or ranked scale with death as a level
- duration_or_stay: time on a support or in a place: duration of ventilation or other organ support, time to
  extubation, weaning or discharge, length of stay
- clinical_event: a non-fatal clinical or procedural event or state, as occurring or not, or its time of onset
  (infection, kidney injury, delirium, reintubation, first-attempt success, need for a treatment)
- physiological_or_laboratory: a measured physiological, laboratory, imaging or drug-level variable
- score_or_patient_reported: a severity or organ dysfunction score without death as a level, pain, sedation,
  function, cognition, strength, quality of life, symptoms
- other: anything else (process, feasibility, adherence, amount of a treatment delivered, cost, family or staff
  outcomes) or a name too vague to tell

Return one line and nothing else: the word label, a tab, then the label, exactly as written above.
