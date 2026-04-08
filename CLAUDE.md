# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Cathode temperature simulation data analysis project. Processes CFD/simulation output files (`.ip` format) to extract, transform, and visualize temperature distributions across a structured grid of measurement points in a furnace-like system.

## Domain Model

- **단 (column)**: 7 vertical levels (z-axis, from 0.57m to 1.29m at 0.12m intervals)
- **열 (row)**: 2 depth positions (y-axis, at 0.59m and 0.26m)
- **행 (line)**: 15 horizontal positions (x-axis, 3 lines × 5 zones)
- **Data files**: 60 time-step snapshots (`data-cathode_0000.ip` to `data-cathode_0059.ip`), each containing ~483,840 mesh points with (x, y, z, temperature) in Kelvin

## Data Pipeline

1. **Parse `.ip` files**: Custom CSV-like format with metadata header (point count, variable count), parenthesis-delimited blocks. Coordinates (x, y, z) followed by variable columns.
2. **Spatial binning**: Assign each mesh point to (단, 열, 행) based on coordinate proximity (±0.0415m for z, ±0.165m for y and x).
3. **Temperature extraction**: Two methods per group — zone-average (`groupby.mean/min`) and nearest-point via `scipy.spatial.cKDTree`.
4. **Output**: Time-series temperature plots per 행 (`avg_temp_{n}행.jpg`) and Excel workbook (`temperature_results.xlsx`) with sheets per 행.

## Notebook Versions

- `data_trans_PTK_v01.ipynb`: Uses `groupby.mean()` for zone averages, outputs `temperature_results.xlsx`
- `data_trans_PTK_v02.ipynb`: Uses `groupby.min()` for zone averages, outputs `temperature_results_min.xlsx`

## Dependencies

- pandas, numpy, matplotlib, seaborn, scipy (cKDTree), xlsxwriter
- Font: Malgun Gothic (한글 표시용)

## Running

Notebooks expect `.ip` data files in the working directory. Run cells sequentially — later cells depend on variables computed earlier.
