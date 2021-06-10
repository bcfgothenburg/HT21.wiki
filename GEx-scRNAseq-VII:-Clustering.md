_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

Now it's time to cluster our cells. Seurat uses a graph-based method to cluster the cells based on the PCs you choose to use.

1. Start clustering your cells by creating the graph using the function `FindNeighbors()`, define how many dimensions (in this case PCs) you would like to use. 

2. Cluster your cells using `FindClusters()`. Here you have to decide on what resolution to use. Normally setting the resolution between 0.2-1.2 gives a good result. Lower resolution gives you fewer clusters and a higher resolution give you more clusters. One suggestion is to try with different parameters and look at the UMAP!

Visualize the clusters using non-linear dimensional reduction techniques tSNE and UMAP. 

3. Run `RunUMAP` using the same number of dims as before. 

4. Plot using `DimPlot()`. Don't forget to specify the reduction method.

**Q. What resolution do you think was the best one? And why?**

***
### Next: [Differential Expression](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-VIII:-Differential-Expression)
### Previous: [Dimensional reduction](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-VI:-Dimensional-Reduction-using-PCA)
### Home: [Gene expression analysis using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R)
***
_Developed by Vanja Börjesson, 2019._