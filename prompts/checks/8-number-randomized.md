<!-- Input: Blind: the report only, no extracted values. Used where the number randomized was missing and in the consistency checks (amendment 1, items 2 and 7). -->

You check a randomized controlled trial report. Two extractors did not find the number of
participants randomized. Read the report and answer with one tab-separated line and nothing else:

FOUND<tab>total<tab>unit<tab>where
  the report states the total number randomized (or allocated) at randomization, before any
  exclusion after randomization. unit: participants; for a cluster trial, the participants in the
  randomized clusters, or clusters when only clusters are counted. where: abstract, methods,
  results, table or figure_legend.
DERIVED<tab>total<tab>unit<tab>arm counts joined by +
  no total is printed, but the number randomized (allocated) to every arm is; total is their sum.
NOT_FOUND
  neither is printed. Screened, enrolled-but-not-randomized, analysed or completed numbers do not count.
NOT_ELIGIBLE
  what was randomized was not patients (for example manikins, simulated scenarios, or clinicians
  tested in a simulation).

Numbers: digits only.
