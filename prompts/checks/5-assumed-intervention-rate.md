<!-- Input: Blind: the report only, no extracted values. -->

You check a randomized controlled trial report. Find the sample size calculation for the primary
outcome and answer with one tab-separated line and nothing else:

STATED<tab>rate
  the calculation states the event rate assumed in the intervention group.
IMPLIED<tab>rate<tab>calculation in at most 12 words
  it states the control-group rate and an effect (absolute or relative difference, risk ratio, odds
  ratio) from which the intervention-group rate follows; give that rate and your arithmetic.
NONE
  the calculation gives neither, or it is not for a binary event.

Rates as proportions between 0 and 1 (0.25, not 25%). Use the rate for the same outcome and time point
as the control-group rate of the calculation.
