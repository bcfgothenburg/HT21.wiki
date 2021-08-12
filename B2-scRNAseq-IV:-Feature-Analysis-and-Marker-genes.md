### Course: HT21 Bioinformatics 2 (SC00038)
<hr>


## Variable Features

In previous sections, we identified highly variable features and used those to inform the PCA and later dimensional reduction. Let's take a look at these features and continue the
the transcriptomic profiling of the MEC data.

```r
# Identify the top10 variable features
top10 <-head(VariableFeatures(sceDataSubset1),10)
top10
```
> Q. If you tried some different parameters in the previous steps (tex. different thresholds for nFeature_RNA, dimensions to use, resolution, etc.) are these features the same?

## Plotting the Features

First we can take a look at the genes selected above

```r
plot1 <- VariableFeaturePlot(sceDataSubset)
plot2 <- LabelPoints(plot = plot1, points = top10, repel = TRUE)
plot1 + plot2
```
We can also visualize where these top features are located within our clusters.

```r
FeaturePlot(sceDataSubset, features = top10)
```

## Finding Marker genes

Now we can identify differentially expressed features that define our clusters. There are two main functions and any number of combinations to identify marker genes in their respective clusters. Due to our time limit we cannot explore all of these but,  if you are
interested you can take a look at the different clusters and parameters.

First we can look at all the features that identify cluster 1,

```r
# Require a feature to be detected at a minimum percent in either group of cells
cluster1.markers <- FindMarkers(sceDataSubset, ident.1=1, min.pct=0.25)
head(cluster1.markers, n=5)
```

Let's look at all the markers that define every cluster, but only at the positive markers.

``r
mce.markers <- FindAllMarkers(sceDataSubset, only.pos = TRUE, min.pct = 0.25, logfc.threshold = 0.25)
mce.markers %>%
    group_by(cluster) %>%
top_n(n=2, wt=avg_log2FC)
```

>Q. Do these markers match the top10 features you looked at previously?

## Visualizing Markers

It is important to consider the research question when deciding how to visualize your markers. To explore how a specific marker is expressed in different clusters, the ViolinPlot can again be useful. Let's try with one of the markers identified in the paper, "Krt18"

```r
# In our dataset, we pasted together the GeneName and EnsemblID so we will need to search for the name in our original dataset from above
grep("^Krt18.*", rownames(sceDataSubset1), value=TRUE,perl=TRUE)

VlnPlot(sceDataSubset, features="Krt18.ENSMUSG00000023043")

# This same information can be visualized in our cluster map
FeaturePlot(sceDataSubset, features="Krt18.ENSMUSG00000023043")
```
>Q. Which cluster(s) appear to show the most expression for this feature? Does that match with the paper?

To get an overview of all the markers we identified in our dataset, we can use a heatmap to visualize the top 20 markers for each cluster.

```r
mce.markers %>%
    group_by(cluster) %>%
    top_n(n = 10, wt = avg_log2FC) -> top10_cluster
DoHeatmap(sceDataSubset, features = top10_cluster$gene) + NoLegend()
```

>Q. Were you able to identify the same markers as they did in the paper? What difference may have resulted in these differences?

***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-II)
### Previous:[scRNAseq III: Dimensional Reduction and Clustering](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-III:-Dimensional-Reduction-and-Clustering)
***

_Developed by Alina Orozco, 2021._
_Modified by Alina Orozco, 2021_
