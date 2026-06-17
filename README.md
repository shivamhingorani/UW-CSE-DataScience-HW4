# Project 4 — Data Charts and Graphs

## Overview

A multi-chart analysis of breakfast cereal nutritional data. The project joins a cereal dataset to a company lookup table and produces several visualizations to explore how manufacturers differ in sugar content and overall nutritional profile, and how macronutrients relate to calories.

## What Was Built

Two notebooks:

- **`cerealAnalysisDataPrep.ipynb`** — cleans and reshapes the raw cereal data, outputs `cereals2_prepped.csv`
- **`cerealAnalysis.ipynb`** — performs the full analysis and produces five charts:
  1. Horizontal bar chart: number of cereals per company
  2. Horizontal bar chart: average sugar content by company
  3. Grouped bar chart: average sugar, carbs, and protein by company
  4. Scatter plot: calories vs. sugar content
  5. Scatter plot: calories vs. carbohydrate content, and calories vs. sugar + carbs combined

## Concepts

- Merging DataFrames on a key column (cereal → company name)
- `groupby` with `.count()`, `.mean()`, and multi-column aggregation
- Bar charts and scatter plots with matplotlib
- Derived columns (sugar + carbs as a combined metric)

## Repository Structure

```
(4) Data Charts and Graphs/
├── README.md
└── src/                                ← Private submodule (code and data)
    ├── cerealAnalysisDataPrep.ipynb    ← Data preparation notebook
    ├── cerealAnalysis.ipynb            ← Analysis and visualization notebook
    ├── cereals2.csv                    ← Raw cereal nutritional data
    ├── cereals2_companies.csv          ← Company ID lookup table
    └── cereals2_prepped.csv            ← Cleaned output from data prep
```
