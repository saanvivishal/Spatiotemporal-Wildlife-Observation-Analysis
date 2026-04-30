
Each assignment folder contains the Jupyter notebook, the report (PDF or LaTeX source), and the output artefacts (CSVs and figures).

---

## Dataset

All three assignments use the **iNaturalist Spatiotemporal Wildlife Dataset**, restricted to two animal families:

- **Felidae** (cats: lions, tigers, leopards, cheetahs, lynx, etc.)
- **Elephantidae** (African and Asian elephants)

The dataset spans **January 2018 to August 2022**, has roughly 1,032,896 merged observation rows, and includes environmental covariates (temperature, humidity, precipitation, cloud cover, shortwave radiation, wind speed, soil moisture).

**Source:** [iNaturalist on Kaggle](https://www.kaggle.com/) (search "iNaturalist Spatiotemporal Wildlife")
**Original API:** https://www.inaturalist.org

> The raw CSVs (~3 GB) are not committed to this repo. Download them from the link above and place them at `archive/obs_and_meta/` before running any notebook.

---

## Assignment 1 — Spatial Analysis

**Notebook:** `Assignment1/Spatiotemporal_Wildlife.ipynb`
**Report:** `Assignment1/wildlife_report.pdf`

Methods: Moran's I, LISA, Getis-Ord G\*, GWR, Spatial Lag and Spatial Error regression.

Key result: global Moran's I = 0.3334; four hotspot regions in East Africa, southern Africa, India, and Indonesia.

---

## Assignment 2 — Temporal Analysis

**Notebook:** `Assignment2/Spatiotemporal_Wildlife_A2.ipynb`
**Report:** `Assignment2/wildlife_A2_report-2.pdf`

Methods: STL decomposition, ACF/PACF, ADF/KPSS stationarity tests, ARIMA, SARIMA.

Key result: SARIMA(1,1,1)(1,1,1)\_12 with in-sample R² = 0.89; clear COVID dip in March–June 2020.

---

## Assignment 3 — ML, Data Mining, and Joint Inference

**Notebook:** `Assignment3/Spatiotemporal_Wildlife_A3.ipynb`
**Report:** `Assignment3/report/main.tex`

Six tasks:

1. **Spatial ML** — Ridge, Random Forest, Gradient Boosting, XGBoost on hex-cell hotspot intensity. Best: XGBoost, R² = 0.813.
2. **Temporal ML** — Linear, Ridge, RF, GB, XGBoost on monthly counts with lag and seasonal features. Best: Linear Regression, MAPE = 14.76%.
3. **Spatial data mining** — Co-location Participation Index, DBSCAN with haversine, Ripley's cross-K. Africa PI = 0.886.
4. **Temporal data mining** — PrefixSpan, matrix profile motifs/discords, PELT change-points (2019-11, 2021-12).
5. **Joint inference** — ST-DBSCAN (107 clusters in Africa) and a spatiotemporal Random Forest on a (cell, month) panel (R² = 0.641).
6. **Visualisations** — Folium HeatMapWithTime, PCA / UMAP / t-SNE embeddings, joint headline figure.

Per-task outputs are in `Assignment3/outputs_task1/` through `outputs_task6/`.

---

## How to run the A3 notebook (Google Colab)

1. Open `Assignment3/Spatiotemporal_Wildlife_A3.ipynb` in Colab.
2. Run the install cell at the top.
3. When prompted, upload the four CSV files: `felidae.csv`, `elephantidae.csv`, `felids_meta.csv`, `proboscidia_meta.csv`.
4. **Runtime → Run all.** Total runtime is ~15–25 minutes on a free CPU.
5. Output artefacts are written to `/content/outputs_task1/` through `/content/outputs_task6/`.

---

## License

Submitted as coursework for AID843 at IIIT Bangalore. For academic evaluation only.
