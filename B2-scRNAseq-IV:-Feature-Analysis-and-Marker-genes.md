_Course: HT21 Bioinformatics 2 (SC00038)_
<hr>


## Variable Features

In previous sections, we identified highly variable features (or genes) and used those to inform the PCA and later dimensional reduction. Let's take a look at these features and continue the
the transcriptomic profiling of the MEC data.

## Plotting the Features

As a reminder, let's plot the top 10 most variant genes:

```r
LabelPoints(plot = VariableFeaturePlot(sceDataSubset), points = top10, repel = TRUE, xnudge = -2, ynudge = -2)
```

Now, let's visualize where these top features are located within our clusters.

```r
FeaturePlot(sceDataSubset, 
            features = top10, 
            ncol=3) + theme_minimal(base_size = 8)
```
>Q15. How are the genes distributed?

## Finding Marker genes

Now we can identify differentially expressed features that define our clusters. There are two main functions and any number of combinations to identify marker genes in their respective clusters. Due to our time limit we cannot explore all of these but,  if you are
interested you can take a look at the different clusters and parameters.

First we can look at all the features that identify ``cluster 1``,

```r
# Require a feature to be detected at a minimum percent in either group of cells
cluster1.markers <- FindMarkers(sceDataSubset, ident.1 = 1, min.pct = 0.25)
head(cluster1.markers, n = 5)
```


Let's look at all the markers that define every cluster, but only at the positive markers. This can take a while, so have some coffee/lunch in the meantime:

```r
mce.markers <- FindAllMarkers(sceDataSubset, only.pos = TRUE, min.pct = 0.25, logfc.threshold = 0.25)

mce.markers %>%
    group_by(cluster) %>%
    top_n(n = 2, wt = avg_log2FC)
mce.markers
```

>Q16. Do these markers match the top10 features you looked at previously?

## Visualizing Markers

It is important to consider the research question when deciding how to visualize your markers. To explore how a specific marker is expressed in different clusters, the ``ViolinPlot`` can again be useful. Let's try with one of the markers identified in the paper,``Krt18``:

```r
# In our dataset, we pasted together the GeneName and EnsemblID so we will need to search for the name in our original dataset from above
grep("^Krt18.*", rownames(sceDataSubset), value = TRUE, perl = TRUE)

VlnPlot(sceDataSubset, features = "Krt18.ENSMUSG00000023043")

# This same information can be visualized in our cluster map
FeaturePlot(sceDataSubset, features = "Krt18.ENSMUSG00000023043")
```

>Q17. Which cluster(s) appear to show the most expression for this feature? Does that match with the paper?

To get an overview of all the markers we identified in our dataset, we can use a heatmap to visualize the top 5 markers for each cluster.

```r
mce.markers %>%
    group_by(cluster) %>%
    top_n(n = 5, wt = avg_log2FC) -> top5_cluster
head(mce.markers)

DoHeatmap(sceDataSubset, features = top5_cluster$gene) + NoLegend()+
    theme(text = element_text(size = 10))
```

>Q18. Were you able to identify the same markers as they did in the paper? What could have resulted in these differences?




### Great! now you have a better idea on how to analyze single cell data!  

***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-II)
### Previous:[scRNAseq III: Dimensional Reduction and Clustering](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-III:-Dimensional-Reduction-and-Clustering)
***

_Developed by Alina Orozco, 2021._
_Modified by Alina Orozco, 2021_
