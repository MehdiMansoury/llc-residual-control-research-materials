# Research materials

This repository accompanies the manuscript “Switching-frequency regulation of an LLC resonant converter with a bounded model-based reinforcement-learning residual on an observer-based sliding-mode controller,” prepared for *Systems Science & Control Engineering* (Taylor & Francis).

## Study overview

The study examines switching-frequency regulation of a half-bridge LLC resonant converter using an observer-based super-twisting sliding-mode controller with a bounded TD-MPC2 residual. The manuscript defines the models, evaluation conditions, metrics, units, and interpretation of the reported results.

## Repository contents

- `figures/` contains PNG versions of the manuscript figures.
- `data/tables/manuscript_latex/` contains the LaTeX sources for the manuscript tables.
- `data/tables/` contains CSV versions and an Excel workbook of the tables, plus an index of table contents and units.
- `data/figure_data/` is provided for numerical data associated with figures.
- `algorithms/` contains selected implementation materials for the plant dynamics, classical controller, residual action, and reward.
- `CITATION.cff` provides citation metadata.
- `SUBMISSION_METADATA.md` records the target journal and submission details.
- `LICENSES.md` records the rights and license terms for this repository.
- `FILE_MANIFEST.csv` lists file sizes and SHA-256 checksums.

The LaTeX table sources preserve the manuscript table content and notation. Consult them if a CSV or workbook entry differs in formatting or transcription.

## Units

Use the units shown in each table heading and figure caption. The manuscript reports voltage in V or mV, frequency in Hz or kHz, current in A, time in s or ms, power in W, resistance in Ω, and normalized reward terms as dimensionless values. RMS and peak current are separate measures. Counts and percentages should be read with their denominator and scenario scope.

## Citation

Cite the associated manuscript and the archived repository version when using these materials. Once a Zenodo record is public, add its DOI to the manuscript’s Data Availability Statement and update the repository citation metadata. The official submission date and manuscript ID should be taken from the journal’s submission record.

## Rights and licensing

No reuse license has been assigned. The authors should confirm distribution rights for the figures, tables, and implementation materials and select the applicable license before public release. Third-party material remains subject to its original terms.

## Data Availability Statement

After the repository has been archived and its DOI is public, the manuscript may state: “The manuscript table sources, figures, and selected implementation materials associated with this study are available at [DOI].” Update the statement to match the contents and access terms of the final archived record.
