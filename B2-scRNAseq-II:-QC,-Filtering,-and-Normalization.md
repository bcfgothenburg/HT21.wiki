## Course: HT21 Bioinformatics 2 (SC00038)
<hr>

In this section, you will follow the typical steps in the preprocessing of scRNAseq data for downstream analysis and interpreting the quality metrics. There are many single cell RNA data analysis tools available both in and outside of R. Some popular R packages include SingleCellExperiment, Monocle, slingshot, scater and the current standard for single cell analysis which we will use today is [Seurat](https://satijalab.org/seurat/), This practical follows a similar workflow to what is outlined in the Seurat vignettes. 

> Copy/paste the following code but try to understand what each line is doing

First load the following libraries:

```r
#library(dplyr)
library(Seurat)
library(scRNAseq)
library(ensembldb)
library(scater)
```

Now we can download the	mammory	epithelial cell	counts from the	scRNAseq package in R. Take a look at the imported data	and note the different attributes of your dataset

```r
#Obtain scRNAseq data for all samples in Bach et. al 2017
sce <- BachMammaryData(samples= c("NP_1", "NP_2", "G_1", "G_2", "L_1", "L_2", "PI_1", "PI_2"))
sce
```

Seurat has interoperability between different single cell data formats,	in this	case with a SingleCellExperiment object. If we were to try to convert our dataset directly we would see an error since our dataset is raw counts only.
In order to use our SingleCellExperiment data with Seurat, we need to create an	assay for logcounts.

```r
# Perform logNormCounts	on SingleCellExperiment	object
sce <- logNormCounts(sce)

# Replace Ensembl IDs with GeneName and	EnsemblID
rownames(sce) <-paste0(rowData(sce)$Symbol,".", rowData(sce)$Ensembl)

# Convert SingleCellExperiment object to SeuratObject
sce.to.seurat <- as.Seurat(sce, counts="counts", data="logcounts")

# Create the standard RNA assay object from your counts
sceAssay <-  CreateAssayObject(counts= sce.to.seurat@assays$originalexp@counts)
sce.to.seurat[["RNA"]] <- sceAssay
```
Now we can follow the standard pre-processing workflow for scRNA-seq data in Seurat.

## QC and Filtering

First we must select and filter cells from the dataset using some QC Metrics that are commonly used in single cell analysis with Seurat such as the number of unique genes in each, the total number of molecules within each cell, and the percentage of reads that are mitochondrial

```r
# Calculate the percentage of reads that map to the mitochondrial genome.
sce.to.seurat[["percent.mt"]] <- PercentageFeatureSet(sce.to.seurat,pattern="mt^")

# Visualize the qc metrics in order to determine the appropriate threaholds for removing unwanted cells.
VlnPlot(sce.to.seurat, features = c("nCount_RNA","nFeature_RNA", "percent.mt"), ncol=3)
# Optional: If the above seems unclear,	the FeatureScatterPlot is another way to visualize the QC metrics
FeatureScatter(sce.to.seurat, feature1 = "nCount_RNA", feature2 = "percent.mt")
FeatureScatter(sce.to.seurat, feature1 = "nCount_RNA", feature2 = "nFeature_RNA")
```

>Q. Which QC metric measures the number	of unique genes	detected in each cell? Which measures the number of molecules detected in each cell?

The standard by Seurat for filtering cells suggests unique feature counts over 2,500 or less than 200 and cells that have more than 5% mitochondrial counts. Below are the suggested thresholds determined from the plotting the QC metrics aboce

```r
# Use your suggested thresholds	for the	QC metrics to subset the data without the unwanted cells.
sceDataSubset <- subset(sce.to.seurat, subset=nFeature_RNA > 200 & nFeature_RNA < 5500 & nCount_RNA < 30000 & percent.mt < 5)

VlnPlot(sce.to.seurat, features = c("nCount_RNA","nFeature_RNA", "percent.mt"), ncol=3)
```
>Q. Based on the Violin Plots, is there a better threshold for filtering based for nFeature_RNA? What about the other 2 metrics? Why do we want to remove potential outliers?

>Q. How many cells and genes did we start with and ow many were removed after filtering?

## Normalization

Once we have removed unwanted cells we next normalize the data

```r
# The default values are provided here for clarity
sceDataSubset <- NormalizeData(sceDataSubset, normalization.method="LogNormalize", scale.factor=10000)
```

>Q. Why do we Normalize the data?

## Finding Variable Features

In order to shrink the data further for downstream analysis and highlight biological signals, we next need to perform feature selection to identify a subset of our features that have high variation from cell to cell. The *vst* method and 2000 features are used by default,
however, different methods can be useful depending on the research question.

```r
sceDataSubset <- FindVariableFeatures(sceDataSubset, selection.method="vst", nfeatures=2000)
```

>Q. Do you think 2000 variable features	is reasonable for the number of	features we started with? What about after filtering?

## Scaling

The last step before dimensional reduction is scaling the data so that the mean expression across cells is 0, the variance is 1, and so that highly-expressed genes do not overpower the results. There are other options to remove unwanted sources of
variation such as SCTransform but the basic ScaleData function is used for simplicity.

```r
sceDataSub <- ScaleData(sceDataSubset, features=rownames(sceDataSubset))
```

>Q. How do the two scaling methods differ? Does one have an advantage over the other?

***
### Next: [scRNAseq III: Dimensional Reduction and Clustering](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-scRNAseq-III:-Dimensional-Reduction-and-Clustering)
### Previous: [scRNAseq I: Introduction](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-I:-Introduction)
***

_Developed by Alina Orozco, 2021._
_Modified by Alina Orozco, 2021_