# Seagate HDDs — LCA Data Analysis & Visualization

Visualization and statistical analysis of Life Cycle Assessment (LCA) data from Seagate hard disk drives (HDDs), covering environmental impacts across conventional and renewable energy scenarios.

## Repository contents

| File | Description |
|------|-------------|
| `seagate_lca_data.csv` | Dataset of LCA metrics for 28 Seagate HDD models |
| `seagate_lca_visualization.ipynb` | Analysis and visualization notebook |
| `environment.yml` | Conda environment to reproduce the analysis |

## Dataset and source

The `seagate_lca_data.csv` file aggregates LCA metrics for 28 Seagate HDD models spanning 7 product families (Exos, BarraCuda, IronWolf, SkyHawk, FireCuda, Video, Enterprise), released between 2015 and 2024. The datasets were sourced from the [official Seagate sustainability reports](https://www.seagate.com/esg/planet/product-sustainability/). The Life Cycle Inventory behind these LCA results is not published by Seagate. 

Each row covers:
- **Physical properties**: capacity (TB), lifetime (years), idle/operating power (W), weight (g)
- **Absolute environmental impacts** per year and over total lifetime: GHG emissions (kg CO₂e), human toxicity (DALY), mineral resource scarcity (kg Cu eq.), water consumption (m³)
- **Normalized impacts** per TB·year (functional unit)
- **Phase breakdowns** (% contribution): Bill of Materials (BOM), Manufacturing (MFG), Packaging (PKG), Distribution (DIST), Use (USE), End of Life (EOL)
- Both **conventional grid** and **renewable energy** scenarios for all impact categories
- Materials Circularity Indicator and release date

## Notebook structure

### 1–2. Setup
Import libraries and load the dataset.

### 3. Interactive Model Selection
Widget-based interface to select one or more HDD models and display their full LCA metrics side by side.

### 4. Interactive Family Selection
Widget-based interface to select a product family and view descriptive statistics across all models in that family.

### 5. Comparative Visualizations

| Section | Content |
|---------|---------|
| **5.1** GHG Emissions by Capacity | Bar plots of GHG emissions grouped by family, conventional vs. renewable |
| **5.2** Energy Efficiency | Annual energy consumption (kWh/TB) across models |
| **5.3** Weight & Circularity | Weight per TB vs. Materials Circularity Indicator |
| **5.4** GHG: Conventional vs. Renewable | Direct comparison of both scenarios per model |
| **5.5** Water Consumption: Conventional vs. Renewable | Direct comparison of both scenarios per model |
| **5.6** Human Toxicity: Conventional vs. Renewable | Direct comparison of both scenarios per model |
| **5.7** Mineral Resource Scarcity: Conventional vs. Renewable | Direct comparison of both scenarios per model |
| **5.8** Temporal Analysis | Evolution of key environmental and physical metrics by release year |
| **5.9** Statistical Analysis | Correlation structure, multicollinearity (VIF), OLS regression models, model validation, and cross-impact correlation analysis |

## Environment

Tested with the following package versions (see `environment.yml`):

| Package | Version |
|---------|---------|
| Python | 3.11.10 |
| pandas | 2.2.3 |
| numpy | 2.2.2 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |
| scikit-learn | 1.7.1 |
| statsmodels | 0.14.4 |
| ipywidgets | 8.1.5 |
| ipykernel | 6.29.5 |
| jupyterlab | 4.3.4 |

### Reproduce the environment from the yml file

```bash
conda env create -f environment.yml
conda activate seagate-lca
jupyter lab seagate_lca_visualization.ipynb
```

### Beginner: If you need to setup from scratch

I suggest you to use `Miniconda`:

> Miniconda is a free, miniature installation of Anaconda Distribution that includes only conda, Python, the packages they both depend on, and a small number of other useful packages.

[Miniconda Installation Guide](https://www.anaconda.com/docs/getting-started/miniconda/main)

Then from your Python environment manager console (like miniconda console, or anything else that suits you), apply the "Reproduce the environment from the yml file" section, or create your conda environment manually using:

```
conda create -n myenv_name python=3.11 pandas numpy matplotlib seaborn scikit-learn statsmodels ipywidgets ipykernel jupyterlab
```

You can then activate the environment:

```
conda activate myenv_name
```

And launch Jupyter Lab:

```
jupyter-lab
```
