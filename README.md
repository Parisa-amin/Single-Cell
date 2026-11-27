# Single-cell RNA-seq: clustering and copy-number inference

Single-cell RNA-seq analysis of tumour samples in R.

| Folder | Analysis | Main packages |
|---|---|---|
| `SEURAT Git/` | Quality control, normalisation, PCA, clustering, UMAP and marker genes per cluster (`Code.Rmd`, knitted `Code.pdf`) | Seurat |
| `InferCNV Git/` | Selects epithelial cells and infers copy-number changes, using normal epithelial cells as reference | infercnv |

`seurat_obj.markers.rds` holds the marker genes found for each cluster, and
`infercnv.preliminary.png` shows the inferred copy-number profile.

## Data

The count matrix and cell annotations are not included. Set the paths in the scripts to
your local data.
