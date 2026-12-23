# Electrophysiology and behavior analysis

This research notebook explores how neural spiking relates to behavioral trials. It brings together spike-sorting outputs, behavioral records and recording timing to produce trial-aligned visualizations.

## Workflow

1. Load recording metadata, spike-sorting outputs and behavioral tables.
2. Align the recording and behavioral time axes.
3. Select units and trials using the notebook's stated criteria.
4. Visualize spike timing and compare activity across selected behavioral conditions.

## Files

- [ephys_vs_behavior.ipynb](ephys_vs_behavior.ipynb) contains the loading, alignment and visualization code.

## Reproduction

The original notebook uses Python with NumPy, pandas, Matplotlib and Seaborn. It also expects local electrophysiology and behavioral files at paths configured in the notebook. The original recordings are not included, so the notebook cannot be rerun from this repository alone.

## Scope

The saved example illustrates the analysis workflow. It does not by itself establish a general relationship between running and neural activity. A synthetic timing example and tests for trial alignment would help readers inspect the method without access to the recordings.
