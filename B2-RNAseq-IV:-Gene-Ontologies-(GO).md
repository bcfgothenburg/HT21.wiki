### Course: HT21 Bioinformatics 2 (SC00038)
<hr>

## Gene Ontology analysis 

The resulting gene list obtained of DE analysis can be very long and hard to interpret. In order to summarize the lists one could perform a Gene Onlogy analysis (GO). Gene ontologies describes 3 different aspects:  

* __Molecular function__ - A molecular process that can be carried out by the action of a single macromolecular machine, usually via direct physical interactions with other molecular entities 
* __Cellular component__ -  A location, relative to cellular compartments and structures, occupied by a macromolecular machine when it carries out a molecular function
* __Biological process__ - A biological process represents a specific objective that the organism is genetically programmed to achieve

You can read more about Gene Ontologies [here](http://geneontology.org/docs/ontology-documentation/)  

In this part of the practical we will use our significant gene list from the differential expression analysis to perform a gene set enrichment analysis to find affected GO terms. 

First lets install the tool, if you don't have it already remove the hash and run the ``BioCManager``, otherwise go directly to loading the package using ``library``.  

```r
#BiocManager::install("topGO")
#BiocManager::install("Rgraphviz")
library(topGO)
library(Rgraphviz)
```

First read in the result from the differential expression analysis.  

```r
# Reading the data
res<-read.table("VL_vs_Ctrl_DE.txt", header=T, sep="\t")
head(res)
```

We start by generating the ``topgo`` object looking at the ontology ``biological process`` (BP). 

```r
# Defining the ontology to use
ONT="BP"

# Creating the dataset
res_GO <- new("topGOdata", 
              description = "Leishmaniasis project", 
              ontology    = ONT, 
              allGenes    = setNames(res$padj, rownames(res)), 
              geneSel     = function(x) x<0.01,  
              nodeSize    = 10, 
              mapping     = "org.Hs.eg.db", 
              ID          = "ensembl", 
              annot       = annFUN.org)

# Displaying the info
res_GO
```

>Q22. Looking at the object how many significant genes are used in the analysis, why are not all 1227 significant genes used?

Then we perform the enrichment test. There are several tests, and here we will use ``Kolmogorv Smirnov``. This test is used when you have manipulated data as input (P-values). KS test compares the distribution of P-values expected at random to the observed distribution of P-values. There are different methods to use in topGO, here we use the default one, ``weigth01``, which is a mixture of the methods ``elim`` (a method that goes through the hierarchy of the go terms and discards significant descendant GO-terms if it hits further up) and ``weight`` (a method that compares the significant scores to detect the most significant term in the hierarchy):

```r
# Running the statistical test
resultKS <- runTest(res_GO, 
                    algorithm = "weight01", 
                    statistic = "ks") # Statistical test KS

# Creating a table with the results
res_GO_table_BP <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 15)  #top 15 GO to a table 
# Displaying the results
res_GO_table_BP
```

You read the different columns as described below:  
* **GO.ID** - Gene ontology ID  
* **Term** - Describing the go term  
* **Annotated** - How many genes does the GO term contain  
* **Significant** - How many of these GO terms are significantly enriched in your list  
* **Expected** - How many would you expect by chance 
* **Weigth1_KS** - P-value from the KS test with the weight method  

The majority of the processes affected seem to be linked to the mitochondria. 

You can also visualize the results in the console. 

```r
# displaying the GO graphic
showSigOfNodes(res_GO, 
               score(resultKS), 
               firstSigNode = 1, 
               useInfo      = 'all')
```

Or save the plot directly to a pdf 

```r
# printing the graph into a file, 
# saved in the location you set as working directory
printGraph(res_GO, 
           resultKS,  
           firstSigNodes = 1, 
           fn.prefix     = "tGO", 
           useInfo       = "all", 
           pdfSW         = TRUE)
```

In this graph you can see the significant ``GO-Term GO:0070126 mitochondrial translational termination`` in the red square at the lower part of the plot and its location in the hierarchy. 

Repeat the same analysis focusing on the ``cellular component`` (CC). _Hint: you just need to replace ``ONT="BP"`` to ``ONT="CC"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_CC``_

<!--
```r

ONT="CC"
res_GO <- new("topGOdata", 
                 description = "Leishmaniasis project", 
                 ontology    = ONT, 
                 allGenes    = setNames(res$padj, rownames(res)), 
                 geneSel     = function(x) x<0.01,  
                 nodeSize    = 10, 
                 mapping     = "org.Hs.eg.db", 
                 ID          = "ensembl", 
                 annot       = annFUN.org)

resultKS <- runTest(res_GO, 
                       algorithm = "weight01", 
                       statistic = "ks") # Statistical test KS

res_GO_table_CC <- GenTable(res_GO,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 15)  #top 15 GO to a table 

res_GO_table_CC

```
-->


>Q23. Which is the most significant ``cellular component`` we find? How significant is it based on the KS test?

Now, do the same analysis with the final GO class ``molecular function`` (MF). _Hint: you just need to set ``ONT="MF"`` and when running the ``GeneTable()`` function, save it as ``res_GO_table_MF``_

<!--
```r

ONT="MF"
res_GO <- new("topGOdata", 
              description = "Leishmaniasis project", 
              ontology    = ONT, 
              allGenes    = setNames(res$padj, rownames(res)), 
              geneSel     = function(x) x<0.01,  
              nodeSize    = 10,  
              mapping     = "org.Hs.eg.db", 
              ID          = "ensembl", 
              annot       = annFUN.org)

resultKS <- runTest(res_GO, 
                    algorithm = "weight01", 
                    statistic = "ks") # Statistical test KS

res_GO_table_MF <- GenTable(res_GO_MF,
                            Weigth1_KS = resultKS, 
                            orderBy    = "Weigth1_KS",
                            ranksOf    = "Weigth1_KS",
                            topNodes   = 15)  #top 15 GO to a table 

res_GO_table_MF

```
-->

>Q24. Which is the most significant ``molecular function`` we find? How significant is it based on the KS test?

Let's merge the top 15 GO terms from each class and view it in a table:

```r
# Merging results into one table
Results_Topgo <- cbind(BP=res_GO_table_BP$Term,
                       CC=res_GO_table_CC$Term,
                       MF=res_GO_table_MF$Term)

# Visualizing the table
View(Results_Topgo)
```

>Q25. Do you find any hits in the different go terms that are known to be linked to visceral leishmaniasis?


***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-II) 
### Previous: [RNAseq III: Differential expression analysis](https://github.com/bcfgothenburg/HT21/wiki/B2-RNAseq-III:-Differential-expression-analysis)
***

_Developed by Sanna Abrahamsson, 2021._
