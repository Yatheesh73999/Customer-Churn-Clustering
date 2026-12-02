# Customer Churn Clustering

An exploratory comparison of K-Means, DBSCAN, and hierarchical clustering using customer behavior features. The notebook scales numeric features, evaluates candidate cluster counts, visualizes clusters with PCA, and compares cluster profiles.

## Privacy

The source dataset contains real customer-level records and is intentionally excluded from this repository. Notebook outputs have been cleared. The `.gitignore` excludes customer-churn CSV files; do not commit the data or an executed notebook containing customer records.

To run the notebook, place an authorized local copy of `cleaned_customer_churn.csv` beside it.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook customer_churn_clustering.ipynb
```

Run the cells from top to bottom. If the local dataset is missing, the notebook stops with instructions instead of relying on a machine-specific path.

## Methods

- **K-Means:** elbow and silhouette analysis, cluster profiles, and PCA visualization.
- **DBSCAN:** nearest-neighbor distance analysis, noise-point identification, and silhouette evaluation when valid.
- **Hierarchical clustering:** Ward-linkage dendrogram, silhouette-based cluster-count comparison, and cluster profiles.

The dataset is small, so the resulting groups are exploratory and should not be used for customer decisions without appropriate privacy review and validation on representative data.
