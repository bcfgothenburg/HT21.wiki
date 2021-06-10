_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

Now let's normalize the data so that we can compare the cells to each other. 

1. Normalize the data using `normalizeData()` function, and use the "Log Normalize" method. 

Next we will find a subset of Genes that exhibit the most cell-to-cell variation in the dataset. Default in Seurat is to find 2000 genes, this can however be changed. This genes will then be used for downstream analysis only. This speeds up the analysis and highlights the most important signals in the dataset and reduces the noise. 

2. Use the function `FindVariableFeatures()` to find these genes. Select `vst` as `selection.method`.   

Save the top 10 genes by running this command `top10 <- head(VariableFeatures(object), 10)`

3. Plot all the features and highlight the variable features in red, this is automatically done using the function `VariableFeaturePlot()`. 

4. Try to add the top10 gene labels to the plot by using `LabelPoints()`. Fill in the code below:

`plot1 <- ...(...)`             
`LabelPoints(plot = plot1, points = ...)`          

Now its time to scale the data as an pre-process step before PCA. 

5. Scale the data using `ScaleData()` . It will by default scale all the most variable genes. Here we would like to scale all genes in our object. Add the argument `features=rownames(Object)`. 

**Q. Why do you scale and normalize your data?**

***
### Next: [Dimensional reduction](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-VI:-Dimensional-Reduction-using-PCA)
### Previous: [Quality control and filtering](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-III:-QC---quality-control-and-filtering)
### Home: [Gene expression analysis using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R)
***
_Developed by Vanja Börjesson, 2019._