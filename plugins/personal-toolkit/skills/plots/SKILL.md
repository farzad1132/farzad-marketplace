---
name: plots
description: Farzad's rules for plotting and visualizing data. Use whenever creating charts, graphs, plots, or any data visualization (matplotlib, plotly, HTML charts, dashboards), especially for latency or benchmark percentiles such as P50, P90, and P99.
---

# Plot rules

These rules apply unless I state otherwise for a specific plot.

## One percentile per plot

- Give each percentile its own plot.
- Example: P50 ITL and P99 ITL go in two separate plots, never as two lines in one plot.

## Side-by-side layout

- Place the plots for different percentiles of the same metric side-by-side, in one row.
- Example: one figure with subplots `[P50 ITL | P90 ITL | P99 ITL]`.
- When too many percentiles fit poorly in one row, wrap them into a grid and keep the percentile order (lowest to highest).

## Y-axis scale

- Use a linear y-axis. Never switch to log scale on your own.
- Share one y-axis range across plots that I am meant to compare.
  - Example: the P50 and P99 ITL plots use the same y-axis limits, so bar heights compare directly.
  - In matplotlib, use `plt.subplots(..., sharey=True)` or set identical `ylim` on each axis.
- Plots in different units (e.g., ms and tokens/s) cannot share a scale; keep their axes separate.
- When a shared scale squashes one plot until it becomes unreadable, tell me instead of silently changing the scale.
