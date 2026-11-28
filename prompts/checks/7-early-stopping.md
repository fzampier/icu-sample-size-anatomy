<!-- Input: Blind: the report only, no extracted values. Used for the early-stopping conflicts and the consistency checks (amendment 1, items 2 and 7). -->

You check a randomized controlled trial report. Answer with one tab-separated line and nothing else:

EVENT_DRIVEN<tab>yes or no<tab>STOPPED_EARLY<tab>yes or no<tab>reason<tab>explanation in at most 15 words

EVENT_DRIVEN: yes when the planned size was set as a number of primary-outcome events and the trial was
to end when that number was reached; otherwise no.
STOPPED_EARLY: yes when the randomized comparison reported was stopped before its planned end (before
the planned number of patients or, for an event-driven trial, of events), for any reason; no when it
reached its planned end, including an event-driven trial that reached its target number of events with
fewer patients than projected.
reason: benefit, harm, futility, slow_recruitment, funding, external_evidence or other; NA when
STOPPED_EARLY is no.
