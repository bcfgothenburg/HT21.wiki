_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

In this section we will annotate the probes on the array so we know
which genes we have in our dataset.

1.  The function `fData()` can extract feature data from your
    ExpressionSet objects.

Take a look at the head of the feature data from your background corrected and normalized data
set.

``` r
head(fData(esetBN))
```

As you saw, the feature data is currently empty but you can get the row
names with the function
    `rownames()`:

``` r
rownames(head(fData(esetBN)))
```

The row names tell you the names of the probes. They are not very
informative, but currently this is all you know about the probes.

2.  We will use the `hugene10sttranscriptcluster.db`
    annotation package to add some gene names to the data. You will get
    the code here, but use the help files for the functions and try to
    understand what happens. You might need to make some small
    adjustments to the code

<!-- end list -->

``` r
ID              <- featureNames(esetBN)
Symbol          <- getSYMBOL(ID, "hugene10sttranscriptcluster.db")
fData(esetBN) <- data.frame(Symbol = Symbol)
```

3.  Now use the `fData()` function together with the `head()` function
    again on your normalized data to see the the gene names of your
    first probes.

4.  Here you can see that we have a lot of `NA`s, which means that not
    all probes for this array is associated with a known gene. We will
    now filter out the probes that do not have an annotated gene:

``` r
keep <- which(!is.na(fData(esetBN)$Symbol))
esetBNfiltered<-esetBN[keep,]
```

5. **Why do you think we want to remove the probes that do not annotate to
a gene in our downstream analysis?**


***
### Next: [Data analysis](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-VI:-Data-analysis)  
### Previous: [Quality control](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-IV:-Quality-control)  
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R)
***

_Developed by Arvid Sondén 2016. Revised by Maria Nethander 2017. Revised by Malin Östensson 2019-2020_