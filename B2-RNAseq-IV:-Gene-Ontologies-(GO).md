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









***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-II) 
### Previous: [RNAseq II: QC and data preprocessing](https://github.com/bcfgothenburg/HT21/wiki/B2-RNAseq-II:-QC-and-data-preprocessing)
***

_Developed by Marcela Dávila, 2013._
_Modified by Marcela Dávila, 2017_
