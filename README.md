Accent Bias Audit for Speech-Based AI

Author: Jacob Darby
Faculty sponsor: Suresh Pokharel

OVERVIEW
This repository contains the code for an independent study, "Evaluating
Accent and Dialect Bias in Speech-Based AI." The study asks how limited
accent representation in adaptation data affects speech recognition, and
whether the resulting errors change downstream scores.

The project compares three conditions using Mozilla Common Voice English
speech:
  1. An unmodified pretrained speech-recognition model (baseline).
  2. A model adapted on a single accent group.
  3. A model adapted on balanced multi-accent data.

Each model feeds a simulated screening pipeline:
  audio -> speech recognition -> transcript -> fixed rubric-based scorer

Every response is scored from both the reference transcript and the
automatic transcript. This separates two effects: transcription disparity
and downstream scoring disparity.

WHAT IT MEASURES
  - Word error rate, cross-group error gap, and worst-group performance
  - Score distortion, matched-content score gap, and decision-flip rate
  - Speaker-level uncertainty estimates

AUDIT TOOL
A transparent, rule-based auditor takes these measurements and assigns one
of four categories:
  - Meets study criteria
  - Needs review
  - Fails study criteria
  - Insufficient evidence
It then recommends follow-up tests, such as rebalancing the adaptation data
or collecting more evaluation data. An optional learned classifier may be
compared against it.

SCOPE AND LIMITATIONS
  - This is a research tool for studying model behavior. It is NOT a hiring
    tool and must not be used for employment decisions.
  - The data is read speech, not job-interview speech. Results do not show
    validity for real hiring.
  - The scorer evaluates only observable task content. It does not infer
    personality, ability, or employability.
  - Accent and dialect are treated as separate variables. Group differences
    alone do not establish cause.
  - Conclusions apply only to the datasets, models, and tasks tested. Null
    and contradictory findings will be reported.

REPOSITORY LAYOUT (planned)
  configs/     experiment and split configs
  data/        manifests only (no raw audio committed)
  main/         preprocessing, training, evaluation, scoring, audit
  notebooks/   feasibility review and analysis
  reports/     audit reports and figures

DATA AND LICENSES
Common Voice is released under CC0. Raw audio is not stored in this repo.
If the optional CORAAL extension is added, it uses a separate
non-commercial, share-alike license, and its results will be reported
separately.