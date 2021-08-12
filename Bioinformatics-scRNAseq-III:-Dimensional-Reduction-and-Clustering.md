### Course: HT21 Bioinformatics 2 (SC00038)
<hr>

Now that the data has been normalised, scaled and we found variable features, we can perform dimensionality reduction on the data in order to cluster gene expression profiles.

## Dimensionality reduction

The first step in reducing the dimensionality of your data is a PCA using the variable features as input.

```r
sceDataSubset <- RunPCA(sceDataSubset, features=VariableFeatures(sceDataSubset))
```

Since many of the following processes are quite	resource heavy,	it can be useful to save the images of these objects before proceeding so that you only	need to	perform	each step once.	You can	do this at any point in	the analysis but, the most computationally
geavy processes	start after performing PCA.

```r
# Provide any name and if your working directory is different than where you would like	to store this object, you can specify the path as demonstrated below
saveRDS(sceDataSubset, file="/my/desired/path/sceDataSet_TodaysDate.rds")

# To load the dataset into R at	a later	point
NewNameOfObj <- readRDS("/my/desired/path/sceDataSet_TodaysDate.rds")
```

There are a few ways to visualize the cells and features in the PCA such as ´VizDimReduction(), DimPlot(), and DimHeatmap()´ which you can explore if you have time.

## Determing the dimensionality of your data

Next to remove excess noise from too many principal components for later clustering and expression analysis, we can visualize significant PCs
and rank the PCs in order to determine the appropriate number of dimensions for which to use in further processsing.

```r
ElbowPlot(sceDataSubset)

#Optional: Perform a statistical based PC ranking
sceDataSubset <- JackStraw(sceDataSubset, num.replicate=100, dims = 20)
sceDataSubset <- ScoreJackStraw(sceDataSubset, dims = 1:20)
JackStrawPlot(sceDataSubset, dims = 1:15, reduction="pca", xmax=0.5,ymax= 1)
```

>Q. According to the ElbowPlot, around which PCs do we see that the majority of true variance is captured?

For this practical we will use 15 dimensions based on the outcome of the ElbowPlot, however, finding the true dimensionality of a dataset can be challenging.
There are other visualization methods that used more supervised methods for PC selection (`VizDimLoadings()` and others mentioned above)
and a statistical based method (´JackStrawPlot´) which we will not have time to explore here but may be useful for selecting PCs in more complex
data analysis.

## Clustering

Now we will use the PCs selected previously to create a distance matrix to separate cells into groups of similar feature expression patterns.

```r
sceDataSubset <- FindNeighbors(sceDataSubset, dims = 1:15)
sceDataSubset <- FindClusters(sceDataSubset, resolution = 0.5)
```

>Q. Try using different parameters for both dimensions and resolution. Do the results look different?

## Non-linear Dimensional Reduction


tSNE and UMAP are two non-linear dimensionality reduction algorithms that are typically used following PCA to place similar cells together and reduce
in the dimension space based on the PCs identified previously.

```r
# Non-linear reduction
sceDataSubset <- RunUMAP(sceDataSubset, dims=1:15)

# Visualize the seurat clusters
DimPlot(sceDataSubset,reduction="umap")
```

>Q. How many clusters do you get using the parameters outlined above? Going back to the paper, did you identify the same amount of clusters?
> If not, what parameters do you think could result in more similar output?

To visualize the separation of cells by condition, we would need to change the current active identity as shown below.

```r
# Change identity to the conditions
Idents(sceDataSubset) <- "seurat_clusters"

# Visualize the seurat clusters
DimPlot(sceDataSubset)
```

>Q. Given the above plot, do you think the parameters used for variable features, dimensional reduction and clustering accurately represent the
>transcriptomic profile of our MEC data?

***
### Next: [scRNAseq IV: Feature analysis and Marker genes](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-IV:-Feature-Analysis-and-Marker-genes)
### Previous: [scRNAseq II: QC,Filtering, and Normalization](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-II:-QC,-Filtering,-and-Normalization)
***

_Developed by Alina Orozco, 2021._
_Modified by Alina Orozco, 2021_