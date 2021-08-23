### Course: HT21 Bioinformatics 2 (SC00038)
<hr>

The resulting gene list obtained of DE analysis can be very long and hard to interpret. In order to summarize the lists one could perform a Gene Onlogy analysis (GO). Gene ontologies describes 3 different aspects:  

* Molecular function  
* Cellular component  
* Biological process  

You can read more about GO [here](http://geneontology.org/docs/ontology-documentation/)  

In this part of the practical we will use our significant gene list from the differential expression analysis to perform a gene set enrichment analysis to find affected GO terms. 

First lets install the tool, if you dont have it already remove the hash and run the BioCManager, otherwise go direcly to loading the package using library.  

```r

#BiocManager::install("topGO")
library(topGO)

```

First read in the result from the differential expression analysis.  

```{R}

res_ann<-read.table("VL_vs_Ctrl_DE.txt", header=T, sep="\t")
head(res_ann)

```

We start by generating the topgo object looking at the ontology biological process (BP). 

**BP - A biological process represents a specific objective that the organism is genetically programmed to achieve.** 

```{R}

ONT="BP"

res_GO_BP <- new("topGOdata", description = "Leishmaniasis project", ontology =ONT, allGenes    = setNames(res$padj, rownames(res)), geneSel     = function(x) x<0.01,  nodeSize = 10, mapping = "org.Hs.eg.db", ID = "ensembl", annot = annFUN.org)

res_GO_BP

```

>Q. Looking at the object how many significant genes are used in the analysis, why are not all 1227 significant genes used?

The we performa a enrichment test using kolmogorv Smirnov. Which is the one to use when you have manimulated data as input (P-values). KS test compares the distribution of P-values expected at random to the observed distribution of P-values. There are different methods to use in TOPGO, here we use the default one, weigth01, which is a mixture of the methods elim (A method that goes throught the hierarchy of the go terms and discards significant descendant GO-terms if it hits further up) and weight (that compares the significant scores to detect the most significant term in the hierachy).  

```{R}

resultKS_BP <- runTest(res_GO_BP, algorithm = "weight01", statistic = "ks") # Statistical test KS
res_GO_table_BP <- GenTable(res_GO_BP,Weigth1_KS = resultKS_BP, orderBy  = "Weigth1_KS",ranksOf  = "Weigth1_KS",topNodes =15)  #top 15 GO to a table 

```

You read the different columns as described below  
* GO.ID - gene ontology ID  
* Term - Describing the go term  
* Annotated - How many genes does the GO term contain  
* Significant - How many of these GO terms are significantly enriched in your list  
* Expected - How many would you expect by chance.  
* Weigth1_KS - P-value from the KS test with the weigth method  

The majority of the processes affected seem to be linked to the mitochondria. 
You can also visualize the results in the console. 

```{R}

showSigOfNodes(res_GO_BP, score(resultKS_BP), firstSigNode=1, useInfo ='all')

```

Or save the plot directly to a pdf 

```{R}

printGraph(res_GO_BP, resultKS, firstSigNodes = 1, fn.prefix = "tGO", useInfo = "all", pdfSW = TRUE)

```

In this graph you can see the significant GO-Term GO:0070126 mitochondrial translational termination in the red square below and which this term is positioned in the tree. 

Lets do the same analysis but looking at the Cellular component (CC)


**CC - A location, relative to cellular compartments and structures, occupied by a macromolecular machine when it carries out a molecular function.**

```{R}

ONT="CC"
res_GO_CC <- new("topGOdata", description = "Leishmaniasis project", ontology =ONT, allGenes    = setNames(res$padj, rownames(res)), geneSel     = function(x) x<0.01,  nodeSize = 10, mapping = "org.Hs.eg.db", ID = "ensembl", annot = annFUN.org)
resultKS_CC<- runTest(res_GO_CC, algorithm = "weight01", statistic = "ks") # Statistical test KS
res_GO_table_CC <- GenTable(res_GO_CC,Weigth1_KS = resultKS_CC, orderBy  = "Weigth1_KS",ranksOf  = "Weigth1_KS",topNodes =15)  #top 15 GO to a table 

res_GO_table_CC

```

>Q. Which is the most significant cellular component we find? How significant is it based on the KS test?**

Lets do the same analysis with the final GO class molecular function (MF).

**MF - A molecular process that can be carried out by the action of a single macromolecular machine, usually via direct physical interactions with other molecular entities**

```{R}

ONT="MF"
res_GO_MF <- new("topGOdata", description = "Leishmaniasis project", ontology =ONT, allGenes    = setNames(res$padj, rownames(res)), geneSel     = function(x) x<0.01,  nodeSize = 10, mapping = "org.Hs.eg.db", ID = "ensembl", annot = annFUN.org)
resultKS_MF<- runTest(res_GO_MF, algorithm = "weight01", statistic = "ks") # Statistical test KS
res_GO_table_MF <- GenTable(res_GO_MF,Weigth1_KS = resultKS_MF, orderBy  = "Weigth1_KS",ranksOf  = "Weigth1_KS",topNodes =15)  #top 15 GO to a table 

res_GO_table_MF

```

>Q. Which is the most significant Mulecular function we find? How significant is it based on the KS test?

Lets merge the top 15 goterms from each group and view it in a table.

```{R}

Results_Topgo<-cbind(BP=res_GO_table_BP$Term,CC=res_GO_table_CC$Term,MF=res_GO_table_MF$Term)

View(Results_Topgo)

```

>Q. Do you find any hits in the different go terms that are known to be linked to Leishmania?


***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-II) 
### Previous: [RNAseq II: QC and data preprocessing](https://github.com/bcfgothenburg/HT21/wiki/B2-RNAseq-II:-QC-and-data-preprocessing)
***

_Developed by Marcela Dávila, 2013._
_Modified by Marcela Dávila, 2017_
