_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

Now we can proceed with the differential expression testing. The ``DESeq()`` function does all the hard work, it basically performs three steps:

* Compute a scaling factor for each sample to account for differences in read depth and complexity between samples
* Estimate the variance among samples
* Test for differences in expression among groups

1. Use the ``DESeq()`` function on the _*dds*_ object. If you inspect the help pages, there are several arguments that we could use. For this particular exercise it would be just enough to use the default values. 

2. Extract the results using the ``results()`` function into an object called _`res`_ and have a look.

Remember that since we are doing a lot of tests, as many tests as genes in our experiment, we need to correct our pvalues. DESeq already did this while testing for differences among our groups, so let's create a histogram of these adjusted pvalues and an MA-plot to inspect if there is any enrichment of DE genes.

3. Make a histogram using the ``hist()`` function on the ``padj`` column of the results object.

Again, you can prettify your histogram by using extra arguments. Add some color, a title, some axis names and 100 breaks. So it looks like:

<img src="https://github.com/bcfgothenburg/HT18/blob/master/histogram.JPG" width="50%" align="middle">
<br><br>

4. Create a MA-plot with the ``plotMA()`` function from DESeq. 

Every point in the graph is a gene. Genes that have a padj < 0.1 (default significance level threshold) will be seen in red. If you see any triangles in the plot, then those genes are outside the limits of the graph. Adjust the y-axis limit so you are able to see all the plotted points. 

There are genes that have very low counts across all the samples, these can't be tested for DE so they end up with an NA p-adj. Let's remove them.

5. Use the ``is.na()`` function on the ``padj`` column of the results object. This will test if the ``padj`` is NA.

Now let's remove those genes.

6. Save the indexes of genes that are not NA in an object. To do this, you can add a ``!`` _(not)_ before your ``is.na(res$padj)`` function.

7. Use this object as index to only display genes from the _``res``_ object that have a valid ``padj``. Once you are satisfied with your command line, store the result in the same _``res``_ object. If you check the number of genes you ended up with, it should be **19511**.

**Q3. What does the histogram tell you? Looking at the MA plot, approximately what are your highest and lowest Foldchanges? How many genes with a p-adjusted value of NA did you have?**

***
### Next: [R RNAseq VII: Results](https://github.com/bcfgothenburg/HT21/wiki/GEx-RNAseq-VII:-Results) 
### Previous: [R RNAseq V: QC Control](https://github.com/bcfgothenburg/HT21/wiki/GEx-RNAseq-V:-QC-control) 
### Home: [Gene expression analysis using R](https://github.com/bcfgothenburg/HT21/wiki/R-programming-applied-to-genomic-data)

***
_Developed by Marcela Dávila, 2017._
_Revised by Malin Östensson and Sanna Abrahamsson, 2018_