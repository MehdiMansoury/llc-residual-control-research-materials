# Numerical Table Files

The LaTeX table sources in `manuscript_latex/` are copied from the current manuscript. For each source table, this directory contains a CSV transcription and a sheet in `manuscript_tables.xlsx`. `table_index.csv` records each table's subject and principal units.

The workbook and CSV files retain the table entries in a filterable format. They are transcriptions of manuscript tables, not raw simulation traces. For exact formatting, symbols, and footnotes, consult the matching `.tex` source. Check the transcribed cells against that source and the final manuscript PDF before release.

## Unit conventions

Use the units in each table heading. Voltage values are reported in V or mV; frequency values in Hz or kHz; currents in A; time in s or ms; power in W; resistance in ohms; IAE in the unit shown by its table; counts as integer episodes, pairs, or cells. Uncertainty intervals use the unit of the associated metric. Preserve denominators for all reported fractions.

The LaTeX table source is authoritative if a CSV or workbook entry appears inconsistent. Corrections to a transcription should be made in the CSV and workbook, then checked against the source before a repository release.
