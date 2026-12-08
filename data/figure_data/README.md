# Numerical Figure Data

Store the numerical values represented in each manuscript figure in this directory. Name files with the manuscript figure identifier and record the exact file-to-figure mapping in a data index.

For each data file, document the columns, variable definitions, units, operating condition, controller, model seed, episode or trace identifier, and any aggregation or uncertainty calculation. A suitable long-form table uses fields such as `figure_id`, `series_id`, `x_value`, `x_unit`, `y_value`, `y_unit`, `condition`, `controller`, `seed`, `episode`, `aggregation`, `lower_bound`, and `upper_bound`. Include only fields that apply to the figure.

Use CSV with UTF-8 encoding and a header row when the plotted series are tabular. Preserve full numerical precision in the data files; rounding belongs in axis labels and manuscript captions. Confirm that the selected values reproduce the plotted series before release.
