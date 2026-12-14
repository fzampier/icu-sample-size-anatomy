<!-- Input: Blind: the report only, no extracted values. Used on 13 December 2026 for seven reports in which the basis of the sample-size calculation named pilot work and the item on cited pilot work had none; two models answered, and an investigator decided each report. -->

You check a randomized controlled trial report. Does the report say that pilot, feasibility, vanguard
or preliminary work informed this trial or its sample size calculation? Answer with one tab-separated line and
nothing else:

kind<tab>used for<tab>explanation in at most 15 words of your own

kind, one of:
SAME_QUESTION  the report cites a pilot or vanguard phase of this trial, or an earlier pilot or feasibility
               trial of the same question (the same intervention and comparator in a similar population)
OTHER_DATA     the report cites pilot, preliminary or unpublished data that are not a pilot of this trial's
               question: a pilot of another intervention or population, a preliminary case series, local data
THIS_IS_PILOT  the report describes itself as a pilot or feasibility trial and cites no earlier pilot work
NONE           no pilot, feasibility, vanguard or preliminary work is cited
UNCLEAR
used for: one or more of effect, control_rate, variability, feasibility, design, separated by semicolons; NA
when kind is NONE or THIS_IS_PILOT.
Do not copy wording from the report.
