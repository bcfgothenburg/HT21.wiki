_Course: HT21 Bioinformatics 2 (SC00038)_
<hr>

In this section, you will follow the typical steps in the preprocessing of scRNAseq data for downstream analysis and interpreting the quality metrics. There are many single cell RNA data analysis tools available both in and outside of R. Some popular R packages include ``SingleCellExperiment``, ``Monocle``, ``slingshot``, ``scater`` and the current standard for single cell analysis which we will use today is
[Seurat](https://satijalab.org/seurat/), This practical follows a similar workflow to what is outlined in the [Seurat vignettes](https://satijalab.org/seurat/articles/get_started.html).

> Copy/paste the following code but try to understand what each line is doing

## Read data

First load the following libraries:

```r
library(dplyr)
library(Seurat)
library(scRNAseq)
library(ensembldb)
library(scater)
```

Now we can load the mammary epithelial cell counts from the ``scRNAseq package`` in R:

```r
#Obtain scRNAseq data for all samples in Bach et. al 2017
sce <- BachMammaryData(samples= c("NP_1", "NP_2", "G_1", "G_2", "L_1", "L_2", "PI_1", "PI_2"))
sce
```

Take a look at the imported data, let's look a some attributes of the dataset:

* ``dim`` tells you the rows and columns of the dataset
* ``rownames`` shows the name of the gene that is being quantified
* ``colnames`` gives the different meta-data (or annotation) we have for each value, in this case we know the **cell**, the **sample** and the **condition**. 

>Q. How many cells are there in the dataset?
<!--25806 -->

>Q. What are the different conditions we are testing? Hint: use ``unique(sce$Condition)``
<!--[1] "Nulliparous"     "Gestation"       "Lactation"       "Post-involution"-->

As you have noted, we have 2 samples per condition.
>Q. Are these samples ``technical`` or ``biological`` replicates?
<!--biological-->

Seurat has interoperability between different single cell data formats, in this case with a ``SingleCellExperiment object``. If we were to try to convert our dataset directly we would see an error since our dataset is raw counts only.
In order to use our ``SingleCellExperiment`` data with ``Seurat``, we need to create an assay for ``logcounts``. 
This is a typical example of data wrangling!

```r
# Perform logNormCounts on SingleCellExperiment object
sce <- logNormCounts(sce)

# Original counts
sce@assays@data@listData[["counts"]][8:18,1:5]

# Log counts
sce@assays@data@listData[["logcounts"]][8:18,1:5]

# Original gene annotation
head(rownames(sce))

# Replace Ensembl IDs with GeneName and EnsemblID
rownames(sce) <- paste0(rowData(sce)$Symbol,".", rowData(sce)$Ensembl)

# Modified gene annotation
head(rownames(sce))

# Convert SingleCellExperiment object to SeuratObject
sce.to.seurat <- as.Seurat(sce, counts="counts", data="logcounts")
sce.to.seurat

# Create the standard RNA assay object from your counts
sceAssay <- CreateAssayObject(counts = sce.to.seurat@assays$originalexp@counts)
sce.to.seurat[["RNA"]] <- sceAssay
```
Now we can follow the standard pre-processing workflow for scRNA-seq data in ``Seurat``.

## QC and Filtering

First we must select and filter cells from the dataset using some QC Metrics that are commonly used in single cell analysis:

* Number of genes in each cell (``nFeature_RNA``), molecules that have at least one UMI count
* Total number of molecules within each cell (``nCount_RNA``), the total counts per cell
* Percentage of reads that are mitochondrial (``percent.mt``)

<!--nFeature_RNA is the number of genes detected in each cell (that have at least one UMI count). nCount_RNA is the total number of molecules detected within a cell. 
-->


```r
# Calculate the percentage of reads that map to the mitochondrial genome.
sce.to.seurat[["percent.mt"]] <- PercentageFeatureSet(sce.to.seurat,pattern="^mt.")
head(sce.to.seurat[["percent.mt"]])
 
# Visualize the QC metrics in order to determine the appropriate thresholds for removing unwanted cells.
VlnPlot(sce.to.seurat, features = c("nCount_RNA","nFeature_RNA", "percent.mt"), ncol=3)

# OPTIONAL: If the above seems unclear, the FeatureScatterPlot is another way to visualize the QC metrics
FeatureScatter(sce.to.seurat, feature1 = "nCount_RNA", feature2 = "percent.mt")
FeatureScatter(sce.to.seurat, feature1 = "nCount_RNA", feature2 = "nFeature_RNA")
```

>Q. What does the percentage of mitochondrial reads tell you about the cell?
<!--high % = dead cell-->

>Q. What does a low ``nFeature_RNA`` indicate?
<!--the may be dead/dying or an empty droplet-->

>Q. What does a high ``nCount_RNA`` indicate?
<!--the "cell" may in fact be a doublet (or multiplet)-->


Based on these plots, we need to decide on suitable thresholds to filter our data. Each dataset is generated under different conditions and the same assumptions may not apply to all experiments, so take a little time to understand if what you see makes sense.

Think about the thresholds you would choose. Set up at least one threshold more besides the ``MAX_percent.mt``:

* MAX_nFeatures:  ____
* MIN_nFeatures:  ____
* MAX_nCount:     ____
* MIN_nCount:     ____
* MAX_percent.mt: ____

<!---
MAX_nFeature = 5500
MIN_nFeature = 200
MAX_nCount = 30000
MAX_percent.mt = 5
--->

Run the following code replacing the values you chose under ``# Thresholds``. Remember to remove the ``#`` of the values you will be using in both under ``# Thresholds`` and the ``subset`` function:

```r
# Thresholds
# MAX_nFeature = <add_your_threshold_here>
# MIN_nFeature = <add_your_threshold_here>
# MAX_nCount = <add_your_threshold_here>
# MIN_nCount = <add_your_threshold_here>
MAX_percent.mt = <add_your_threshold_here>

# Use your suggested thresholds for the QC metrics to subset the data without the unwanted cells.
sceDataSubset <- subset(sce.to.seurat, 
                        subset = percent.mt < MAX_percent 
                        #  & nFeature_RNA > MIN_nFeature  
                        #  & nFeature_RNA < MAX_nFeature
                        #  & nCount_RNA > MIN_nCount
                        #  & nCount_RNA < MAX_nCount 
                        )
sceDataSubset

VlnPlot(sceDataSubset, features = c("nCount_RNA","nFeature_RNA", "percent.mt"), ncol=3)
```
Once you are satisfied with your thresholds you should know that the standard by ``Seurat`` for filtering cells suggests: **feature counts over 2,500 or less than 200 and cells that have more than 5% mitochondrial counts**. 

>Q. Are these standard thresholds similar to what you chose?

>Q. Why do we want to remove potential outliers?

>Q. How many cells and genes did we start with and how many were removed after filtering?

<!--

sce.to.seurat
An object of class Seurat 
55996 features across 25806 samples within 2 assays 
Active assay: originalexp (27998 features, 0 variable features)

sceDataSubset
An object of class Seurat 
55996 features across 25285 samples within 2 assays 
Active assay: originalexp (27998 features, 0 variable features)
 1 other assay present: RNA


-->

## Normalization

Once we have removed unwanted cells we next normalize the data:

```r
# Original values 
sceDataSubset[["originalexp"]]@data[8:18,1:5]

# The default values are provided here for clarity
sceDataSubset <- NormalizeData(sceDataSubset, normalization.method="LogNormalize", scale.factor=10000)

# Normalized values 
sceDataSubset[["originalexp"]]@data[8:18,1:5]
```

>Q. Why do we Normalize the data?

## Finding Variable Features

In order to shrink the data further for downstream analysis and highlight biological signals, we next need to perform feature selection to identify a subset of our genes that have high variation from cell to cell. The *vst* method and 2000 top genes are used by default,
however, different methods can be useful depending on the research question:

```r
sceDataSubset <- FindVariableFeatures(sceDataSubset, selection.method="vst", nfeatures=2000)

# Identify the 10 most highly variable genes
top10 <- head(VariableFeatures(sceDataSubset), 10)
top10

# plot variable features with labels
LabelPoints(plot = VariableFeaturePlot(sceDataSubset), points = top10, repel = TRUE, xnudge = -2, ynudge = -2)
```

Make a note of the top10 genes.
<!--[1] "Wfdc12.ENSMUSG00000042845" "Lyz2.ENSMUSG00000069516"  
 [3] "Apod.ENSMUSG00000022548"   "Wap.ENSMUSG00000000381"   
 [5] "Spp1.ENSMUSG00000029304"   "Ccl4.ENSMUSG00000018930"  
 [7] "Fabp4.ENSMUSG00000062515"  "Cd74.ENSMUSG00000024610"  
 [9] "Col3a1.ENSMUSG00000026043" "Col1a2.ENSMUSG00000029661"-->

>Q. Do you think 2000 variable features is reasonable for the number of features we started with? What about after filtering?
<!---->

## Scaling

The last step before dimensional reduction is scaling the data so that the mean expression across cells is 0, the variance is 1, and so that highly-expressed genes do not overpower the results. There are other options to remove unwanted sources of
variation such as ``SCTransform`` but the basic ``ScaleData`` function is used for simplicity.

```r
sceDataSubset <- ScaleData(sceDataSubset, features=rownames(sceDataSubset))
GetAssayData(sceDataSubset, slot = "scale.data")[8:18,1:5]
```

***
### Next: [scRNAseq III:Dimensional Reduction and Clustering](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-III:-Dimensional-Reduction-and-Clustering)
### Previous: [scRNAseq I: Introduction](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-I:-Introduction)
***

_Developed by Alina Orozco, 2021._
_Modified by Alina Orozco, 2021_