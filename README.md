# MSCS_634_Lab_5 – Clustering Techniques Using DBSCAN and Hierarchical Clustering

## Purpose
The goal of this lab was to apply Hierarchical and DBSCAN clustering algorithms on the Wine dataset to understand unsupervised learning and explore how clustering parameters affect results and interpretation.

## Key Insights
- Hierarchical clustering produced well-defined clusters, especially when `n_clusters=3`, which aligned closely with known wine classes.
- DBSCAN detected 5 clusters but had a low Silhouette Score (0.03), indicating weak separation between clusters.
- Visualizations revealed that DBSCAN identified some noise points and clusters of arbitrary shape, but performance was sensitive to `eps` and `min_samples`.

## Challenges
- Tuning DBSCAN parameters was difficult: small changes led to drastically different clustering results.
- Ensuring at least 2 clusters were formed was necessary to avoid errors with evaluation metrics like Silhouette Score.
- Choosing the right visualization axes to show cluster separation meaningfully also required trial and error.