_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>     

There are many software packages for analyzing single cell RNA data; Monocle, Scanpy, SLICER, slingshot, and many others. The software we will use today is one of the most common one, Seurat. Seurat takes a count matrix as input and uses several statistical methods to perform clustering and differential expression on the data. This practical is partly based on the Satija Lab tuturial [Seurat Vignette](https://satijalab.org/seurat/vignettes.html).

1. First you have to load the packages `dplyr` and `Seurat` using the `library()` function.    

2. If you don't have them go ahead and install them using `install.packages()`. 

3. Check that you have the correct version of Seurat, should be 3.something. To do this you can run `sessionInfo()`

For this analysis we will be using a brain [dataset](http://www.brainimmuneatlas.org/download.php) from mouse with two different conditions; one with a transgene APPS/PS1 and one WT. We will try to classify the cells into different celltypes and then compare the expression patterns between APPS/PS1 and WT in Microglia cells. If you are interested, have a look at the article [nature neuroscience](https://www.nature.com/articles/s41593-019-0393-4) based on these datasets. 

4. Download the Gene-cell count matrix for "16M old APPS/PS1 and WT aggregate" and unzip the folder (`tar xvzf` or `unzip`).          

5. Read in the count data into R using the Seurat function `Read10X()`.     

6. Look at the data to see the structure and dimensions.

7. Create a Seurat object where counts and all metadata will be stored using `createSeuratObject()`. When creating the object, remove genes that are expressed in fewer than 3. cell, and remove cells that have less then 200 genes expressed. You can change the numbers if you want.   

8. Take a look at the object again. 

**Q. How many genes and cells where removed?**

***
### Next: [Quality control and filtering](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-III:-QC---quality-control-and-filtering)
### Previous: [Instructions](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-I:-Instructions)
### Home: [Gene expression analysis using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R)
***

_Developed by Vanja Börjesson, 2019._