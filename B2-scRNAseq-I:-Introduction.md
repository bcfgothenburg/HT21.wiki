**The purpose of these exercises is to introduce you to the post-processing of scRNA-seq data. You will assess the quality of the data and filter accordingly. Then you will follow the current standard for expression analysis of scRNAseq data.**

> Your task is to identify clusters of genes with similar expression as well as possible marker genes for these clusters that could be significant for  mammary epithelial cell development.
>
> Write a report where you shortly describe the different steps taken to identify statistically significant genes, include any details you may consider important. Incorporate relevant graphical representations and your overall conclusions.
>
>> Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/clusters.png" width="80%"></p>

***

*Due to the limit in time, you won't be processing raw data, but rather interpreting the results from a pregenerated count data. These analyses can be performed using a web server (Galaxy, for instance), where you can choose an array of tools to produce the same output files you will be provided with. Throughout the practical, we include the command lines we have used in a linux environment to generate the output files.*

## The Data

Today there are a number of sources for both raw single cell data and processed count data for running similar types of analysis available through [10X Genomics](https://support.10xgenomics.com/single-cell-gene-expression/datasets/) as well as other resources such as [ArrayExpress](https://www.ebi.ac.uk/arrayexpress/experiments). The dataset that you will work with comes from the *scRNAseq* package from Bioconductor which contains gene-level counts for a collection of public scRNAseq datasets as SingleCellExperiment objects.
Specifically, we will work with mouse mammary gland single-cell RNAseq data from [Bach et al. (2017)](https://www.nature.com/articles/s41467-017-02001-5).
Characterising mammary epithelial cells and their regulation during development is crucial for profiling breast cancer transcriptomics thus today we will explore the different developmental stages and the marker genes that might be distinguish as significant.

<table>
<tr><th>features.tsv </th><th>barcodes.tsv</th></tr>
<tr><td>

|<span style="font-weight:normal">ENSMUSG00000051951</span>| <span style="font-weight:normal">Xkr4</span> |
|--|--|
| ENSMUSG00000089699 | Gm1992  |
| ENSMUSG00000102343 | Gm37381 |                              
| ENSMUSG00000025900 | Rp1     |                                        
| ENSMUSG00000109048 | Rp1     |                        
| ENSMUSG00000025902 | Sox17   |  


</td><td>


|<span style="font-weight:normal">AAACCTGAGGCCATAG-1</span>| 
|--|
|AAACCTGCATCGGGTC-1|
|AAACGGGTCAAACGGG-1|                                                   
|AAAGATGAGATAGCAT-1|                              
|AAAGATGAGATATGCA-1|                             
|AAAGATGAGTACGTTC-1| 

</td></tr> </table>


<table>
<tr><th>matrix.mtx</th></tr>
<tr><td>


|<span style="font-weight:normal">0</span>|<span style="font-weight:normal">0</span>|<span style="font-weight:normal">0</span>|<span style="font-weight:normal">1</span>|<span style="font-weight:normal">4</span>|<span style="font-weight:normal">0</span>|<span style="font-weight:normal">0</span>|<span style="font-weight:normal">0</span>|<span style="font-weight:normal">0</span>|<span style="font-weight:normal">1</span>|
|--|--|--|--|--|--|--|--|--|--|
|--|--|--|--|--|--|--|--|--|--|
|--|--|--|--|--|--|--|--|--|--|
|--|--|--|--|--|--|--|--|--|--|
|--|--|--|--|--|--|--|--|--|--|

</td></tr> </table>


scRNAseq counts from the standard CellRanger pipeline will provide you with the files represented in the tables above where the barcodes file contains cellular barcodes present in dataset, a feature file has the IDs of quantified genes, and a matrix file contains the count values where rows are associated the gene IDs and columns correspond to the cellular barcodes. Since we are using data from a SingleCellExperiment object, we will have the same information just provided in a slightly different format.

***
### Next: [scRNAseq II: QC, Filtering, and Normalization](https://github.com/bcfgothenburg/HT21/wiki/B2-scRNAseq-II:-QC-Filtering-Normalization)
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/BioiinformaticsII)
***

_Developed by Alina Orozco, 2021._
_Modified by Alina Orozco, 2021_