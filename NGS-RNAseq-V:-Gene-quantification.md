_Course: HT21 Analysis of next generation sequencing data (SC00204)_
<hr>

## Gene counts

The next step is to count the amount of reads aligned towards the genes in the reference genome so we can assess gene expression. 
There are multiple tools to extract the gene counts, here we will be using [featureCounts](http://subread.sourceforge.net/), one program from the ``Subread`` package which comprises a suite of software programs for processing next-gen sequencing read data.

Run ``$SUBREADFC_HOME/featureCounts`` on your ``bam`` files. Use ``Homo_sapiens.GRCh38.90.chr21.gtf`` as the reference ``gtf`` file, which contains the feature (exon/genes) coordinates in the reference genome. Dont forget to set the flags for paired-end data and for unstranded data. Save the results in your ``Counts`` directory and go to that location:

```
$SUBREADFC_HOME/featureCounts -p -s 2 -t exon -a LOCATION_OF_YOUR_FILE/Homo_sapiens.GRCh38.90.chr21.gtf -o COUNTS_DIRECTORY/YOUR_BAM_FILE.count YOUR_BAM_FILE
```

Familiarize yourself with the ``*.count`` output files and answer the following:

>Q8. How many genes have no expression at all, in each sample?. Try to use a _for loop_ 
 
>Q9. If you inspect the 5 top genes (those with the most amount of reads) are they the same across all samples? 

Now, let's normalize our counts. There are different methods to normalize our counts: PKM, RPFK, FPKM and TPM. [This](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) is a nice blog that discusses their calculation, pro and cons. Here we will use ``TPMs``. 

Run ``/home/teacher5/rnaseq/tpm.pl`` on each sample. And answer questions ``Q8`` and ``Q9`` with the newly created files:

```
/home/teacher5/rnaseq/tpm.pl YOUR_COUNTS_FILE > YOUR_COUNTS_FILE.tpm
```

>Q10. Are the same top genes in the raw counts and in the normalized ones? Why/Why not?


``DESeq2``, one of the statistical packages to perform DE analysis, needs a count matrix of the raw counts as input, meaning you have to merge all your count files so all columns represent one sample and all the rows represent one gene. 

Create such matrix. Hint: you can use a combination of ``paste`` and ``cut`` can help you to merge data files horizontally and select the corresponding columns. Before you start, you need to know that the gene tables are in the same order and contains the same amount of data.

>Q11. What are the dimensions of your matrix? 


***
### Next: [RNAseq VI: Paired DE analysis](https://github.com/bcfgothenburg/HT21/wiki/NGS-RNAseq-VI:-Paired-DE-analysis)
### Previous: [RNAseq IV: BAM Optional](https://github.com/bcfgothenburg/HT21/wiki/NGS-RNAseq-IV:BAM-Optional)
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Sanna Abrahamsson, 2018._
_Modified by Marcela Davila, 2021._