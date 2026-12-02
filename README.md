# Customer Churn Clustering

An exploratory comparison of K-Means, DBSCAN, and hierarchical clustering using customer behavior features. The notebook scales numeric features, evaluates candidate cluster counts, visualizes clusters with PCA, and compares cluster profiles.

## Dataset

The repository includes `cleaned_customer_churn.csv`, a synthetic dataset confirmed by the project owner. Notebook outputs have been cleared; clustering results are generated when you run the notebook.

## Run locally

Use Python 3.10 or later. From the project directory:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook customer_churn_clustering.ipynb
```

Run the cells from top to bottom from the repository root. The notebook reads the included CSV using a relative path.

## Methods

- **K-Means:** elbow and silhouette analysis, cluster profiles, and PCA visualization.
- **DBSCAN:** nearest-neighbor distance analysis, noise-point identification, and silhouette evaluation when valid.
- **Hierarchical clustering:** Ward-linkage dendrogram, silhouette-based cluster-count comparison, and cluster profiles.

The synthetic dataset is small, so the resulting groups are exploratory and do not establish real-world performance.
