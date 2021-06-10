_Course: HT21 Gene expression analysis using R (SC00034)_
<hr>

## Download and read data

The data used for this exercise is available at
<https://www.ebi.ac.uk/arrayexpress/experiments/E-MTAB-2967/> To
simplify the download and analysis we have prepared the raw data in the
following
link: https://guse.sharefile.eu/d-s1c544a680044a99a

1.  Here you can choose one of 2 options:
    
    1.  In Rstudio create a new project with the option “new directory”,
        name the folder/project e.g. *Microarray*
    2.  Create a new folder on your computer where you will save this
        exercise. Use `setwd()` to set this folder to your current
        working directory.

2.  Put the folder `dataAffy` in the project folder that you created.
    Save the path to this folder into a variable that you call `readdir`


<!-- end list -->

``` r
readdir <- "dataAffy"
```

3.  Open a new (R-script or) Rmarkdown file in R and save it in your working
    directory (Microarray).

4.  You can use the `dir()` function to look at what is in the current
    working directory. Also, you can use another file path as argument
    in `dir()` to look at another directory.
    
      - Use `dir()` to take a look at what files are in your current
        working directory.
      - Use `dir()` to see what files are in the “dataAffy” folder.

5.  All files with a .CEL ending are data files, and the `targets.txt`
    file is our targets file.
    
      - Go to this directory in Windows Explorer/Finder (or a similar
        file manager on other operating systems) and open targets.txt
        in a text editor or excel to see how it looks.

6.  Now use the `readTargets()` function to read the targets file, and
    save it as a variable called targets. The file is already in a nice
    format, so all you need to input is the path to the file (which you
    stored in the variable `readdir`) and the name of the targets file.
    Use the help file for `readTargets()` if you don’t know how to write
    the arguments.

<!-- end list -->

``` r
targets<-readTargets("targets.txt", path=readdir)
```

7.  Take a look your targets object to learn what information is
    included.

<!-- end list -->

``` r
head(targets)
```

    ##         Source.Name Individual    Name    FileName         disease
    ## 164_I_        164_I        164  164_I_  164_I_.CEL Crohn's disease
    ## 164_II       164_II        164  164_II  164_II.CEL Crohn's disease
    ## 183_I         183_I        183   183_I   183_I.CEL Crohn's disease
    ## 183_II       183_II        183  183_II  183_II.CEL Crohn's disease
    ## 2114_I       2114_I       2114  2114_I  2114_I.CEL Crohn's disease
    ## 2114_II     2114_II       2114 2114_II 2114_II.CEL Crohn's disease
    ##                           phenotype
    ## 164_I_  non-inflamed colonic mucosa
    ## 164_II      inflamed colonic mucosa
    ## 183_I   non-inflamed colonic mucosa
    ## 183_II      inflamed colonic mucosa
    ## 2114_I  non-inflamed colonic mucosa
    ## 2114_II     inflamed colonic mucosa

8.  We will now read all the data into R. Since we work with Affymetrix
    data we use
    <!--the `ReadAffy()` function from the `affy` package or-->
    `read.celfiles()` in the `oligo` package.
      - Read in the data using the <!-- `affy::ReadAffy()` or -->
        `read.celfiles()` function, and store it in an object called
        `rawData`. You will need to input a vector of filenames (using
        the `filenames` argument), the filenames vector need to be the
        full path to the files, to get this you can use
        `file.path(readdir,vector_of_filenames)` (replace
        `vector_of_filenames` with the correct
        vector)<!--and a path to the data files (using the celfile.path argument)-->.
      - By default the samples get the same names as the data files, but
        since you have a sample name vector in the targets data frame
        you can use this together with the `sampleNames` argument to
        give the samples proper names.

9.  **Describe the dataset that you have just read into R. Your
    description should include:**
      - **array annotation**
      - **sample size**
      - **number of probes**
      - **study design, which groups are present in the dataset, is it a
        paired or unpaired design?**


<!-- end list -->


***
### Next: [Quality control](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-IV:-Quality-control)  
### Previous: [Install and load packages](https://github.com/bcfgothenburg/HT21/wiki/GEx-MA-II:-Install-and-load-packages)
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT21/wiki/Gene-expression-using-R) 
***

_Developed by Arvid Sondén 2016. Revised by Maria Nethander 2017. Revised by Malin Östensson 2019-2020_