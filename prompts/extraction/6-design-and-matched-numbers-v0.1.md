Read this randomized trial report (with any attachments) and fill in every column below.

Rules:
- Use only the report and its attachments.
- Write NR when the report does not say; NA when the column does not apply.
- Numbers: digits only, without thousands separators, words or units.
- A quote column holds a phrase copied exactly from the report, at most 15 words, that supports
  the columns before it; no tabs or line breaks. NR when those columns are all NR or NA.
- Fill every column, every time.

The comparison reported: the randomized groups, and the stage of the trial, whose results this report
gives for its first primary outcome. In a trial with three arms that reports all three, it is all three
arms; in a platform trial reporting one intervention against its control, it is that intervention and
its concurrent control; in a factorial trial, it is everyone randomized.

Columns:
- design: how the trial was randomized; one or more of parallel, multi_arm, factorial, cluster,
  crossover, platform, stepped_wedge, other, separated by semicolons. parallel: each participant
  randomized once to one of two groups; multi_arm: more than two groups; factorial: two or more
  interventions randomized independently of each other; cluster: groups of participants (wards, units,
  hospitals, time periods) randomized rather than individuals; crossover: each participant receives
  more than one intervention in a randomized order; platform: one master protocol in which arms are
  added or dropped over time; stepped_wedge: clusters cross from control to intervention at
  randomized times
- n_arms: the number of groups randomized in the whole trial (a 2x2 factorial has 4)
- report_scope: whole when the comparison reported is the whole trial (all groups, all stages);
  part when the report gives some of the groups, one stage or part of a larger trial, or a substudy
- design_quote
- planned_n: the number of participants the trial planned to randomize to the comparison reported, as
  first specified; NR if the report prints no such number
- randomized_n: the number of participants randomized to the comparison reported
- planned_clusters: for a cluster or stepped-wedge design, the number of clusters planned, as first
  specified; NA for other designs
- randomized_clusters: for a cluster or stepped-wedge design, the number of clusters randomized; NA
  for other designs
- numbers_quote

Return exactly 9 lines and nothing else, one per column in this order: the column name, a tab,
then the value. Start from this template and replace each ? with the value:

design	?
n_arms	?
report_scope	?
design_quote	?
planned_n	?
randomized_n	?
planned_clusters	?
randomized_clusters	?
numbers_quote	?
