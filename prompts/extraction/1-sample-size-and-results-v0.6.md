Read this randomized trial report (with any attachments) and fill one row of the table
below.

Rules:
- Use only the report and its attachments.
- Write NR when the report does not say. Silence is not "no": write no only when the
  report says no (stopped_early, cluster_randomized, multiplicity_adjusted, sensitivity_reported
  and data_sharing_statement are the exceptions, as defined below). NA only when the column cannot apply.
- Never compute. Do not add, subtract, average, convert or count to make a value. If the
  report gives men but not women, the women columns are NR, except in single-sex trials
  (see female_n).
- Numbers as printed, without units, % signs or thousands separators.
- Arms. Control is the placebo, sham, no-treatment or usual-care arm. Intervention is the
  first experimental arm. When no arm is placebo, sham, no treatment or usual care (two
  active treatments, or groups with neutral names such as A and B), intervention is the arm
  named first in the title or, if the title names no arm, first in the abstract; control is
  the arm named next.
- In a cluster-randomized trial every participant count means individual people, never
  clusters. If only the number of clusters is printed, participant counts are NR.
- Fill every column, every time.

Columns:
- n_randomized: number of participants randomized, as reported
- cluster_randomized: yes when groups of people (such as sites, practices, wards, teams,
  schools, villages or households) rather than individuals were the units randomized,
  including stepped-wedge designs; otherwise no. Never NR
- clusters_intervention, clusters_control: number of clusters randomized to each arm, as
  printed. NA when cluster_randomized is no. NR when no number per arm is printed
- planned_sample_size: the total number of participants the trial planned to enroll, as
  first specified; NR if only a per-arm number is printed
- alpha: significance level used for the sample size calculation
- power: power used for the sample size calculation
- sidedness: one-sided or two-sided, as stated for the sample size calculation or, if not
  stated there, for the analyses
- assumed_control_rate: control-group event rate assumed for the sample size calculation
- assumed_treatment_rate: intervention-group event rate assumed for the sample size calculation
- stopped_early: yes when the report says the trial was stopped or terminated before its
  planned end, for any reason (benefit, harm, futility, slow recruitment, funding, other);
  otherwise no. Never NR
- primary_outcome: the first primary outcome, in a few words
- estimate: the effect estimate for the first primary outcome as the abstract gives it (a
  difference, ratio or hazard ratio between the arms); if the abstract gives more than one,
  the first printed; if the abstract gives none, the main one in the results
- ci_low, ci_high: the confidence or credible interval of that same estimate
- p_value: the P value of that same comparison, as printed (e.g. 0.03, <0.001)
- intervention_label, control_label: the name of the arm you used as intervention and as
  control, in a few words, as the report names it
- n_intervention, n_control: number in each arm in the baseline table
- age_intervention, age_control: mean or median age in each arm in the baseline table
- female_n_intervention, female_n_control: number of women or girls in each arm (a count,
  not a percentage). If the trial enrolled only women or girls, the arm's number in the
  baseline table; if it enrolled only men or boys, 0
- analysis_population: population of the primary analysis as the report labels it (e.g.
  intention-to-treat, modified intention-to-treat, per protocol)
- analysed_intervention, analysed_control: number of participants included in the analysis
  of the primary outcome, per arm, as printed (in the results, tables or flow diagram)
- multiplicity_adjusted: yes when the report says the analyses were adjusted for multiple
  comparisons (e.g. Bonferroni or Holm correction, hierarchical or gatekeeping testing, a
  split alpha); otherwise no. Never NR
- sensitivity_reported: yes when the report calls an analysis of the primary outcome a
  sensitivity analysis; otherwise no
- data_sharing_statement: yes when the report has a data sharing statement, whatever it
  says; no when it has none
- protocol_available: yes when the report says the protocol is available (supplement,
  online or published), no when it says it is not, otherwise NR
- sap_available: the same for the statistical analysis plan
- funders: funders named in the funding statement, separated by semicolons

Return exactly two lines and nothing else: the header line, then your row, with columns
separated by tabs, in this order:

n_randomized	cluster_randomized	clusters_intervention	clusters_control	planned_sample_size	alpha	power	sidedness	assumed_control_rate	assumed_treatment_rate	stopped_early	primary_outcome	estimate	ci_low	ci_high	p_value	intervention_label	control_label	n_intervention	n_control	age_intervention	age_control	female_n_intervention	female_n_control	analysis_population	analysed_intervention	analysed_control	multiplicity_adjusted	sensitivity_reported	data_sharing_statement	protocol_available	sap_available	funders
