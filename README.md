# Research materials for LLC converter control

This repository accompanies “Switching-frequency regulation of an LLC resonant converter with a bounded model-based reinforcement-learning residual on an observer-based sliding-mode controller,” prepared for *Systems Science & Control Engineering* (Taylor & Francis).

The study concerns switching-frequency regulation in a half-bridge LLC resonant converter. It combines an observer-based super-twisting sliding-mode controller with a bounded TD-MPC2 residual. The manuscript defines the model, evaluation conditions, metrics, units, and interpretation of the reported results.

## Zenodo record

The published `v1.0.0` archive is available at [https://doi.org/10.5281/zenodo.24985636](https://doi.org/10.5281/zenodo.24985636). Use the [concept DOI](https://doi.org/10.5281/zenodo.24985635) to resolve the latest version in this record. This GitHub repository is the source for the archived release.

## Repository contents

- `figures/` contains ten PNG manuscript figures, including the converter schematic, tank waveforms, control diagram, operating traces, scenario comparisons, and training returns.
- `data/tables/` contains CSV transcriptions, an Excel workbook, a table index, and LaTeX table sources.
- `data/figure_data/` contains documentation for figure-series data and units.
- `algorithms/` contains selected implementation materials for the LLC plant dynamics, MLESO-STSMC comparator, bounded residual mapping, and reward calculation.
- `CITATION.cff` contains citation metadata and the concept DOI.
- `SUBMISSION_METADATA.md` records manuscript and archive details.
- `LICENSES.md` maps licenses to repository paths; `LICENSE-MIT.txt` provides the MIT terms.
- `FILE_MANIFEST.csv` records each file path, byte size, and SHA-256 checksum.

The LaTeX table sources preserve the manuscript notation and formatting. Consult the corresponding source when checking a CSV or workbook transcription.

## Units

Use units in table headings and figure captions. The manuscript reports voltage in V or mV, frequency in Hz or kHz, current in A, time in s or ms, power in W, resistance in Ω, and normalized reward terms as dimensionless quantities. RMS and peak current are distinct measures. Interpret counts and percentages with their denominators and scenario scope.

## Citation

For this archived version, cite: Mansoury, M., & Badamchizadeh, M. A. (2026). *Supporting Research Materials for Switching-Frequency Regulation of an LLC Resonant Converter with a Bounded Model-Based Reinforcement-Learning Residual on an Observer-Based Sliding-Mode Controller* (Version 1.0.0) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24985636

For a citation that follows later releases, use the concept DOI: https://doi.org/10.5281/zenodo.24985635.

## Rights and licensing

The GitHub source files identify CC BY 4.0 terms for figures, tables, numerical data, and documentation, and MIT terms for selected implementation excerpts; see `LICENSES.md` for the path-by-path scope. The existing Zenodo `v1.0.0` record currently displays MIT License as its record-level license. For a subsequent archive, ensure Zenodo metadata represents both file-level licenses and check that the authors hold the relevant rights. Third-party notices, where applicable, take precedence.

## Data availability

The figures, processed manuscript tables, LaTeX table sources, and selected implementation materials associated with this study are available in the Zenodo record at https://doi.org/10.5281/zenodo.24985635.
