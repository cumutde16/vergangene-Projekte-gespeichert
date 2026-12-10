# Applied Data Analysis & Visualization

A collection of Python data analysis exercises covering exploratory analysis, data preprocessing, statistical visualization and time-series exploration.

## Project highlights

| Analysis | Implementation |
| --- | --- |
| Medical examination data | BMI-derived feature, binary normalization, percentile filtering and correlation heatmap |
| Forum traffic | Date-indexed time series, percentile-based outlier filtering and daily traffic visualization |
| Sea-level data | Historical dataset and saved scatter plots and trend projections |

## Technology

Python · Pandas · NumPy · Matplotlib · Seaborn

## Run locally

From the repository root, install the dependencies and generate the medical visualizations:

```bash
python -m pip install pandas numpy matplotlib seaborn
python main.py
```

To generate the forum traffic plot:

```bash
python -c "from time_series_visualizer import draw_line_plot; draw_line_plot()"
```

## Example outputs

### Medical data correlation heatmap
![Correlation heatmap](heatmap.png)

### Forum traffic time series
![Daily page views](line_plot.png)

### Historical sea-level visualization
![Sea-level scatter plot](scatter_plot.png)

## Scope and limitations

These are exploratory portfolio exercises, not validated clinical or forecasting systems. Percentile filtering can remove meaningful extreme observations; correlation does not establish causation. The saved sea-level projections are included as existing artifacts, rather than a verified reproducible forecasting pipeline.
