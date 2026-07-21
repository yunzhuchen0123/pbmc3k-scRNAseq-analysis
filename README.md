# Single-Cell RNA-seq Analysis of PBMC (10x Genomics 3k)

An end-to-end single-cell transcriptomics pipeline that identifies immune cell types in ~2,700 peripheral blood mononuclear cells (PBMCs) using **Scanpy**, followed by a **machine-learning classifier** that predicts cell type from gene expression.

> **Question:** What immune cell populations are present in a blood sample, what marker genes define each one, and can a model learn to tell them apart?

**Open in Colab:** upload `PBMC3kscRNAseqanalysis.ipynb` to [Google Colab](https://colab.research.google.com/) and run all cells. No local install required.

---

## Highlights
- Full standard scRNA-seq workflow: QC → normalization → HVG selection → PCA → UMAP → Leiden clustering → marker-gene discovery → cell-type annotation.
- Recovers canonical PBMC populations (CD4/CD8 T, B, NK, monocytes, platelets) from marker genes, confirmed against known immunology literature.
- Trains a random-forest classifier to predict cell types from expression, with a confusion matrix and gene-importance analysis linking the model back to biology.
- Reproducible, fully commented notebook.

## Tech stack
`Python` · `Scanpy` · `AnnData` · `scikit-learn` · `UMAP` · `Leiden` · `matplotlib` · `pandas` / `numpy`

## Pipeline
| Step | What it does | Key functions |
|---|---|---|
| 1. Load | Read 10x PBMC 3k into AnnData | `sc.datasets.pbmc3k` |
| 2. QC | Filter low-quality / high-mito cells | `calculate_qc_metrics`, `filter_cells` |
| 3. Normalize | Depth normalization + log1p | `normalize_total`, `log1p` |
| 4. HVG | Keep most variable genes | `highly_variable_genes` |
| 5. Dim. reduction | PCA → neighbor graph → UMAP | `pca`, `neighbors`, `umap` |
| 6. Cluster | Graph-based clustering | `leiden` |
| 7. Markers | Rank differentially expressed genes | `rank_genes_groups` |
| 8. Annotate | Map clusters to cell types | marker cross-reference |
| 9. ML | Predict cell type from expression | `RandomForestClassifier` |

## Results

### Clustering & cell-type annotation
Leiden clustering yields six well-separated immune populations, annotated from canonical marker genes.

![Cell types](figures/umap_celltypes.png)
![Leiden clusters](figures/umap_clusters.png)

### Marker genes per cluster
Each cluster is characterized by its top differentially expressed genes.

![Marker genes](figures/rank_genes_groups_leiden_markers.png)

| Cell type | Marker genes |
|---|---|
| CD4 T | IL7R, CD3D |
| CD8 T | CD8A, CD3D, NKG7 |
| B | MS4A1, CD79A |
| NK | GNLY, NKG7 |
| CD14 Monocytes | LYZ, CD14 |
| Platelet | PPBP |

### Machine-learning classifier
A random-forest model trained on 70% of cells predicts cell type on the held-out 30% with high accuracy. Errors concentrate between CD4 and CD8 T cells — consistent with their transcriptional similarity — and the most predictive genes recover known immune markers (NKG7, CD79A/B, GZMA, HLA-DR, TYROBP).

![Confusion matrix](figures/confusion_matrix.png)
![Top predictive genes](figures/gene_importance.png)

## Repository layout