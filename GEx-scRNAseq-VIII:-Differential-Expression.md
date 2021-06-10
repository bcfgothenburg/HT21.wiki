### Course: HT21 Gene expression analysis using R (F19H0049)
<hr>

When you are satisfied with the clusters you have, then it's time to do cluster classification and differential expression (DE) analysis. You can get DE genes for one cluster compared to another, one clusters compared to all the other clusters or one condition compared to another. Here we will try to get the DE genes for the different conditions APP/PS1 and WT in one specific cell type.

Try and see if you can classify any of your clusters as a specific cell type based on marker genes. One cell type is fine, but if you want to, go ahead and classify more. A hint is to use this Van Hove et al [article](https://www.nature.com/articles/s41593-019-0393-4) to find marker genes. 

1. Use the plot function `FeaturePlot()`to visualize where this markers are expressed.   

2. When you think you have the correct cluster classified as your cell type, then add this info as new meta data 

`brain_object_14_03$orig_clusters <- Idents(brain_object_14_03) # Save the original clusters as meta first`    

This is an example on how you can add the new annotations as meta: 
 
`clusters <- c('0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12') # Create a vector with the original clusters.`      
`new_class <- c('0', '1', '2', '3', '4', '5', 'T-cells', '7', '8', '9', '10', '11', '12') # Create vector with the new annotations`     
`brain_object_14_03$new_annotation <- plyr::mapvalues(x = brain_object_14_03$orig_clusters, from = clusters, to = new_class) # And add as meta data`

3. Use `DimPlot()` to plot the new annotations. Add `group.by=` to specify the new annotations.

In the following step you will subset the cell type you are interested in and then perform DE analysis. 

4. Use the `subset()` function with the argument `idents=` to create a new object with only this cell type. (If R gives you an option about which subset to use; choose Seurat). 

5. Before running the DE analysis we need to change the Idents of this object (that means the main meta data that seurat uses for analysis). We are going to use the conditions (APP/PS1 and WT) in the comparison and need to add this as the object Ident. 
`Idents(Object) <- '...' # add the condition meta name instead of ... `

6. Perform differential expression analysis using the function `FindAllMarkers()`. To speed ap the analysis also add `only.pos = TRUE, min.pct = 0.25, logfc.threshold = 0.001`. Assign the markers to `markers`.

Remember that 
* ID 1 = WT         
* ID 2 = APP/PS1       

7. Take a look at the top 10 positive markers for APP/PS1 and WT `top10 <- markers %>% group_by(cluster) %>% top_n(n = 10, wt = avg_logFC)`

8. Visualize the expression of one/some of these genes using `VlnPlot()`, `FeaturePlot()` or `DotPlot()`.

9. Do a heat map using `DoHeatmap()` showing the expression for the top10 genes of each condition by adding `features=top10$gene` as argument.

**Q. In this cell type, do APP/PS1 differ a lot from WT? What are the top positive marker genes?** 


Well done everyone! Now you have a good understanding about what information you can get out from singe-cell RNA-seq data.

***
### Home: [Gene expression using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R)
### Previous: [Clustering](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-VII:-Clustering)

***
_Developed by Vanja Börjesson, 2019. Revised by Vanja Börjesson 2020._