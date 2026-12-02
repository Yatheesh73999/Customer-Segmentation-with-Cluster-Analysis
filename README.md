# Customer Segmentation with Cluster Analysis

An exploratory clustering workflow that compares K-Means, hierarchical clustering, and DBSCAN using both MinMaxScaler and StandardScaler. It includes data preparation, cluster-count analysis, PCA visualizations, and DBSCAN parameter tuning.

## Dataset

The repository includes `customer_data.csv`, a synthetic dataset confirmed by the project owner. Notebook outputs are cleared, and generated customer-level cluster exports remain ignored by Git.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```

Run the cells from top to bottom from the repository root. The notebook reads the included CSV using a relative path.

## Methods

- Prepare customer features, impute invalid/missing values, and encode categorical variables.
- Compare K-Means cluster counts using inertia and silhouette scores.
- Evaluate hierarchical clustering and visualize its structure.
- Tune DBSCAN using a nearest-neighbor distance reference and compare non-noise silhouette scores.
- Compare the algorithms under both scaling strategies.

Cluster assignments are exploratory, not ground-truth customer labels. Validate any interpretation with domain expertise before using it for decisions.
