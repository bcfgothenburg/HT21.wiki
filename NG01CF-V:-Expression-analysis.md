_Course: HT21 Next Generation Sequencing Analysis with clinical applications (NG01CF)_
<hr>


The aim of this practical is to introduce you to a general workflow to analyze bulk RNAseq data. To be able to work within the allocated time, you will be processing just a portion of the real dataset to illustrate the overall workflow. For the interpretation of the results, you will be provided with the results of the entire dataset. This will be indicated accordingly.

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT17/blob/master/Alignment.PNG" width="60%"></p>

***



# The Data

You will be working with data from an article, where [Pierce et. al.](https://doi.org/10.1172/jci.insight.148694) compared bulk RNA sequencing from pedriatic and adult patients with COVID-19. They provided direct evidence of a more vigorous early mucosal immune response in children compared with adults, suggesting that this contributes to favorable clinical outcomes.

Their entire data is available at GEO under [GSM5251610](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSM5251610), we will be working with a subset:

* Download these files (from Canvas or Filezilla): 

   * ``SRR14267546_chr18_1.fastq.gz`` 
   * ``SRR14267546_chr18_2.fastq.gz``
   * ``covid_counts.tsv``
   * ``covid_metadata.tsv``
   * ``raw_Data.html``
   * ``aligned_Data.html``


# Sequencing data processing

For this part, you will be using [Galaxy](https://galaxyproject.eu/). 

* Log in into your account 
* Create a history called ``RNAseq practical``. You do this in the right ``History panel``.


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_1.png)
</details><br>
-->


## Upload your data

* Click on ``Upload Data`` on the left menu
* The ``Download from web or upload from disk`` window will open
* Click on ``Choose local files``
* Select both of your **Fastq** files (``SampleXX_R1.fastq`` and ``SampleXX_R2.fastq``)
* Click on ``Start``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_2.png)
</details><br>
-->


Wait until the data has been uploaded


You will see that both of your jobs were added on the ``History panel`` to your right

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_3.png)
</details><br>
-->


>Q1. What format was it assigned by Galaxy to our files? Is the format correct? _Hint: Click on the name of the job to display more information._


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
fastq
```
![](masters_rna_4.png)
</details><br>
-->



* Click on the ``eye icon``

You will see part of the data file (since it is quite big). This is useful to control that your data is in the correct format.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_5.png)
</details><br>
-->


## Quality check with FastQC

The first thing to do when you receive data is to check its quality. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics from high throughput data (and pipelines).

* Search for ``FastQC`` in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

   * **Short read data from your current history** --> ``SampleXX_chr18_1.fastq``
   * Click **Execute**
   
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_6.png)
</details><br>
-->

Repeat the same procedure but now selecting ``SampleXX_chr18_2.fastq``


You will see how the jobs are queued and run in the ``History panel``.

There are 2 results:

1. One labeled as **Webpage**: ``FastQC on data X: Webpage`` 

   * Click on the ``eye icon`` <br>
     The ``html`` report of ``FastQC`` will be displayed. 

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_7.png)
</details><br>
-->
     
     
   * Inspect the different statistics from both files

>Q2. What can you conclude from these graphs? <br>
Focus on ``Basic Statistics``, ``Per base sequence quality``, ``Per sequence quality scores``, ``Per base sequence content``, ``Sequence Length Distribution``, ``Sequende Duplication Levels`` and ``Adapter Content``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
338 483 reads

typical graphs, specially the duplication levels, since FastQC was
developed for DNA sequencing, its thresholds are not suitable
for RNA sequencing, where we expect to have high duplication levels
```
![](masters_rna_8.png)
</details><br>
-->
     
     
     
2. The other file is labeld as **RawData**: ``FastQC on data X: RawData``

   * This contains the data to make the plots in the ``html`` report
   * Click on the ``eye icon`` to have a look
   
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_9.png)
</details><br>
-->

## Quality trimming with TrimGalore!

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends, possible adapters left, etc. [TrimGalore!](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control.

* Search for ``Trim  Galore!`` in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

   * **Is this library paired- or single-end?** --> ``Paired-end``
   * **Reads in FASTQ format** --> ``SampleXX_chr18_1.fastq``
   * **Reads in FASTQ format** --> ``SampleXX_chr18_2.fastq``
   * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_10.png)
</details><br>
-->


>Q3. Why did we select a ``paired-end`` library?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Because we have R1 and R2
```
</details><br>
-->

>Q4. What are the thresholds used for filtering? <br>
Hint: click on the tool again and under ``Trim Galore! advanced settings`` display the **Full parameter list**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
phred quality score threshold = 10
Overlap with adapter sequence required to trim a sequence = 1
Maximum allowed error rate = 0.01
Discard reads that became shorter than length N = 20
```
![](masters_rna_11.png)
</details><br>
-->

>Q5. What kind of output do you get from ``TrimGalore!``? <br>
Hint: click on the job or on the ``eye icon``.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
fastq
```
![](masters_rna_12.png)
</details><br>
-->

Now, let's compare statistics from before and after the filtering step:

* Run ``FastQC`` on the 2 filtered files (``Trim Galore! on data X and data X: trimmed reads pair 1`` and ``Trim Galore! on data X and data X: trimmed reads pair 2``)
* Inspect the ``html`` reports

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_9.png)
</details><br>
-->


>Q6. What differences do you see between the raw files and the filtered ones?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Just less data around 0.1M and no more adapters at the end of the sequences
```
</details><br>
-->

## Quality check with MultiQC

When we have a lot of samples, it is convenient to merge all the reports and stats files. We can achieve this by using [MultiQC](http://multiqc.info/).

* Search for ``MultiQC``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **Which tool was used generate logs?** --> ``FastQC``
  * **Type of FastQC Output?** --> ``Raw data``
  * **FastQC outuput** --> Select the 4 jobs annotated as ``FastQC on data X: RawData``
  * **Report title** --> ``Raw and filered fastq``
  * **Custom comment** --> ``Raw and filered fastq``
  * Click **Execute**
  
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_14.png)
</details><br>
-->

There are 2 results:

1. One labeled as **Webpage**: ``MultiQC on data X, data X and others: Webpage`` 
 
   * Click on the ``eye icon``<br>
     The ``html`` report of ``MultitQC`` will be displayed. 
   * As you can see all the samples are now summarized in one single report. Handy when you need to analyze several samples

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_15.png)
</details><br>
-->

2. And the other labeled as **Stats**: ``MultiQC on data X, data X, and others: Stats``

   * This contains the data to make the plots in the ``html`` report

**Let's now investigate all the samples.** 

   * Open ``raw_Data.html``<br>
     This report contains all the samples that were sequenced in this study.
     

>Q7. How many samples were include in the study?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
21 samples
```
![](masters_rna_16.png)
</details><br>
-->


>Q8. What is the least amount of sequencing reads among all the samples? Is that enough to proceed with the analysis of the data?

<!-- -->
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
30.9 M, yes it is enough
```
</details><br>
-->

>Q9. Looking at the ``Sequence Quality Histograms``, are there any samples that fail the sequencing quality thresholds? If there are, what would be your approach to treat the non-passing samples?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
No, all are ok
however if there were some bad samples, we first would need
to filter based on quality and then assess if the data is
enough
```
![](masters_rna_17.png)
</details><br>
-->

>Q10. Looking at the ``Per Base Sequence content``, are there any samples that fail the stablished thresholds? If there are, what would be your approach to treat the non-passing samples?

<!-- -->
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
All fail, there is a bias a the beginning of the reads, which in this case is expected and shows enzymatic sonication, so there is nothing to do about it
```
![](masters_rna_18a.png)
<hr>
![](masters_rna_18b.png)

</details><br>
-->

>Q11. Looking at the ``Sequence duplication levels``, are there any samples that fail the stablished thresholds? If there are, what would be your approach to treat the non-passing samples?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
All fail, there is a high rate of duplication, but this is expected since it is RNAsequencing data, which shows how much a gene is being expressed, thus the more duplications the more expression, so there is nothing to do about it
```
![](masters_rna_19.png)
</details><br>
-->

>Q12. Looking at the ``Adapted content``, what is your overall conclusion of this graph?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{consoles}
RNAseq tends to have different sizes of cDNA fragments. This can be seen in the sequencing of the adapter since the cycles are always fixed. for instance if a cDNA fragment is 50 bp, but we are sequencing 100 cycles, 50 bp will be from the adapter. Adapter trimming is needed to remove this artifact
```
![](masters_rna_20.png)
</details><br>
-->


## Mapping with STAR

Now that we have a good quality dataset, we need to align the reads to the reference genome. There are several short read aligners that can handle the non-contiguous transcript structure of RNAseq experiments. Here we will be using [STAR](https://github.com/alexdobin/STAR).

* Search for ``RNA Star`` in the ``Tools panel`` 
* Click on the tool
* Set the following parameters as indicated:

   * **Single-end or paired-end reads** --> ``Paired-end (as individual datasets)``
   * **RNA-Seq FASTQ/FASTA file, forward reads** --> ``Trim Galore! on data 2 on data1: trimmed reads pair 1``
   * **RNA-Seq FASTQ/FASTA file, reverse reads** --> ``Trim Galore! on data 2 on data1: trimmed reads pair 2``
   * **Custom or built-in reference genome** --> ``Use a built-in index``
   * **Reference genome with or without an annotation** --> ``use genome reference without builtin gene-model``
   * **Select reference genome** --> ``Human Dec. 2013 (GRCh38/hg38) (hg38)``
   * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_21.png)
</details><br>
-->

<!--     
>Q. Why did we select pair 1 as forward reads and pair 2 as reverse reads?
-->
 
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}

```
</details><br>
-->


>Q13. What is the ouput from STAR?

<!-- -->
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
the main output is an alignment file, either in BAM format
```

![](masters_rna_22.png)
</details><br>
-->

You will get 3 output files:

1. One labeled as **log**: ``RNA STAR on data X and data X: log``

   * Clik on the ``eye icon``<br>
     This file contains all the statistics of the mapping
     
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_23.png)
</details><br>
-->


>Q14. How much time did the mapping take?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
our job started at 15:15 and ended at 15:49 = ~19 mins
our job started at 23:46 and ended at 23:54 =  ~7 mins
```
</details><br>
-->

>Q15. How many reads were mapped across the genome?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
323 264 uniquely paired and 14 723 multi-mapping
```
</details><br>
-->

>Q16. What are multi-mapping reads?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Reads that match to more than one genomic location
```
</details><br>
-->

2. The second one, labeled as **splice junctions.bed**: ``RUN STAR on data X and data X: splice junctions.bed``

   * Click on the ``eye icon``<br>
     This is a [bed file](https://en.wikipedia.org/wiki/BED_(file_format)) (tab delimited file) with information about where the splice junctions where found according to the mapped information.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_24.png)
</details><br>
-->

    
>Q17. What is a spliced junction?    

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
intron-exon boundaries in pre-RNA
```

</details><br>
-->


3. And the third file labeled as **mapped.bam**: ``RUN STAR on data X and data X: mapped.bam``

   * Clik on the ``eye icon``<br>
     You will see the alignment data, or at least part of it. <br>
     
     * The first part starts with an ``@`` and it is part of the **header**
    
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_rna_25a.png)
<hr>
![](masters_rna_25b.png)

</details><br>
-->

    
>Q18. Find the header line starting with ``@PG``, what kind of information it stores?



<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
```{console}
PG stands for program, and here you can see the specifics on how the data was mapped 

@PG ID:STAR PN:STAR VN:2.7.8a CL:STAR --runThreadN 24 
--genomeDir /cvmfs/data.galaxyproject.org/managed/rnastar/2.7.4a/hg38/hg38/dataset_fdfceb86-2b00-45f3-a3f4-63794ea8182d_files --genomeLoad NoSharedMemory 
--readFilesIn /jetstream/scratch0/main/jobs/35378686/inputs/dataset_56131426.dat /jetstream/scratch0/main/jobs/35378686/inputs/dataset_56131427.dat 
--limitBAMsortRAM 60230000000 --outSAMtype BAM SortedByCoordinate 
--outSAMattributes NH HI AS nM ch 
--outSAMunmapped Within 
--outSAMprimaryFlag OneBestScore 
--outSAMmapqUnique 60 
--outBAMsortingThreadN 24 
--outBAMsortingBinsN 50 
--outSAMattrIHstart 1 
--quantMode - 
--twopassMode None
```
</details><br>
-->

## Statistics with samtools

Since it is difficult to visualize this data, let's create first some statistics.

* Search for ``Samtools flagstat``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **BAM File to report statistics of?** --> ``RNA STAR on data X and data X: mapped.bam``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_26.png)
</details><br>
-->

You will get 1 output file: ``Samtools flagstat on data X``

   * Click on the ``eye icon``

>Q19. How many reads were used in the mapping?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
756 871 reads
```
![](masters_rna_27.png)
</details><br>
-->

>Q20. Is the percentage of mapping reads the same as you read in the log file from STAR?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
99.87% vs 95.51% + 4.35% = 99.86%
```
</details><br>
-->

>Q21. What does properly paired mean?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
R1 and R2 after mapping face each other
```
</details><br>
-->

* Search for ``Samtools idxstats``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **BAM file** --> ``RNA STAR on data X and data X: mapped.bam``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_rna_28.png)

</details><br>
-->


You will get 1 output file: ``Samtools idxstats on data X``

   * Click on the ``eye icon``
   
     * First column: chromosome
     * Second column: chromosome length
     * Third column: amount of reads mapped to that chromosome

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_rna_29.png)

</details><br>
-->


>Q22. Just by eye, where do our sequencing data map the most?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
chr18 with 707 085
```
</details><br>
-->

Once again, let's use ``MultiQC`` to gather all these statistics:


* Search for ``MultiQC``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **Which tool was used generate logs?** --> ``STAR``
  * **Type of STAR output?** --> ``Log``
  * **Samtools flagstat ouput** --> ``RNA STAR on data X and data X:log``<br><br>
  
  * Click on **Insert Results**
  * **Which tool was used generate logs?** --> ``Samtools``
  * **Type of Samtools output?** --> ``idxstats``
  * **Samtools flagstat ouput** --> ``Samtools idxstats on data X``<br><br>
  
  * Click on **Insert Results**
  * **Which tool was used generate logs?** --> ``Samtools``
  * **Type of Samtools Output?** --> ``flagstat``
  * **Samtools flagstat ouput** --> ``Samtools flagstat on data X``<br><br>

  * **Report title** --> ``Aligned data``
  * **Custom comment** --> ``Aligned data``<br><br>
  
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_rna_30.png)
</details><br>
-->


Inspect the ``MultiQC`` report briefly, you will see graphical representations of the text files you just inspected.


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_rna_31.png)
</details><br>
-->

**Now, let's investigate all the samples.** 

* Open ``aligned_Data.html``<br>
  This report contains all the samples that were sequenced in this study.

>Q23. Looking at the `General Statistics`, are there any low covered samples? If there are, what would be your approach to investigate the source of the low amount of reads mapped?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
there are 3 samples: 
  53 (baby) 42.5%
  62 (pool sample) 37.5% 
  63 (pool sample) 16.2%

We could map the reads to other organisms, or use some reads and blast them
```
![](masters_rna_32.png)
</details><br>
-->

>Q24. Looking at the ``XY counts``, can you determine how many are females and how many are males? Do they match the annotation we have from the ``covid_metadata.tsv``?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
7 (obvious) + 2 (64 and 66 with 5-8%) females
```
![](masters_rna_33.png)
</details><br>
-->

>Q25. Looking at the ``Mapped reads per contig``, do all the samples have the same coverage over the chromosomes? If not, mention some examples

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
```{console}
chr14 seems to have higher coverage in some samples than others,
the same in chr21 and MT
```
![](masters_rna_34.png)
</details><br>
-->


>Q26. Looking at the ``STAR`` summary, what do you think about the aligment of all samples? 

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
As seen before, there are 3 samples with low mapping %, and we see here that it is due to too short reads
```
![](masters_rna_35.png)
</details><br>
-->

## Alignment visualization with IGV

We can also visualize the alignment files (BAM) and the Integrative Genome Viewer ([IGV](https://software.broadinstitute.org/software/igv/)) is a commonly used tool for this. Although you can display the BAM files in Galaxy, we will download the files so you can work with them locally in your computer.
    
* Display the information of the ``RNA STAR on data X and data X: mapped.bam``
* Click on the ``Download icon``
* Save both ``dataset`` and  ``bam_index`` to your computer

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_36.png)
</details><br>
-->

* Open ``IGV`` in your computer

   * Check that ``Human (hg38)`` is loaded as reference genome
   * Load the **bam** file you just downloaded 
   * ``File`` --> ``Load from file`` --> navigate to where you saved your BAM file and select it

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_37.png)
</details><br>
-->

At this point, no data is visible, so let's add a coverage plot, In IGV:

   * Go to `Tools` --> `Run igvtools`
   * Command --> ``Count``
   * Input File --> Select your bam file
   * Click on ``Run``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_38.png)
</details><br>
-->

Once it is done, close the window

  * Load the recently created file, it has the same name as your input file with extension ``tdf``
  
Now you can see where you have data. 


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_rna_39.png)
</details><br>
-->


Go to ``chr18:12,803,067-13,030,838`` and color the alignment by ``first-of-pair strand``

>Q27. What type of library do we have: Unstranded, Stranded or Reverse stranded?



<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Reverse stranded: 
  
forward reads (pink) match a transcript
on the negative strand

reverse reads (purple) match a transcript
on the positive strand

this is the typical illumina protocol
```


![](masters_rna_40.png)
</details><br>
-->


## Gene count with featureCounts

The next step is to count the amount of reads aligned towards the genes in the reference genome so we can assess gene expression. There are multiple tools to extract the gene counts, here we will be using [featureCounts](http://subread.sourceforge.net/).

* Search for ``featureCounts``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

   * **Alignment file** --> ``RNA STAR on data _XX_ and data _XX_: mapped.bam``
   * **Specify strand information** --> ``Stranded reverse``
   * **Gene annotation file** --> ``featureCounts built-in``
   * **Select built-in genome** --> ``hg38``
   * Display the **Options for paired-end reads**
       * **Count fragments instead of reads** --> ``Enabled; fragments (or templates) will be counted instead of reads``
   * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


![](masters_rna_41.png)
</details><br>
-->


You will get 2 output files:

1. One labeled as **Counts**: ``featureCounts on data X: Counts``

   * Click on the ``eye icon``<br>
     This file contains all the genes and their corresponding counts (or expression values).<br>
     However, opening this file is not a good idea for visualization (we will do this in R)
     
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


![](masters_rna_42.png)
</details><br>
-->     
     
     
2. The second file is labeled as **Summary**: ``featureCounts on data X: Summary``

   * Click on the ``eye icon``<br>
     This file tells you how the different reads (or fragments in our case) were found according to the gene location.
  
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


![](masters_rna_43.png)
</details><br>
-->     
     
     
>Q28. What does ``Unassigned_NoFeatures`` mean?   

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Reads that do not overlap a gene, either within introns or intronic regions

```
-->
# DE analysis with DESeq

Now you will use ``DESeq2``, an R package that estimates variance-mean dependence in count data from high-throughput sequencing assays and tests for differential expression based on a model using the negative binomial distribution.

## The Data

``covid_counts.tsv`` contains the complete dataset of samples (21 in our case) covering all the annotated genes in the human genome. Each column represents a sample while each row represents a gene.


``covid_metadata.tsv`` is a metadata file. This contains information about the samples that can help us later on to investigate batch effects or confounding elements, among others.

Open ``R`` and load the following packages:

```r
library(DESeq2)
library(pheatmap)
library(knitr)
library(ggplot2)
```
## Load the data

Now let's read the counts and the metadata:

```r
# Reading the counts data 

counts<-read.table("covid_counts.tsv", sep="\t",
                   header=T, row.names=1, as.is=T)
head(counts)
```

>Q29. How many samples and genes are there in the counts data? _Hint: use ``dim(counts)`` which will give you the dimensions of the matrix_

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{r}

dim(counts)
```
</details><br>
-->  



```r
# Reading the sample information (metadata)

sampleInfo<-read.table("covid_metadata.tsv", sep="\t",
                       header=T, row.names=1, as.is=T)
sampleInfo
```

Let's create some summary graphs. **In the code below, add ``group`` where it is indicated (in lower case and without quotes)**:


```r
# group or sex distribution
# Creating a dataframe with frequencies
ADD_HERE_GROUP_OR_SEX <- data.frame(round(100*table(sampleInfo$ADD_HERE_GROUP_OR_SEX)/nrow(sampleInfo),2))   
colnames(ADD_HERE_GROUP_OR_SEX) <- c("ADD_HERE_GROUP_OR_SEX","freq")
ADD_HERE_GROUP_OR_SEX

# Plotting pie chart
ggplot(ADD_HERE_GROUP_OR_SEX, aes(x="", y=freq, fill=ADD_HERE_GROUP_OR_SEX))+
       geom_bar(stat = "identity") +
       coord_polar("y", start=0) +
       theme_void() +
       geom_text(aes(label = paste0(freq, "%")), position = position_stack(vjust=0.5)) 

```

<!--
```{r, echo=FALSE}
# group distribution 
group <- data.frame(round(100*table(sampleInfo$group)/nrow(sampleInfo),2))   
colnames(group) <- c("group","freq")
group

ggplot(group, aes(x="", y=freq, fill=group))+
  geom_bar(stat = "identity") +
  coord_polar("y", start=0) +
  theme_void() +
  geom_text(aes(label = paste0(freq, "%")), position = position_stack(vjust=0.5)) 

```
-->

**Do the same but now adding ``sex``**:

<!--
```{r, echo=FALSE}
# sex distribution 
sex <- data.frame(round(100*table(sampleInfo$sex)/nrow(sampleInfo),2))   
colnames(sex) <- c("sex","freq")
sex

ggplot(sex, aes(x="", y=freq, fill=sex))+
  geom_bar(stat = "identity") +
  coord_polar("y", start=0) +
  theme_void() +
  geom_text(aes(label = paste0(freq, "%")), position = position_stack(vjust=0.5)) 

```
-->


>Q30. What percentage of females are there in our dataset? What is the ratio between adult and pediatric samples?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{r}

table(sampleInfo$sex)/21

table(sampleInfo$group)/21

```
</details><br>
-->  


Now let's see how the ages are distributed across the groups:


```r
# age distribution
ggplot(sampleInfo, aes(x=age, fill=group)) + 
       geom_histogram( bins=10)
```


## Set up the sample information

Now we need to add the group information so we can test differences between them, and create an object that merges the counts data with the metadata:

```r
# Defining the sample grouping
condition <- data.frame(condition=sampleInfo$group)
condition

# Creating the DESeqDataSet
dds <- DESeqDataSetFromMatrix(countData=counts,
                              colData=condition, 
                              design =~condition)
dds
# Actual data
head(assay(dds))
```

## Quality check 

The next step is a quality check, we need to assess the overall similarity between the groups of samples (since we expect them to cluster based on their expression levels). 

One way is through a **PCA plot**. For this we will use the ``rlogTransformation()`` function to transform the count data to the log2scale, and then the ``plotPCA()`` function for the plotting:

```r
# Data transformation
rld <- rlogTransformation(dds)
rld

# actual data
head(assay(rld))

# Plotting PCA
plotPCA(rld)
```

Another way to evaluate how similar or different the samples are based on the overall difference on gene expression is plotting the **euclidean distances**. First we calculate the euclidean distance of the transformed data using the ``dist()`` function and then we plot the matrix with the ``pheatmap()`` function:

```r
# Calculating distance among samples
sampleDist <- dist(t(assay(rld)))
sampleDist

# Creating a matrix
sampleDistMtx <- as.matrix(sampleDist)
sampleDistMtx

# Adding colors according to the sample group
annotation_col<-data.frame(Group=condition)
rownames(sampleInfo) -> rownames(annotation_col)
annotation_col

# Defining the colors to use - SELECT THE COLORS TO BE USED
annotation_colors <- list(Group = c(adult="TYPE_YOUR_COLOR_HERE",pediatric="TYPE_YOUR_COLOR_HERE"))

# Plotting the distances
pheatmap(sampleDistMtx, cluster_rows=sampleDist, cluster_cols=sampleDist,
         main="Sample distances", fontsize_row=12, 
         annotation_col=annotation_col, annotation_colors=annotation_colors)
```

>Q31. What do you conclude from the clustering, do the PCA and the heatmap reflect eachother? Are there any sample outliers? Save the pheatmap plot.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Most of the adult samples cluster together, the PCA reflects the same
```
</details><br>
-->  


## DE analysis

As for the differential expression testing we will use the ``DESeq()`` function. This performs three steps:

* Compute a scaling factor for each sample to account for differences in read depth and complexity between samples
* Estimate the variance among samples
* Test for differences in expression among groups

```r
# DE test
dds <- DESeq(dds)
head(dds)

# Extracting the results
res <- results(dds)
head(res)
```


It is important to remember that since we are doing a lot of tests, as many tests as genes in our experiment, we need to correct our ``pvalues``. ``DESeq()`` already did this while testing for differences among our groups, so let's create a histogram of these ``adjusted pvalues`` and an ``MA-plot`` to inspect if there is any enrichment of DE genes.

```r
# Padjusted histogram - SELECT THE BREAKS AND COLORS TO USE
hist(res$padj, breaks=TYPE_A_NUMBER_HERE, 
     col="TYPE_A_COLOR_HERE", border="TYPE_A_COLOR_HERE", 
     main="child_vs_adult", xlab="padj")
```

>Q32. What does the histogram tell you?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
most of the genes are not differentially expressed, but there are some (<0.01) that are different among the groups
```
</details><br>
-->  

```r
# MA-plot
plotMA(res, main="child_vs_adult")
```

Every point in the graph is a gene. Genes that have a padj < 0.1 (default significance level threshold) will be seen in blue/red. If you see any triangles in the plot, then those genes are outside the limits of the graph. 

>Q33. Run ``plotMA()`` again, but add ``alpha=0.01`` to show only genes with a padj<0.01. Save the MAplot graph.

_Optional_: You can use ``ylim=c(LOWER_LIMIT_HERE,UPPER_LIMIT_HERE)`` to adjust the y-axis limit and be able to see all the plotted points

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{r}
# MA-plot
plotMA(res, main="child_vs_adult", alpha=0.01)

summary(res$log2FoldChange)

plotMA(res, main="child_vs_adult", alpha=0.01, ylim=c(-7,8))
```
</details><br>
-->  

## Data filtering and visualization

There are genes that have very low counts across all the samples. These can't be tested for DE so they end up with an ``NA padj``, therefore these need to be removed:

```r
# checking how many genes have 
nrow(res)

# checking how many genes have NA
sum(is.na(res$padj))

# removing the NA padj
res <- res[ ! is.na(res$padj), ]

# checking how many genes have 
nrow(res)
```

>Q34. How many genes were removed?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{r}
34111/56648
```
</details><br>
-->  


We can filter our significant genes based on the false discovery rate (FDR), we can remove results so that 1% are expected to be false positives (genes with no actual difference in expression):

```r
# Selecting significant genes - SELECT THE THRESHOLD TO USE
sig <- which(res$padj < TYPE_A_NUMBER_HERE)

# Extracting the data based on the significant genes
res_sig <- res[sig,]
res_sig

# Sorting the data based on foldchange
res_sig_sorted<-res_sig[order(res_sig$log2FoldChange),]
res_sig_sorted

# OPTIONAL: You can use replace ``log2FoldChange`` with ``padj`` and you will have your list sorted by padj
```

>Q35. How many significant genes do we have after filtering?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{r}
res_sig_sorted_padj<-res_sig[order(res_sig$padj),]
res_sig_sorted_padj
```
</details><br>
-->  


To see the top 20 most up-regulated genes:

```r
# extracting the top 20 genes based on fold change
sig_up_20 <- res_sig[ order(res_sig$log2FoldChange, decreasing=FALSE),][1:20,]

knitr::kable(sig_up_20, caption = "20 most up-regulated genes")
```

>Q36. Make a note of the genes.

To see the top 20 most down-regulated genes, run the same code replacing ``decreasing=TRUE`` with ``decreasing=FALSE``


<!--
```{r}
sig_down_20 <- res_sig[ order(res_sig$log2FoldChange, decreasing=TRUE),][1:20,]

knitr::kable(sig_down_20, caption = "20 most down-regulated genes")
```
-->

>Q37. Make a note of the genes.


Let's create a heatmap of the significantly DE genes:

```r
# Selecting the rlog-transformed counts of the DE genes
sig2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_sig),]

# Calculating the difference of the counts to the mean value
sig2heatmap_Mean <- sig2heatmap - rowMeans(sig2heatmap)

# Plotting
pheatmap(sig2heatmap_Mean, 
         main="Child vs Adult significant DE genes (padj 0.01)", 
         annotation_col=annotation_col,
         annotation_colors=annotation_colors,
         show_rownames=FALSE)
```         
         
>Q38. What do you conclude from this heatmap?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
There are genes than can differentiate between adults and children
```
</details><br>
-->  


If we focus on the top 20 most significant genes:

```r
# Selecting the top 20 genes based on adjusted pvalue
res_top <-res_sig[order(res_sig$padj),][1:20,]

# Selecting the rlog-transformed counts of the DE genes
top2heatmap <- assay(rld)[rownames(assay(rld))%in%rownames(res_top),]

# Calculating the difference of the counts to the mean value
top2heatmap_Mean <- top2heatmap - rowMeans(top2heatmap)

# Plotting
pheatmap(top2heatmap_Mean, 
         main="Child vs Adult 20 top significant DE genes (padj 0.01)",  
         annotation_col=annotation_col,
         annotation_colors=annotation_colors)
```

>Q39. Are the plotted genes in your top 20 most up/down regulated list?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
AKR1C1
AKR1C3
BATF3       up
CLCNKB      down
COL4A6
GAS1        down
HAPLN3      up
HBA1        down
HEY1
IDO1up
KDRup
LURAP1L  
MIR3142HG   up
MUC13up
SCNN1G
SH3TC2      up
SNCA
TNIP3       up
```
</details><br>
-->  

>Q40. Are there any differences between this heatmap and the one using all significant genes?

Finally save the results to a text file. This file will used later on for the the GO and pathway analyses:

```r
write.table(res, 
            file="covid_res.tsv", 
            col.names=TRUE, 
            row.names=TRUE, 
            sep="\t", 
            quote=FALSE, 
            na="NA")
```
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Besides the amount of genes, taking the top 20 may not be enough to accurately separate the groups, though one misclassification may be ok. 

It can also be distinguished a subclassification among the adults (maybe)
```
</details><br>
-->  



*Well done! now you have the general workflow to identify differentially expressed genes!*

***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/bcfgothenburg/HT21/wiki/Next-Generation-Sequencing-Analysis-with-clinical-applications)
***


_Developed by Marcela Dávila, 2021_
