Read this randomized trial report (text, attachments and the attached images of its figures) and fill in
every column below.

Rules:
- Use only the report, its attachments and the attached images. Look at every image: a participant flow
  diagram (CONSORT diagram), when the report has one, is the first source for the numbers below.
- Write NR when the report does not say; NA when the column does not apply. Write 0 only when the report
  states that there were none.
- Numbers: digits only, without thousands separators, words or units. Do not round.
- Every number below counts participants (patients, or admissions when the report counts admissions),
  also in a cluster or stepped-wedge trial: there, count the participants enrolled in the randomized
  clusters, and give the number of clusters only in randomized_clusters. When the trial randomized
  something other than participants or clusters (flow_unit other: for example catheters, limbs or
  episodes), count those units. Leave out participants of a
  run-in, baseline or observational period who were not part of the randomized comparison.
- A list column holds one entry per randomized group, in the order the report uses, written
  label=number and separated by semicolons, for example: early=412; standard=405. Use short labels and the
  same labels in every list column. NR when the report gives no number per group.
- A quote column holds a phrase copied exactly from the report or from the diagram, at most 15 words,
  that supports the columns before it; no tabs or line breaks. NR when those columns are all NR or NA.
- Fill every column, every time.

Columns:
- diagram: image when a participant flow diagram is among the attached images; text when the report has
  no such image attached but describes the flow in the text or a table; none when it gives neither
- flow_unit: what was randomized: participants (individual patients), clusters (wards, units, hospitals
  or time periods) or other
- screened_n: the number of patients assessed or screened for eligibility (the first number of the flow,
  before any exclusion)
- screened_kind: what screened_n counts: assessed (patients assessed or screened for eligibility),
  eligible (the report starts from patients who already met the criteria), admitted (all patients admitted
  to the units or hospitals during recruitment), other; NR when screened_n is NR
- eligible_n: the number who met all eligibility criteria, when the report prints it; NR otherwise
- not_randomized_n: the number assessed but not randomized, in total
The next eight columns divide not_randomized_n by the reason given. Put each count the report gives
under the closest reason; NR for a reason the report does not give a count for.
- excl_not_eligible: did not meet an inclusion criterion or met an exclusion criterion of the protocol;
  when the report gives a count for each criterion, add them up
- excl_declined: the patient or the surrogate decision-maker declined or refused consent
- excl_no_surrogate: consent could not be sought: no surrogate available or reachable, patient unable
  to consent
- excl_clinician: the treating clinician declined, refused or judged the patient unsuitable (not a
  criterion of the protocol)
- excl_logistic: administrative or logistic reasons: research staff not available, outside working
  hours, patient missed or not approached, time window passed, no equipment, drug or bed, no interpreter
- excl_other_trial: enrolled in another study, or co-enrolment not allowed
- excl_other: other stated reasons
- excl_no_reason: not randomized with no reason given
- excl_exclusive: yes when each patient is counted under one reason (the counts add up to
  not_randomized_n); no when a patient can be counted under more than one reason; NR
- screen_quote
- randomized_n: the number of participants randomized, all groups together, before any exclusion after
  randomization (include participants later withdrawn, found ineligible or excluded from the analysis)
- randomized_groups: list; the number randomized to each group
- randomized_clusters: for a cluster or stepped-wedge design, the number of clusters randomized; NA
  for other designs
- post_random_excluded_n: participants randomized and then left out of every analysis (consent withdrawn
  or not obtained, found ineligible, randomized in error); 0 when the report says there were none or
  shows that everyone randomized was analysed
- treated_n: the number who started the intervention of their assigned group, all groups together; only
  when the report or the diagram gives it (do not assume that everyone randomized was treated)
- treated_groups: list; the number who started the assigned intervention in each group
- primary_groups: the labels of the groups compared in the analysis of the first primary outcome,
  separated by semicolons; all when every randomized group is compared
- analysed_n: the number of participants included in the analysis of the first primary outcome, over the
  groups in primary_groups
- analysed_groups: list; the number analysed for the first primary outcome in each of those groups
- analysed_scope: randomized (everyone randomized, as assigned), modified (those randomized less
  exclusions after randomization or participants without the outcome), per_protocol (only those who
  received or adhered to the intervention), subgroup (a stratum or subset named in advance as the
  primary analysis population), other; NR
- outcome_missing_n: participants of those groups whose first primary outcome was not observed (lost to
  follow-up, withdrew, missing data); 0 when the report says there were none or shows that the outcome
  was observed in everyone analysed
- imputed: yes when the primary analysis included participants whose outcome was imputed; no when the
  report says that no outcome was imputed (for example a complete-case analysis) or when
  outcome_missing_n is 0; NR otherwise
- flow_source: where randomized_n was read: diagram when it is printed in the flow diagram image;
  supplement when it is given only in an attachment; text otherwise (text or tables of the report)
- flow_quote
- recruit_start: the month recruitment or randomization started, as YYYY-MM (YYYY when only the year
  is given)
- recruit_end: the month recruitment or randomization ended, as YYYY-MM (YYYY when only the year is
  given)
- n_sites: the number of centres (hospitals or units) that recruited participants

Return exactly 33 lines and nothing else, one per column in this order: the column name, a tab,
then the value. Start from this template and replace each ? with the value:

diagram	?
flow_unit	?
screened_n	?
screened_kind	?
eligible_n	?
not_randomized_n	?
excl_not_eligible	?
excl_declined	?
excl_no_surrogate	?
excl_clinician	?
excl_logistic	?
excl_other_trial	?
excl_other	?
excl_no_reason	?
excl_exclusive	?
screen_quote	?
randomized_n	?
randomized_groups	?
randomized_clusters	?
post_random_excluded_n	?
treated_n	?
treated_groups	?
primary_groups	?
analysed_n	?
analysed_groups	?
analysed_scope	?
outcome_missing_n	?
imputed	?
flow_source	?
flow_quote	?
recruit_start	?
recruit_end	?
n_sites	?
