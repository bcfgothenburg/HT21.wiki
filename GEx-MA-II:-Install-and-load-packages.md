_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

<!--The first data that we will work with is from an experiment on MCF7
breast cancer cells using Affymetrix HGU95av2 arrays, where the aim is
to study which genes respond to estrogen (and also which ones respond
early and late, although we will not look at that aspect today).-->

1.  For this lab we need the packages limma, oligo, annotate,
    <!--estrogen,--> gplots and hugene10sttranscriptcluster.db<!--hgu95av2.db-->. They contain
    functions and data that we will use. All except `gplots` are
    bioconductor packages. `gplots` is available on CRAN. Install the
    packages using the following code:

<!-- end list -->

``` r
install.packages("gplots","statmod")

if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(c("limma", "oligo","annotate",
                       "hugene10sttranscriptcluster.db"))
```


2.  Load all the packages using the function `library()`.

3.  **Use the function `sessionInfo()` to see which versions you are
    using of the R packages. Write which versions of the above packages
    you are using in your report.**


<!-- end list -->

***
### Next: [Read data](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-III:-Read-data) 
### Previous: [Instructions](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-I:-Instructions) 
### Home: [Gene expression analysis using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R) 
***

_Developed by Arvid Sondén 2016. Revised by Maria Nethander 2017. Revised by Malin Östensson 2019-2020_