_Course: HT21 Bioinformatics 2 (SC00038)_
<hr>

Now that the data has been normalised, scaled and we found variable features, we can perform dimensionality reduction on the data in order to cluster gene expression profiles.

## Dimensionality reduction

The first step in reducing the dimensionality of your data is a PCA using the variable features as input.

```r
# Current reductions
sceDataSubset@reductions

sceDataSubset <- RunPCA(sceDataSubset, features = VariableFeatures(sceDataSubset))

# Current reductions
sceDataSubset@reductions
```

There are a few ways to visualize the cells and features in the PCA such as ``VizDimReduction()``, ``DimPlot()``, and ``DimHeatmap()`` which you can explore if you have time.

```r
# Visualize top genes associated with reduction components
VizDimLoadings(sceDataSubset, dims = 1:4, reduction = "pca", nfeatures = 20)

# 2D scatter plot of the dimensional reduction
DimPlot(sceDataSubset, 
        reduction = "pca", 
        split.by = "Condition")

# OPTIONAL
# you can use "Sample" instead of "Condition"
# and group.by instead of split.by

# Heatmap featuring cells and genes sorted by their principal component scores
DimHeatmap(sceDataSubset, dims = 6, cells = 100, balanced = TRUE, ncol = 3)
```

These visualizations are useful to explore our data and have an idea of how many PCs we need to include for downstream analyses.

>Q11. Select one visualization and describe it.


## Determing the dimensionality of your data

Next we need to remove excess noise from too many principal components for later clustering and expression analysis. Besides the methods above, we can visualize significant PCs and rank the PCs in order to determine the appropriate number of dimensions for which to use in further processing. One of the methods to accomplish this is ``ElbowPlot()``:

```r
ElbowPlot(sceDataSubset, reduction = "pca")
```
>Q12. According to the ``ElbowPlot``, around which PCs do we see that the majority of true variance is captured?

<!--15 maybe-->

Finding the true dimensionality of a dataset can be challenging, it is an error and trial task. There is a statistical based method (``JackStrawPlot()``) that can give you a better idea of which PCs to select in more complex data analysis. It is a slow method so you can come back to it later on:

```r
# OPTIONAL
# Perform a statistical based PC ranking

#sceDataSubset <- JackStraw(sceDataSubset, num.replicate = 100, dims = 20)
#sceDataSubset <- ScoreJackStraw(sceDataSubset, dims = 1:20)
#JackStrawPlot(sceDataSubset, dims = 1:15, reduction = "pca", xmax = 0.5, ymax = 1)
```

## Clustering

Now we will use the PCs you selected previously to create a distance matrix to separate cells into groups of similar feature expression patterns.

<!--
PC=15
-->

```r
PC = <add_your_selected_PC_here>

sceDataSubset <- FindNeighbors(sceDataSubset, dims = 1:PC)
sceDataSubset <- FindClusters(sceDataSubset, resolution = 0.5)
```
The ``resolution`` dictates the amount of clusters you want to obtain, values ``above 1.0`` gives you ``more clusters``, while values ``below 1.0`` generates ``less clusters``.

>Q13. How many clusters did you generate with ``resolution = 0.5``?

## Non-linear Dimensional Reduction

``tSNE`` and ``UMAP`` are two non-linear dimensionality reduction algorithms that are typically used following ``PCA`` to place similar cells together and reduce
in the dimension space based on the PCs identified previously.

```r
# Non-linear reduction
sceDataSubset <- RunUMAP(sceDataSubset, dims = 1:PC)
sceDataSubset <- RunTSNE(sceDataSubset, dims = 1:PC)

# Current reductions
sceDataSubset@reductions

# Visualize the seurat clusters
DimPlot(sceDataSubset, reduction = "umap")
DimPlot(sceDataSubset, reduction = "tsne")
```

Going back to the [paper](https://www.nature.com/articles/s41467-017-02001-5)

>Q14. Did you identify the same amount of clusters? If not, try using different parameters for both dimensions and resolution. Comment on how the results differ


To visualize the separation of cells ``by condition``, we would need to change the current active identity as shown below:

```r
# Current identity
unique(Idents(sceDataSubset))

# Change identity to the conditions
Idents(sceDataSubset) <- "Condition"

# Current identity
unique(Idents(sceDataSubset))

# Visualize the seurat clusters
DimPlot(sceDataSubset)

# Return Idents to seurat_clusters for rest of analysis
Idents(sceDataSubset) <- "seurat_clusters"
```

>Q15. Given the above plot, do you think the parameters used for variable features, dimensional reduction and clustering accurately represent the
transcriptomic profile of our MEC data?
<!---->

***
### Next: [scRNAseq IV: Feature analysis and Marker genes](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-IV:-Feature-Analysis-and-Marker-genes)
### Previous: [scRNAseq II: QC,Filtering, and Normalization](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-II:-QC,-Filtering,-and-Normalization)
***

_Developed by Alina Orozco, 2021._
_Modified by Alina Orozco, 2021_