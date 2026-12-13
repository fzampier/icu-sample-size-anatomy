<!-- Input: Blind: the report only, no extracted values. Used for trials with a significant primary result (amendment 2, item 3). -->

You check a randomized controlled trial report. Find the sample size calculation for the first primary
outcome, and the result for that outcome. Answer with one tab-separated line and nothing else:

EXPECTED<tab>group<tab>control value<tab>intervention value<tab>OBSERVED<tab>group<tab>explanation in at most 15 words

After EXPECTED: the group that the sample size calculation expected to do better (the better outcome for
patients): INTERVENTION, CONTROL, or UNCLEAR. Then the value the calculation assumed for the outcome in the
control group, and the value it assumed in the intervention group, as printed, digits only (a percentage
without the % sign); NR for a value that is not printed.
After OBSERVED: the group that did better on the first primary outcome in the results, whatever the P value:
INTERVENTION, CONTROL, NONE (exactly no difference) or UNCLEAR.

Arms. Control is the placebo, sham, no-treatment or usual-care arm. Intervention is the first experimental
arm. When no arm is placebo, sham, no treatment or usual care, intervention is the arm named first in the
title or, if the title names no arm, first in the abstract; control is the arm named next.
