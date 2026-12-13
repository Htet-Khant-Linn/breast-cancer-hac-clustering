# Breast Cancer Clustering with HAC

**CS 300 · Introduction to Machine Learning · Group 1**

This project explores whether Hierarchical Agglomerative Clustering (HAC) can group breast tissue samples by similarities in cell nucleus measurements. We used the [Wisconsin Diagnostic Breast Cancer dataset](https://doi.org/10.24432/C5DW2B) included in scikit-learn. Diagnosis labels were used only to interpret the clusters.

## Method and results

We standardized 30 features from **569** samples and used PCA to reduce them to two components, retaining **63.24%** of the variance. We then applied **Ward linkage** and visualized the results with a dendrogram and scatter plots.

Two clusters had the highest silhouette score (**0.5046**) among the PCA-based models tested with 2–9 clusters.

| Cluster | Malignant | Benign | Total |
| --- | ---: | ---: | ---: |
| 0 | 177 | 18 | 195 |
| 1 | 35 | 339 | 374 |

Both clusters contained a mix of diagnoses. The results illustrate how unsupervised learning can reveal patterns in the measurements.

## Run the notebook

From the repository folder, install the dependencies and start Jupyter.

```bash
python -m pip install notebook numpy pandas scikit-learn scipy matplotlib seaborn
jupyter notebook
```

Open the HAC notebook and select **Run All Cells**. The dataset loads directly from scikit-learn.
