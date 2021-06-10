_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

Now the data is loaded and annotated. It’s time to start analyzing the
data\!

1.  First we need to create a design matrix. We will do a few different
    comparisons;
      - within each phenotype we will compare the two diseases,
      - then we will also within each disease compare the two phenotypes.
      1. For the design matrix, first create a combined vector of the disease and phenotype vectors using `paste0`:
      ```
      Treat <- factor(paste(targets$disease,targets$phenotype,sep="."))
      ```
      2.  Use the `model.matrix()` function to create the design matrix,
        for comparing the two diseases and the phenotypes, giving it the
        Treat vector. Start with the example code below and fill in the
        correct vector.
      ```
      design <- model.matrix(~ 0 + ... )
      ```
      3.  Change the column names of the design matrix to “CD.infl”,
        “CD.nInfl”, “UC.infl” and “UC.nInfl”
      ```
      colnames(design) <- c( ... )
      ```
2.  Create a contrast matrix with 4 contrasts with the `makeContrasts()`
    function. You need to create one contrast for CD.infl-UC.infl, one
    for CD.nInfl-UC.nInfl, one for CD.infl-CD.nInfl and one for
    UC.infl-UC.nInfl.
3.  Since we need to make comparisons both within and between subjects,
    it is necessary to treat Patient as a random effect. This can be
    done in limma using the `duplicateCorrelationfunction`. Remember to
    use the argument `block=` to specify which measurements are from the
    same individual.
4.  Fit the linear models with the `lmFit()` functions using your
    normalized data and the design matrix as input. Save the result in a
    variable. Again here you need to specify the argument `block=`, and
    the argument `correlation=` with the correlation you just
    calculated.
5.  Compute coefficients and errors with `contrasts.fit()`. Use your
    linear fit and the contrast matrix as input. Store the results in a
    variable.

6.  Finally use the `eBayes()` function to calculate moderated
    t-statistics for the linear models and store the results in
    a variable.

7.  **Above you are doing 4 comparisons, which comparisons are
    paired/unpaired?**

***
### Next: [Results](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-VII:-Results)  
### Previous: [Annotation](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-V:-Annotation)  
### Home: [Gene Expression Analysis using R](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R)
***

_Developed by Arvid Sondén 2016. Revised by Maria Nethander 2017. Revised by Malin Östensson 2019_