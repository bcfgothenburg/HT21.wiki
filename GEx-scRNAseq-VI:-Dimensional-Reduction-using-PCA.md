_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

New its time to reduce the dimensions on the scaled data and visualize the data.  

1. Use `RunPCA()` with default settings to reduce the dimensions. 

2. Make a Dim-Plot using `DimPlot()` and specify `reduction` method. 

One way to look at batch effects in our data is by looking at the PCA coloured based on the samples. To do this we need to add sample info to our meta data. Usually different samples will get a different tag on the cell barcodes. 

3. Take a look at the cell barcodes and see if you can see the tags. One way is by using the head(colnames()) function. 

The barcodes is usually a - followed by a number. In this case, all barcodes ending with -1 is the WT, and the ones ending with -2 is the APP/PI1 sample. 

4. Add this info to the meta data in our object by first adding the numbers `sapply(strsplit(colnames(brain_object), split='-'), '[[',2)`. Remember that you add this meta data by assigning it to `object$new_meta`. 

5. Look to check that you have the meta data in the object `head(object@meta.data)`.

6. Them make a new plot but this time add `group.by=`.  

You can visualize the different PCs by plotting a heat map for every PC. 


Now its time to determine how many PCs to use for downstream analysis. To many PCs ads more noise to the data, and to few do not give as enough information. One way of deciding how many PCs to use is by making an elbow plot which shows how many standard variations that is explained in every PC. 

7. Plot an elbow plot using function `ElbowPlot()`.

The number you choose depends on the biological question you have. More PCs might find rare subtypes of cells, but might also add some noise to your analysis. 

**Q. How many PCs would you decide to continue with? And why?**


***
### Next: [Clustering](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-VII:-Clustering)
### Previous: [Normalization and scaling](https://github.com/bcfgothenburg/HT21/wiki/GEx-scRNAseq-V:-Normalize-and-scale-the-data)
### Home: [Gene expression analysis using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R)
***
_Developed by Vanja Börjesson 2019. Revised by Vanja Börjesson 2020._