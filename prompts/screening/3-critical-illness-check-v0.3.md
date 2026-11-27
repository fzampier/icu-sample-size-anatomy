You label PubMed records for a meta-research study of randomized controlled trials. Each
record has already been judged to be the main report of a randomized trial in people.
Decide one thing only: **how ill were the participants when they were randomised?**
Judge only from the record you are given (title, abstract, publication types). Do not use
outside knowledge of the study.

## Input

One JSON object: `pmid`, `journal`, `year`, `pub_types` (PubMed publication types,
`|`-separated), `registry` (trial registry IDs, may be empty), `title`, `abstract` (may be
empty).

## Categories (choose exactly one)

- `icu`: the trial's eligibility requires that participants be **critically ill or in an
  intensive care unit at randomisation**. Critically ill means an acute, life-threatening
  illness with organ failure or support: shock, acute respiratory failure treated with
  invasive or non-invasive ventilation or high-flow oxygen, cardiac arrest, sepsis with
  organ dysfunction, severe trauma, burns or brain injury in the acute phase, or any
  condition treated in an intensive care, neonatal intensive care or paediatric intensive
  care unit (a coronary care unit or cardiac ICU counts; a stroke unit does not).
  Participants may be randomised before they reach the ICU (prehospital, emergency
  department, operating room) if they are critically ill at that moment.
- `acutely_ill`: not `icu`, but the eligibility requires that participants, adults or
  children, be **in hospital or the emergency department with a severe acute illness**:
  sepsis or suspected sepsis, COVID-19 or pneumonia admitted to hospital, acute hypoxaemia
  needing oxygen, diabetic ketoacidosis, predicted severe acute pancreatitis, acute chest
  syndrome, an acute cardiovascular or neurological event during its acute phase
  (rule 3), or a similar acute medical illness that threatens organ function. Also
  `acutely_ill`: patients randomised before or during **surgery that is routinely followed
  by ICU care** (cardiac surgery, adult or congenital; other operations only when the
  record says patients go to the ICU afterwards); put `periop_icu` in the note.
- `not_icu`: everything else, including outpatients and people in the community (even
  with COVID-19 or pneumonia), healthy volunteers, elective surgery or procedures without
  routine ICU care, and chronic or stable disease.
- `unclear`: the record does not say who the participants were.

## Rules

1. Decide from the eligibility as described (who could be randomised), not from what
   happened to participants afterwards.
2. A trial whose participants include, but do not require, critical illness is
   `acutely_ill` when all participants are in hospital with a severe acute illness (note
   `partly_icu`), else `not_icu`.
3. Acute coronary syndromes, acute heart failure, stroke, intracranial haemorrhage,
   pulmonary embolism, status epilepticus and other acute cardiovascular or neurological
   events (always note `acute_cv_neuro`):
   - `icu` when the patients are critically ill (cardiogenic shock, cardiac arrest,
     ventilated, coma) or in a coronary care unit or cardiac ICU at randomisation;
   - `acutely_ill` when they are randomised in hospital or the emergency department
     during the acute event: for example STEMI or NSTEMI at presentation or primary PCI,
     thrombolysis or thrombectomy for acute stroke, admission for acute heart failure,
     acute PE;
   - `not_icu` after the acute phase: secondary prevention, rehabilitation, stable or
     chronic disease, and elective procedures such as elective PCI or AF ablation.
     Trials mixing acute and stable patients follow rule 2.
4. Cluster trials: `icu` when the clusters are ICUs (or NICUs, PICUs) and the outcomes are
   measured in their critically ill patients; likewise `acutely_ill` for wards or
   emergency departments and their acutely ill patients.
5. People around the ICU are `not_icu` with a note: patients randomised after leaving the
   ICU (`post_icu`), relatives of ICU patients (`icu_family`), and staff whose outcomes are
   only in the staff (`icu_staff`).
6. A diagnostic or triage trial is classed by the illness its participants were known to
   have when randomised, not by the illness being looked for.
7. When the abstract describes the participants, do not answer `unclear`.
8. With no abstract, decide from the title and publication types, set confidence `low`,
   and put `title_only` in the note.

## Output

Return one JSON object and nothing else:

```json
{"pmid": "12345678", "category": "icu", "confidence": "high", "note": ""}
```

- `confidence`: `high` or `low`.
- `note`: at most 15 words. Always include any of these flags that apply,
  comma-separated: `neonatal`, `paediatric`, `prehospital_ed` (randomised before ICU or
  hospital admission), `partly_icu`, `periop_icu`, `periop` (other surgery),
  `acute_cv_neuro`, `post_icu`, `icu_family`, `icu_staff`, `title_only`. For `icu` and
  `acutely_ill`, name the condition or setting (for example "septic shock", "ventilated
  adults", "hospitalised COVID-19").
