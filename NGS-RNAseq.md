_Course: HT21 Analysis of next generation sequencing data (SC00204)_
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze RNAseq expression sequencing data.**

***

## The Data

The dataset is a treatment comparison in parathyroid tumors and it is publicly available from the article by [Felix Haglund et al., “Evidence of a Functional Estrogen Receptor in Parathyroid Adenomas”, J Clin Endocrin Metab, 2012](https://www.ncbi.nlm.nih.gov/pubmed/23024189). 

The purpose of the experiment was to investigate the role of the estrogen receptor in parathyroid tumors. The investigators derived primary cultures of parathyroid adenoma cells from 4 patients. These primary cultures were treated with diarylpropionitrile (DPN), an estrogen receptor β agonist, or with 4-hydroxytamoxifen (OHT). RNA was extracted at 24 hours and 48 hours from cultures under treatment and control. We will only focus on one time point (48 hrs).

| Treatment | sample (P1) | sample (P2) | sample (P3) | sample (P4) |
|------|-------------|-------------|-------------|-------------|
| Control  | SRS308866 | SRS308872 | SRS308878 | SRS308883 | 
| DPN  | SRS308868 | SRS308874 | SRS308880 | SRS308885 | 
| OHT  | SRS308870 | SRS308876 | SRS308882 | SRS308887 | 

## The server 

Connect to the server using MobaXterm (PC users) or your local Terminal (MACS users):
```
    ssh -X your_account@rudy.biomedicine.gu.se
```

Set the environment by adding the following paths to your ``.bashrc`` file:

```
SAMTOOLS_HOME=$bin/samtools-1.9/bin
MULTIQC_HOME=$bin
SUBREAD_HOME=$bin/../.local/bin
SUBREADFC_HOME=$bin/subread-2.0.0-Linux-x86_64/bin
```
Reload your ``.bashrc`` with the ``source`` command.

## Alignment QC

As you have already performed the quality filtering and alignment steps in previous exercises, we are taking on the analysis from the alignment files. So, just to refresh our minds:

>Q1. What are the typical steps you perform to obtain the alignment file? 

_Note: Due to time limit, we will be working with a subset of the data, that corresponds to ``chr21``. Besides, we will be practicing using the **for loop** to automate tasks since we are dealing with 12 samples and it would be a lot of typing if you do one sample at the time!_


Create an ``RNAseq`` folder in your home directory. 

Within it, create the folders ``db``, ``Alignment`` and ``Counts``.

Create links to:

1. Alignment files from ``/home/teacher5/rnaseq/Alignment`` to your ``Alignment`` directory. You can use a _**for loop**_ for this:

```
for i in /home/teacher5/rnaseq/Alignment/*; do ln -s $i Alignment/; done
```
2. Database files from ``/home/teacher5/rnaseq/db`` to your ``db`` directory. You can also use a _**for loop**_ if you want, follow the example above.

## Alignment QC with samtools

[Samtools](http://www.htslib.org/doc/samtools.html) is a great tool to gather the alignment statistics. 

Go into your ``Alignment`` directory and ``index`` your BAM files, using this CMD line:

```
$SAMTOOLS_HOME/samtools index YOUR_BAM_FILE
```

_NOTE: Remember that we can use a _**loop**_ to run a command on multiple samples. See below how you can do it for the ``flagstat`` command:_
```
for i in  *.bam; do $SAMTOOLS_HOME/samtools flagstat $i > ${i%.bam}.flagstat; done
```

Now, create statistic files using ``flagstat`` files and ``idxstats`` for each sample:

```
$SAMTOOLS_HOME/samtools flagstat YOUR_BAM_FILE > YOUR_BAM_FILE.flagstat
$SAMTOOLS_HOME/samtools idxstats YOUR_BAM_FILE > YOUR_BAM_FILE.idxstats
``` 

Run also ``$FASTQC_HOME/fastqc`` on each sample, using the following CMD line: 
```
$FASTQC_HOME/fastqc YOUR_BAM_FILE
```

When all these statistic reports are generated, merge them using ``$MULTIQC_HOME/multiqc``:
```
$MULTIQC_HOME/multiqc .
```

Have a look at the ``multiqc HTML report``.

>Q2. Which sample has the largest amount of total reads? How many reads? 

>Q3. What is the overall sequencing quality? 

The header of the alignment file contains information of used chromosomes, as well as command lines used to generate the ``BAM`` file among others. This can be handy if you don't know how the alignment was created. Use ``$SAMTOOLS_HOME/samtools view`` with the ``-H`` flag to display the header:

```
$SAMTOOLS_HOME/samtools view -H YOUR_BAM_FILE
```

>Q4. Which aligner was used to map the reads? 

## Alignment QC using RSeQC 

[RSeQC](http://rseqc.sourceforge.net/) is a program consisting of multiple python scripts that can give you information about the quality of your data. 

The script ``infer_experiment.py`` from ``RSeQC`` is really handy when you want information about what kind of library protocol has been used (paired end, single end, stranded, non stranded). 

Before running ``RSeQC``, let's prepare the reference gene model file (``-r``):

* ``hg38_RefSeq.bed`` has the annotation for all genes, but since we are just focusing on ``chr21``, it will be quicker to have a subset of the ``bed`` file. 
     * Create a new file with only genes belonging to ``chr21`` (use ``grep`` or ``awk``)
     * Save it as ``hg38_RefSeq_chr21.bed`` under your ``db`` directory

Run ``$SUBREAD_HOME/infer_experiment.py``. Try to use a _for loop_ to automate your analysis:

```
$SUBREAD_HOME/infer_experiment.py -r LOCATION_OF_YOUR_FILE/hg38_RefSeq_chr21.bed -i YOUR_BAM_FILE > YOUR_BAM_FILE.infer_experiment
```

>Q5. What RNA-seq experiment design did you infer?. You can check the documentation if you need help to interpret the results

Sometimes you can have problems with the RNA being fragmented (e.g degraded). You can detect this by having more coverage over the one end of the gene compared to the other. You can visualize this by using ``$SUBREAD_HOME/geneBody_coverage.py``:

```
$SUBREAD_HOME/geneBody_coverage.py -i BAM_FILE1,BAM_FILE2,BAM_FILE3,... -r LOCATION_OF_YOUR_FILE/hg38_RefSeq_chr21.bed -o geneBodyCoverage.pdf &
```

The fragmentation analysis is really slow (it will take around 30 mins to complete on our small dataset). To save time we are running the script in the background (using a  ``&`` at the end of your command) and return to have a look when it is done. 

>Q6. Do you think we have a problem with fragmentation? Have a look at the ``curves.pdf`` plot

Another useful metric is to know where the reads have mapped. Since RNAseq data targets mRNA, we do not expect to have a lot of sequencing data in introns for instance. Use ``$SUBREAD_HOME/read_distribution.py`` on your ``bam`` files.


```
$SUBREAD_HOME/read_distribution.py -i YOUR_BAM_FILE -r LOCATION_OF_YOUR_FILE/hg38_RefSeq_chr21.bed > YOUR_BAM_FILE.distribution
```
>Q7. Which feature has the most reads, does that correlate with the type of sequencing we have?

## Investigating the BAM file

We can also use [samtools](http://www.htslib.org/doc/samtools.html) to inspect and filter alignment files. So let's try it.

### Extracting reads

Use ``samtools view`` with the flag for filter ``-f`` to extract all the unmapped reads from the ``SRS308866_Aligned.sortedByCoord.out.bam`` in /home/teacher5 and save to a new file. You can use [this](https://broadinstitute.github.io/picard/explain-flags.html) page to find the correct value to ``-f``. The flag values are found in the second column in the alignment file and contains the properties of the different reads (mapped, unmapped, first in pair, mapping strain etc).  

Extract all mapped read from chr5 and save it as ``SRS308866_chr5_Aligned.sortedByCoord.out.bam``. Don't forget to create the corresponding index file.

>Q8. How many unmapped reads did you have? How many reads are mapped to chr5? 

### Investigating unmapped reads

From the unmapped file extract one unmapped sequence. 

>Q9. Why didn't this sequence mapped to our reference genome? Hint: Use blastn to identify the origin of this sequence. Full blastn database is found here ``/home/teacher5/db_nt_2019/nt``. You need to save the unmapped read as a fasta file and input it as a query in the search. Read more about blastn by typing ``blastn -h`` in the terminal.  

### Understanding CIGAR string

Let's have a look at the CIGAR string, which contains information about how the read mapped. For instance, an ``M`` means a match while an ``N`` means that there has been a splice in the alignment compared to the reference. The ``N`` is very common in RNA-seq.

Extract the reads that match the ``SRR479053.13403051`` identifier from ``SRS308866_Aligned_chr5.sortedByCoord.out.bam``. Have [this](https://broadinstitute.github.io/picard/explain-flags.html) page in mind.

Have a look at the CIGAR string (column 6). 

>Q10. Explain the CIGAR string

Now have a look at the reads that match the ``SRR479053.3965599`` identifier. 

Here you can find an ``S``, which stands for soft clipping. Soft clipping happens when the first part of the read is clipped away while the second part of the read maps perfectly. This might be due to many things: there might be a drop in the sequencing quality or a problem in the alignment. However this might also be a clue about possible fusions (one part of the gene being inserted somewhere else in the genome). Have this in mind when we are going to the following section about IGV. 

## Visualization with IGV 

Load ``SRS308866_chr5_Aligned.sortedByCoord.out.bam`` into [IGV](http://software.broadinstitute.org/software/igv/). Make sure that you have the alignment file and the indexed file in the same folder.

>Q11. Is the alignment stranded or not? Does it agree with what you found using the ``infer_experiment.py`` script? 

Zoom in so you can see the ``SRR479053.3965599``

>Q12. To which region does the ``N`` of the CIGAR string corresponds to? Would you have a higher/lower proportion of ``Ns`` in your alignments if you would've mapped towards the transcriptome instead of the entire reference genome?

Now let's have a look a the soft clipped reads. Go to ``View -> Preferences -> Alignments -> Show soft-clipped bases`` if it is not already enabled. 

Zoom in to ``SRR479053.3965599``.

>Q13.  What is the nucleotide sequence that has been soft-clipped? 

## Gene counts

The next step is to count the amount of reads aligned towards the genes in the reference genome so we can assess gene expression. 
There are multiple tools to extract the gene counts, here we will be using [featureCounts](http://subread.sourceforge.net/), one program from the ``Subread`` package which comprises a suite of software programs for processing next-gen sequencing read data.

Run ``$SUBREADFC_HOME/featureCounts`` on your ``bam`` files. Use ``Homo_sapiens.GRCh38.90.chr21.gtf`` as the reference ``gtf`` file, which contains the feature (exon/genes) coordinates in the reference genome. Dont forget to set the flags for paired-end data and for unstranded data. Save the results in your ``Counts`` directory and go to that location:

```
$SUBREADFC_HOME/featureCounts -p -s 2 -t exon -a LOCATION_OF_YOUR_FILE/Homo_sapiens.GRCh38.90.chr21.gtf -o COUNTS_DIRECTORY/YOUR_BAM_FILE.count YOUR_BAM_FILE
```

Familiarize yourself with the ``*.count`` output files and answer the following:

>Q14. How many genes have no expression at all, in each sample?. Try to use a _for loop_ 
 
>Q15. If you inspect the 5 top genes (those with the most amount of reads) are they the same across all samples? 

Now, let's normalize our counts. There are different methods to normalize our counts: PKM, RPFK, FPKM and TPM. [This](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/) is a nice blog that discusses their calculation, pro and cons. Here we will use ``TPMs``. 

Run ``/home/teacher5/rnaseq/tpm.pl`` on each sample. And answer questions ``Q8`` and ``Q9`` with the newly created files:

```
/home/teacher5/rnaseq/tpm.pl YOUR_COUNTS_FILE > YOUR_COUNTS_FILE.tpm
```

>Q16. Are the same top genes in the raw counts and in the normalized ones? Why/Why not?


``DESeq2``, one of the statistical packages to perform DE analysis, needs a count matrix of the raw counts as input, meaning you have to merge all your count files so all columns represent one sample and all the rows represent one gene. 

Create such matrix. Hint: you can use a combination of ``paste`` and ``cut`` can help you to merge data files horizontally and select the corresponding columns. Before you start, you need to know that the gene tables are in the same order and contains the same amount of data.

>Q17. What are the dimensions of your matrix? 

## Paired DE analysis (DESeq2)

Now you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution. In this exercise you will try some different design options.

You have created a count matrix that contains only ``chr21``. For this part of the analysis you will use the entire dataset. Copy the files ``all_counts.txt`` and ``sample_description.txt`` from ``/home/teacher5/rnaseq/DE`` to your local computer. Remember you can use ``scp <origin> <target>``.

Start ``R`` in your local computer.

Select your working directory (where you have the ``all_counts.txt`` file) by clicking:

``Session -> Set Working Directory -> Choose directory``


Let's load the program ``DESeq2`` and read the count data (``all_counts.txt``) and information about the samples (``sample_description.txt``):

```r
library(DESeq2)
counts <- read.delim("all_counts.txt", row.names=1)
head(counts)                                             # look at the data

samples <-read.delim("sample_description.txt")
samples                                                  # check what information you have about the samples 
samples$patient <-as.factor(samples$patient)             # make sure patient number is not numeric
```

### Single factor design

Run the following design, where we are only taking into account the treatment for comparing the samples:

```r
ds <- DESeqDataSetFromMatrix(countData=counts, colData=samples, design=~treatment)                                       
data.frame(colData(ds))                                  # check data
dst <- DESeq(ds)                                         # run the DE analysis
dst
```

Now let's transform the data using ``vst`` (variance stabilizing transformation) in a form that makes it more suitable for clustering and visualization. Then plot the results of the Principal Component Analysis:

```r
vsd <- vst(dst, blind = FALSE)                           # blind means the dispersion will not be recalculated
plotPCA( vsd, intgroup = c( "patient", "treatment"))
```
>Q18. What does the PCA plot tell you? What type of data cluster together?

You can customize the PCA plot, to better visualize the different samples:

```r
library(ggplot2)
pcaData <- plotPCA(vsd, intgroup=c("treatment", "patient"), returnData=TRUE)
percentVar <- round(100 * attr(pcaData, "percentVar"))
ggplot(pcaData, aes(PC1, PC2, color=treatment, shape=patient)) +
  geom_point(size=3) +
  xlab(paste0("PC1: ",percentVar[1],"% variance")) +
  ylab(paste0("PC2: ",percentVar[2],"% variance")) + 
  coord_fixed()
```
Another way to visualize the clustering of the samples is by applying the ``dist()`` function to the transpose of the transformed count matrix to get sample-to-sample distances, and then provide a hierarchical clustering (hc) to the heatmap function based on the sample distances:

```r
sampleDists <- dist(t(assay(vsd)))
library("RColorBrewer")
sampleDistMatrix <- as.matrix(sampleDists)
rownames(sampleDistMatrix) <- paste(dst$treatment, dst$patient, sep="-")
colnames(sampleDistMatrix) <- rownames(sampleDistMatrix)
colors <- colorRampPalette( rev(brewer.pal(9, "Blues")) )(255)
library(pheatmap)
pheatmap(sampleDistMatrix,
         clustering_distance_rows=sampleDists,
         clustering_distance_cols=sampleDists,
         col=colors)
```
>Q19. Is the hierarchical clustering in accordance with the PCA?

Let's have a look at the results from the DE analysis:

```r
resultsNames(dst)                                         # results generated during the DE analysis
res_DPN <-results(dst,name="treatment_DPN_vs_Control")    # extracting DPN_vs_Control
head(res_DPN[order(res_DPN$padj),], 10)                   # look at 10 most associated for DPN treatment
```

>Q20. Do you find any significantly (padj < 0.05) differentially expressed genes?

Another way to visualize the amount of significant genes is by plotting a histogram of the adjusted pvalues:

```r
hist(res_DPN$padj, breaks=100, col="skyblue", border="slateblue", main="res_DPN", xlab="padj", xlim=c(0,1))
```
Do the same visualization, but now extracting ``OHT_vs_Control``. _Hint: You can just replace each ``DPN`` in the code above with ``OHT``_

>Q21. Do you fine any significantly (padj < 0.05) differentially expressed genes?

### Multifactor design

Now we will try to do a paired analysis instead, since we have information for the same patient for different treatments.

```r
dsp <- DESeqDataSetFromMatrix(countData=counts, colData=samples, design=~patient + treatment)
dsp <- DESeq(dsp)
resultsNames(dsp)  
```
>Q22. Which comparisons are available through this design? 
                                      
Let's extract ``DPN_vs_Control``:

```r
res_DPN_paired <-results(dsp,name="treatment_DPN_vs_Control")   # extracting results
head(res_DPN_paired[order(res_DPN_paired$padj),], 10)
```
>Q23. Do you find any significant DEG now when using this paired design instead? 

>Q24. Generate a histogram of the adjusted values for this paired design and compare it to the one from the previous design. Why are they different?

Now, check the statistically significant genes:

```r
res_DPN_OHT_paired_sig <- res_DPN_OHT_paired[ which(res_DPN_OHT_paired$padj < 0.01), ]
res_DPN_OHT_paired_sig
```
>Q25. How many genes have a adjusted p-value < 0.01?

Follow the same procedure, and extract ``DPN_vs_Control`` (you can just replace each ``DPN`` in the code above with ``OHT``)

>Q26. How many genes have a adjusted p-value < 0.01?

You can can investigate if there are common genes:

```r
intersect(rownames(res_DPN_paired_sig),rownames(res_OHT_paired_sig))
```

And make a graphical representation:

```
library("ggvenn")
ggvenn(list(DPN=rownames(res_DPN_paired_sig),OHT=rownames(res_OHT_paired_sig)),   # gene names
       fill_color = c("#0073C2FF", "#EFC000FF"))
```
>Q27. How many genes are statistically significant and are shared among the treatments? Briefly describe the function of these genes.

**Not all pairwise comparisons are rendered in the default analysis**. Therefore, if you are interested in one comparison that hasn't been calculated, you just need to use the ``contrast`` argument. For instance, to check differences between the two treatments **DPN** and **OHT** :

```r
res_DPN_OHT_paired<-results(dsp,contrast=c("treatment","DPN","OHT"))
head(res_DPN_OHT_paired[order(res_DPN_OHT_paired$padj),], 10)
```
Checking the statistically significant genes:

```r
res_DPN_OHT_paired_sig <- res_DPN_OHT_paired[ which(res_DPN_OHT_paired$padj < 0.01), ]
res_DPN_OHT_paired_sig
```

>Q28. How many genes have a adjusted p-value < 0.01 between treatments?

You can also generate an ``MA plot`` to visualize the log2 fold changes vs the mean normalized counts of all genes (dots in the plot), where a red dot shows statistically significant genes:

```r
plotMA(res_DPN_OHT_paired, main="res_DPN_OTH_paired",cex=0.8, ylim=c(-3,3))
```
>Q29. What does the triangles in the graph mean?

Modify the ``ylim`` parameter so you include all the values. _Hint: one way is to find the min/max values of the foldchanges: summary(res_DPN_OHT_paired$log2FoldChange)_

Now let's make a list ordered by ``padj`` and then select the top 50 genes:

```r
top=ADD_THRESHOLD
res_DPN_OHT_paired_order <- res_DPN_OHT_paired[order(res_DPN_OHT_paired$padj),]
res_DPN_OHT_paired_top <- res_DPN_OHT_paired_order[1:top,]
res_DPN_OHT_paired_top
```

You can also generate a heatmap of the normalized counts:

```r
vsd <- vst(dsp, blind = FALSE)
res_DPN_OHT_paired_top2heatmap <- assay(vsd)[rownames(assay(vsd))%in%rownames(res_DPN_OHT_paired_top),]
res_DPN_OHT_paired_top2heatmap_Mean <- res_DPN_OHT_paired_top2heatmap - rowMeans(res_DPN_OHT_paired_top2heatmap)
library(pheatmap)
pheatmap(res_DPN_OHT_paired_top2heatmap_Mean, main="res_DPN_OHT_paired top 20 genes (padj)", cluster_cols=FALSE)
```

And add some annotation for an easier interpretation:

```r
# Defining the annotation
annotation_col <- data.frame(
  Treatment = rep(c("Ctrl", "DPN", "OHT"),4),
  Patient = rep(c("A", "B", "C","D"),each=3)
)

# Defining the colors by group for plotting 
annotation_colors <- list(
  Treatment = c(Ctrl="cadetblue2", DPN ="deeppink3", OHT = "purple"),
  Patient = c(A="palegreen", B ="olivedrab2", C= "olivedrab3", D="olivedrab4")
)

rownames(annotation_col) = samples$sample

pheatmap(res_DPN_OHT_paired_top2heatmap_Mean, main="res_DPN_OHT_paired top 20 genes (padj)",annotation_col=annotation_col, annotation_colors=annotation_colors, cluster_cols=FALSE)
```
Repeat the visualization using the top 20 genes instead.


You could also visualize the counts of a specific gene grouped by treatment. In this case we are visualizing the gene with smallest ``padj``:

```r
d<-plotCounts (dsp, gene=which.min(res_DPN_OHT_paired$padj), intgroup=c("treatment","patient"), returnData=TRUE)
ggplot(d, aes(x=treatment, y=count, color=patient, shape=treatment)) +
  ggtitle(rownames(res_DPN_OHT_paired[which.min(res_DPN_OHT_paired$padj),])) +
  geom_point(position=position_jitter(w=0.1,h=0)) + 
  scale_y_log10(breaks=c(25,100,400))
```



Remember that you can save these results for processing outside R:

```r
write.table(res_DPN_OHT_paired, file="res_DPN_OHT_paired.txt", col.names=TRUE, row.names=TRUE, sep="\t", quote=FALSE, na="NA")
```

## Functional analysis


***
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)


***
_Developed by Sanna Abrahamsson and Katarina Truvé, 2018_
_Modified by Marcela Davila, 2019._
_Modified by Sanna Abrahamsson and Marcela Dávila, 2021_
