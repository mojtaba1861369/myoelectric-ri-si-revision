Supplementary materials, Access-2026-54772 (revision)

This repository contains the revision analysis scripts and derived CSV outputs.
The original analyses are in https://github.com/hanyubai/myoelectric-ri-si
(commit 62fc4af49aafe143f6f07eed42e118e66d2f0c00).

Structure:
  scripts/              revision_analyses.py, covariance_estimator_sensitivity.py, figs.py
  results/              CSV outputs of scripts/revision_analyses.py
  results_covariance/   UniBo-INAIL covariance-estimator outputs

Revision commit: see the latest commit in this repository.
Original commit: 62fc4af49aafe143f6f07eed42e118e66d2f0c00 (hanyubai/myoelectric-ri-si)

Commands: see Section S10 of the Supplementary Materials.

Not computed (requires raw DB6/GRABMyo recordings): diagonal and Ledoit-Wolf covariance
estimators for DB6 and GRABMyo; calibration-validation error for GRABMyo at 1 s and 2 s
and for DB6 at 2 s. Covariance-estimator results are reported for UniBo-INAIL at 1 s only;
DB6 calibration-validation error at 1 s is reported.
