_Course: HT21 Next Generation Sequencing Analysis with clinical applications (NG01CF)_
<hr>

The aim of this practical is to introduce you to a general worflow to identify disease causing mutations from DNA sequencing data. To be able to work within the allocated time, you will be processing just a portion of the real dataset to illustrate the overall workflow.

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/mutation.PNG" width="60%"></p>

***
# The Data

You will be working with data from two siblings with Papillion-Lefèvre Syndrome (PLS). PLS is a very rare disorder of autosomal recessive inheritance distinguished by palmar plantar hyperkeratosis and early onset of periodontitis affecting the dentition.

The data has been kindly provided by [Johan Bylund](https://www.gu.se/en/about/find-staff/johanbylund), Professor at the Institute of Odontology at  University of Gothenburg.


* Download these files from Canvas:
    * Sibling one (Sample_A.zip): 
        * ``A_R1.fastq.gz`` and ``A_R2.fastq.gz``
        * ``Sample_A.raw.html``
        * ``aligned_A.html``

    * Sibling two (Sample_B.zip): 
        * ``B_R1.fastq.gz`` and ``B_R2.fastq.gz``
        * ``Sample_B.raw.html``
        * ``aligned_B.html``


# Sequencing data processing

For this part, you will be using [Galaxy](https://galaxyproject.eu/).

* Log in into your account 
* Create a history called ``SNP practical``. You do this in the right ``History panel``.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_1.png)

</details><br>
-->

**Select one of the siblings to work with.**

## Upload your data

* Click on ``Upload Data`` on the left menu
* The ``Download from web or upload from disk`` window will open
* Click on ``Choose local files``
* Select both of your **Fastq** files (``[AB]_R1.fastq.gz`` and ``[AB]_R2.fastq.gz``)
* Click on ``Start``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_2.png)

</details><br>
-->

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_3.png)

</details><br>
-->

Wait until the data has been uploaded


You will see that both of your jobs were added on the ``History panel`` to your right

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_4.png)

</details><br>
-->



>Q1. What format was it assigned by Galaxy to our files? How big are the files?<br>
Hint: In the ``History`` panel click on the name of the job to display more information. 



<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
fatqsanger.gz 

A_R1 54.6 MB
A_R2 58.0 MB
B_R1 47.6 MB
B_R2 50.7 MB
```

![](masters_dna_5.png)

</details><br>
-->


* Click on the ``eye icon``

You will see part of the data file (since it is quite big). This is useful to control that your data is in the correct format.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_6.png)

</details><br>
-->

## Quality check with FastQC

The first thing to do when you receive data is to check its quality. [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a program that generates general statistics from high throughput data (and pipelines).

* Search for ``FastQC`` in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

   * **Short read data from your current history** --> ``[AB]_R1.fastq.gz``
   * Click **Execute**
   
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_7.png)

</details><br>
-->

Repeat the same procedure but now selecting ``[AB]_R2.fastq.gz``


You will see how the jobs are queued and run in the ``History panel``.

There are 2 results:

1. One labeled as **Webpage**: ``FastQC on data X: Webpage`` 

   * Click on the ``eye icon`` <br>
     The ``html`` report of ``FastQC`` will be displayed. 
          
   * Inspect the different statistics from both files
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_8.png)

</details><br>
-->
>Q2. What can you conclude from these graphs? <br>
Focus on ``Basic Statistics``, ``Per base sequence quality``, ``Per sequence quality scores``, ``Per base sequence content``, ``Sequence Length Distribution``, ``Sequende Duplication Levels`` and ``Adapter Content``

<!--

```{console}
722724 - Sample B
830453 - Sample A
typical DNA sequencing
It seems it has been already trimmed some how since there are different read lenghts 
R2 tends to have polyGs due to low quality or problems with the sequencer, as long as it is not a huge % it is ok
```
-->
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_9a.png)
![](masters_dna_9b.png)
![](masters_dna_9c.png)

</details><br>
-->
     
     
     
2. The other file is labeld as **RawData**: ``FastQC on data X: RawData``

   * This contains the data to make the plots in the ``html`` report
   * Click on the ``eye icon`` to have a look
   
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_10.png)

</details><br>
-->
   
## Quality trimming with TrimGalore!

There are a lot of tools that can help us to trim our data based on quality, either by removing the low quality ends, possible adapters left, etc. [TrimGalore!](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/)
offers both quality and adapter trimming as well as quality control.

* Search for ``Trim  Galore!`` in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

   * **Is this library paired- or single-end?** --> ``Paired-end``
   * **Reads in FASTQ format** --> ``[AB]_R1.fastq.gz``
   * **Reads in FASTQ format** --> ``[AB]_R2.fastq.gz``
   * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_11.png)

</details><br>
-->

>Q3. Why did we select a ``paired-end`` library?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
because we sequenced the 2 ends of the DNA fragments
```
</details><br>
-->

>Q4. What are the thresholds used for filtering? <br>
Hint: click on the tool again and under ``Trim Galore! advanced settings`` display the **Full parameter list**


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Trim low-quality ends from reads in addition to adapter removal (Enter phred quality score threshold): 20
Overlap with adapter sequence required to trim a sequence: 1
Maximum allowed error rate: 0.1
Discard reads that became shorter than length N: 20
```
![](masters_dna_12.png)


</details><br>
-->



>Q5. What kind of output do you get from ``TrimGalore!``? <br>
Hint: click on the job or on the ``eye icon``.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
A fastq file

54.2 MB and 57.4 MB for Sample A 
47.3 MB and 50.3 MB for Sample B

less data since we removed bad quality sequences
```
![](masters_dna_13.png)


</details><br>
-->

Now, let's compare statistics from before and after the filtering step:

* Run ``FastQC`` on the 2 filtered files (``Trim Galore! on data X and data X: trimmed reads pair 1`` and ``Trim Galore! on data X and data X: trimmed reads pair 2``)
* Inspect the ``html`` reports

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_14.png)

</details><br>
-->



>Q6. What differences do you see between the raw files and the filtered ones?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Just less data, not a real cange in quality 
since we already had a good dataset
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
  * **FastQC outuput** --> Select the 4 jobs annotated as ``FastQC on data X: RawData`` (Two for the raw data, R1 and R2 and two for the filtered data with Trim Galore!, also for R1 and R2)
  * **Report title** --> ``Raw and filtered fastq``
  * **Custom comment** --> ``Raw and filtered fastq``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_15.png)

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

![](masters_dna_16.png)

</details><br>
-->


2. And the other labeled as **Stats**: ``MultiQC on data X, data X, and others: Stats``

   * This contains the data to make the plots in the ``html`` report

_**Let's now investigate the entire sequencing data for your sample**_. In the exercises above we just investigated a small portion of the entire dataset. Now the data that we have covers the entire genome (WGS) and several lanes were used to get a good coverage. The lane number is specified in the name of the sample: L003, indicates that the data was sequenced in lane3. It is quicker to process smaller files at the same time (parallel computing) than one large file. 

   * Open either ``Sample_A_raw.html``  or ``Sample_B_raw.html``, depending on the sample you are analyzing. *Don't forget to discuss with your partner about his/her sample*

>Q7. How many lanes were used to generate our sequencing data?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
4 lanes
```

![](masters_dna_17.png)

</details><br>
-->

>Q8. Aproximately, how many reads in total do you have for your sample?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
433M - A 
504M - B
```

</details><br>
-->

>Q9. How long are the reads?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
150 bp
```

![](masters_dna_18.png)

</details><br>
-->

>Q10. What is the depth of the sequencing data for your human genome?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
150*2*433M / 3000M = 43.3 for sample  A
150*2*504M / 3000M = 50.4 for sample  B

```
</details><br>
-->

>Q11. Looking at the ``Per Sequence Quality Scores``, there are some reads with really low scores (less than 20), what would you do with this reads?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
remove them, from both files

```
![](masters_dna_19.png)

</details><br>
-->


>Q12. Looking at the ``Per Base Sequence content``, is this a typical curve for DNA sequencing? if not, what is the curve suggesting?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
it is a typical curve 
```
![](masters_dna_20.png)

</details><br>
-->

>Q13. Looking at the ``Sequence duplication levels``, are there any samples that fail the stablished thresholds? If there are, what would be your approach to treat the non-passing samples?


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
All pass, the amount of duplicated reads is minimum, nothing to do at this stage
```
![](masters_dna_21.png)

</details><br>
-->


## Mapping with BWA

Here we will use [BWA](http://bio-bwa.sourceforge.net/), an aligner based on the Burrows-Wheeler transform that has been optimized for 
aligning short reads. ``BWA mem`` is one of the algorithms that can be used.


* Search for ``Map with BWA-MEM`` in the ``Tools panel`` 
* Click on the tool
* Set the following parameters as indicated:

   * **Will you select a reference genome from your history or use a built-in index?** --> ``Use a built-in genome index``
   * **Using reference genome** --> ``Human Dec. 2013 (GRCh38/hg38)``
   * **Single or Paired-end reads** --> ``Paired``
   * **Select first set of reads** --> ``Trim Galore! on data X and data X: trimmed read pair 1``
   * **Select second set of reads** --> ``Trim Galore! on data X and data X: trimmed read pair 2``
 <!--  * **Select reference genome** -- ``Human Dec. 2013 (GRCh38/hg38) (hg38)``-->
   * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_22.png)

</details><br>
-->

     
>Q14. What is the ouput from BWA?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
the main output is an alignment file, either in SAM or BAM format
```

![](masters_dna_23.png)

</details><br>
-->


You will get 1 output file: ``Map with BWA-MEM on data X: (mapped reads in BAM format)``

   * Clik on the ``eye icon``<br>
     You will see the alignment data, or at least part of it. <br>
     
     * The first part starts with an ``@`` and it is part of the **header**

     * The second part is the detailed information of how each read is mapped to the gneome
    
    
>Q15. In the header, you can see the chromosomes used as reference for the mapping.Which chromosomes are included?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Canonical: 1-22, X, Y and M 
plus non-canonical (pieces of unplaced contigs)
```
![](masters_dna_24.png)

</details><br>
-->


>Q16. Find the header line starting with ``@PG``, what kind of information it stores?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
PG stands for program, and here you can see the specifics on how the data was mapped 

@PG ID:bwa 
    PN:bwa 
    VN:0.7.17-r1188 
    CL:bwa mem -t 8 -v 1 
       /data/db/data_managers/hg38/bwa_mem_index/hg38/hg38.fa  
       /data/dnb03/galaxy_db/files/a/6/5/dataset_a650bc6b-627a-4edc-9ff6-774c45ebf72a.dat  
       /data/dnb03/galaxy_db/files/f/9/c/dataset_f9ca03a7-9ec5-4575-9c9b-80b5f8aaaa5e.dat
```

</details><br>
-->



## Statistics with samtools

Since it is difficult to visualize this data, let's create first some statistics.

* Search for ``Samtools flagstat``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **BAM File to report statistics of?** --> ``Map with BWA-MEM on data X: (mapped reads in BAM format)``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_25.png)

</details><br>
-->


You will get 1 output file: ``Samtools flagstat on data X``

   * Clik on the ``eye icon``

>Q17. How many reads were used in the mapping?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
1 663 453  sampleA 
1 448 703  sampleB
```
![](masters_dna_26.png)

</details><br>
-->


>Q18. How many of these were successfully mapped?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
99.84%  sampleA
99.85%  sampleB
```

</details><br>
-->



* Search for ``Samtools idxstats``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **BAM file** --> ``Map with BWA-MEM on data X: (mapped reads in BAM format)``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_27.png)

</details><br>
-->


You will get 1 output file: ``Samtools idxstats on data X``

   * Clik on the ``eye icon``
   
     * First column: chromosome
     * Second column: chromosome length
     * Third column: amount of reads mapped to that chromosome

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_28.png)

</details><br>
-->


>Q19. Just by eye, where do our sequencing data map the most?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
chr11 with 1 624 476 SampleA
chr11 with 1 414 610 SampleB
```

</details><br>
-->

Once again, let's use ``MultiQC`` to gather all these statistics:


* Search for ``MultiQC`` in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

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

![](masters_dna_29.png)

</details><br>
-->


Inspect the ``MultiQC`` report briefly. You will see graphical representations of the text files you just inspected.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_30.png)

</details><br>
-->

_**Now, let's investigate the complete sequencing data**_. In the exercises above, as you noted we just investigated chr11.

* Open either ``aligned_A.html`` or ``aligned_B.html``, depending on the sample you are analyzing.


>Q20. Looking at the ``XY counts``, can you determine if your sample is from a females or a male? *Don't forget to discuss with your partner about his/her sample*

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
A male? 
B female? 
```
![](masters_dna_31.png)

</details><br>
-->

>Q21. Looking at the ``Mapped reads per contig``, which chromosome has more reads? Does this mean that this chromosome has more coverage than the others?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
 chr2 has more reads

 this doesn''t mean that chr2 has more coverage than the others
 we need to take into acount the length of the chr
```
 
![](masters_dna_32.png)

</details><br>
-->

## Alignment visualization with IGV

We can also visualize the alignment files (BAM) and the Integrative Genome Viewer ([IGV](https://software.broadinstitute.org/software/igv/)) is a commonly used tool for this. Although you can display the BAM files in Galaxy, we will download the files so you can work with them locally in your computer.
    
* Display the information of the ``Map with BWA-MEM on data X: (mapped reads in BAM format)``
* Click on the ``Download icon``
* Save both ``dataset`` and  ``bam_index`` to your computer

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_33.png)

</details><br>
-->
   
* Open ``IGV`` in your computer

   * Check ``Human (hg38)`` is loaded as reference genome 
   * Load the **bam** file you just downloaded 
   * ``File`` --> ``Load from file`` --> navigate to where you saved your BAM file and select it

 <!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_34.png)

</details><br>
-->
   
At this point, no data is visible, so let''s add a coverage plot, In IGV:

   * Go to `Tools` --> `Run igvtools`
   * Command --> ``Count``
   * Input File --> Select your bam file
   * Click on ``Run``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_35.png)

</details><br>
-->
   
Once it is done, close the window


  * Load the recently created file, it has the same name as your input file with extension ``tdf``
  
Now you can see where you have data:

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_36.png)

</details><br>
-->
  
Zoom in to ``chr11``.


>Q22. Which region in our sample has been sequenced?
  
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
80-90 Mb
```
![](masters_dna_37.png)

</details><br>
-->


>Q23. Take a snapshot of a region where you can identify a single nucleotide substitution, a deletion and an insertion


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_38.png)

</details><br>
-->

# Variant calling

## Remove duplicates with RmDup

When dealing with variant calling, an important step is to identify possible PCR duplicates, 
this to remove any bias when we are doing the actual calling. 

* Search for ``RmDup remove PCR duplicates``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **BAM File** --> ``Map with BWA-MEM on data X: (mapped reads in BAM format)``
  * **Is this paired-end or single end data** --> ``BAM is paired-end``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_39.png)

</details><br>
-->

You will get 1 output file: ``RmDup on data X``

   * Click on the ``eye icon``<br>
     You will see the alignment data, or at least part of it. <br>
     
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_40.png)

</details><br>
-->


To check what was modified in the BAM file, generate the **flagstat** report of this newly alignment file:

* Search for ``Samtools flagstat``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **BAM File to report statistics of?** --> ``RmDup on data X``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_41.png)

</details><br>
-->

Once it finished:

   * Clik on the ``eye icon``

>Q24. What is the difference between this report and the one you ran using the raw BAM file? What does this difference mean mean?   

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Less reads because we are removing reads with the same mapping coordinates 

1 554 941 samplA
1 359 700 sampleB
```
![](masters_dna_42.png)

</details><br>
-->

<!-- -->

## Realignment with BamLeftAlign

When calling indels, it is important to homogenize the positional distribution of insertions and deletions in the input by using left realignment. Left realignment will place all indels in homopolymer and microsatellite repeats at the same position, provided that doing so does not introduce mismatches between the read and reference other than the indel. 


* Search for ``BamLeftAlign``  in the ``Tools panel``
* Click on the tool
* Set the following parameters as indicated:

  * **Choose the source for the reference genome** --> ``Locally cached``
  * **Select alignment file in BAM format** --> ``RmDup on data X``
  * **Using reference genome** --> ``Human Dec. 2013 (GRCh38/hg38) (hg38)``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_43.png)

</details><br>
-->


You will get 1 output file: ``BamLeftAlign on data X``

   * Click on the ``eye icon``<br>
     You will see the alignment data, or at least part of it. <br>
     
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_45.png)

</details><br>
-->


## Variant calling with FreeBayes

[FreeBayes](https://github.com/freebayes/freebayes) is a Bayesian genetic variant detector designed to find small polymorphisms, specifically SNPs (single-nucleotide polymorphisms), indels (insertions and deletions), MNPs (multi-nucleotide polymorphisms), and complex events (composite insertion and substitution events) smaller than the length of a short-read sequencing alignment.

* Search for ``FreeBayes `` in the ``Tools panel``
* Click on the tool
* Make sure it is the ``Galaxy Version 1.3.1``
  * Click on ``Versions`` button and select **Switch to 1.3.1**
* Set the following parameters as indicated:

  * **Choose the source for the reference genome** --> ``Locally cached``
  * **Run in batch mode?** --> ``Run individually``
  * **BAM dataset** --> ``BamLefAlign on data X (alignments)``
  * **Using reference genome** --> ``Human Dec. 2013 (GRCh38/hg38) (hg38)``
  * **Read coverage** --> ``Specify coverage options``
      * **Require at least this coverage to process a site** --> 10
  * **Choose parameter selection level** --> ``Simple diploid calling with filtering and coverage``
  * Click **Execute**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_44.png)

</details><br>
-->

You will get 1 output file: ``FreBayes on data x (variants)``

   * Click on the ``eye icon``<br>
     You will see the variant data, or at least part of it. <br>
     
     * The first part starts with an ``#`` and it is part of the **header**
     * The second part is the detailed information of each one of the variants found
    

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_46a.png)
<hr>
![](masters_dna_46b.png)

</details><br>
-->


>Q25. Within the header, what does DP, GT and AF stand for?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
DP = depth
GT = genotype 
AF = allele frequency
```
![](masters_dna_47.png)

</details><br>
-->


>Q26. What does a 1/0 and 1/1 genotype mean?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
ref/alt => heterozygous 
alt/alt => homozygous alternate
```
</details><br>
-->


## Variant visualization in IGV

We can also visualize the variant files (VCF) using IGV. Although you can display the BAM files in Galaxy, we will download the files so you can work with them locally in your computer.
    
* Display the information of the ``FreeBayes on data X (variants)``
* Click on the ``Download icon``
* Save the VCF file in your computer
     * The name of the file will look like: ``GalaxyXX-[FreeBayes_on_data_XX_(variants)].vcf``
       Rename it to ``SampleA.vcf`` or ``SampleB.vcf`` depending on the file you are downloading.     

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_dna_48.png)

</details><br>
-->

* Go back to your ``IGV`` window (or open a new session if you don't have it available, load also the correpsonding BAM file):

   * Load the **vcf** file you just downloaded 
   * ``File`` --> ``Load from file`` --> navigate to where you saved your VCF file and select it

Zoom in to ``chr11:86,006,150-86,052,733``.

>Q27. Take a snapshot and annotate these variant genotypes: Heterozygous, Homozygous and Reference


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Dark blue = heterozygous
Cyan = homozygous 
Grey = reference

Filtered entries are transparent
```
![](masters_dna_49.png)

</details><br>
-->




# SNP variant analysis

## Variant annotation with VEP

Now we need to annotate our variants in terms of genomic context, aminoacid change and effect, previous mutation knowledge, etc. so we can evaluate and filter mutations that are irrelevant. For this we will use [VEP website](https://useast.ensembl.org/info/docs/tools/vep/index.html), an online tool that determines the effect of variants (SNPs, insertions, deletions, CNVs or structural variants) on genes, transcripts, and protein sequence, as well as regulatory regions, among other types of annotation.

**Download the other sibling VCF file from CANVAS, so you have both ``SampleA.vcf`` and ``SampleB.vcf``**

* Go to the [VEP website](https://useast.ensembl.org/info/docs/tools/vep/index.html)
* Click on ``Launch Ve!P``
<!--* Click on ``New job``--->
* Set the following parameters as indicated:

  * **Species** --> ``GRCh38.p13``
  * **Name for this job (optiona)** --> ``SampleA``
  * **Input data** --> Upload file --> ``SampleA.vcf`` 
  * **Transcript database to use:** --> ``RefSeq transcripts``
  * Click **Run**

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_50.png)

</details><br>
-->



Repeat the same procedure with ``SampleB``.


Once the annotations are done, click on ``View results``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_dna_51.png)

</details><br>
-->

>Q28. How many variants were processed for each sample?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
12027 sampleA
11800 sampleB
```
![](masters_dna_52.png)
<hr>
![](masters_dna_53.png)

</details><br>
-->

>Q29. Where are most of the variants located within the genome for each sample? Hint: Look under ``Consequences (all)``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
introns
```

</details><br>
-->

>Q30. Which type of ``coding consequences`` are more common in each sample? Explain what do they entitle?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
synonymous => nt change without aa change

missense => nt change with aa change
```

</details><br>
-->


You could do some filtering within in VEP however, it will be quicker if we download the files and work with them locally.

* Under the ``Download`` box
     * Click on ``TXT``
     * Save the files with the corresponding sample name.
     
     
## Variant filtering using R     


The following code will help you to filter the variants. 

In most of the cases, you should `copy/paste` the code. There will be some instances where you will be asked to decide on a value/threshold/color and this will be highlighted in **bold** within the instructions and in ``CAPS`` within the code. 

You are not expected to understand all the code, however you are more than welcome to ask!. **Learning R takes a lot of practice!**

     
Start ``R`` in your local computer.     
     
     
Select your working directory (where you saved the annotated files):
  ``Session -> Set Working Directory -> Choose directory``
  

  
Let's load the packages we will be using. Remember that ``packages`` bundle together code, data, documentation, and tests, and is easy to share with others. They are an excellent way to reuse code, specially because the chances that someone has already solved a problem that you’re working on are big and you don't need to start from scratch:

```r
# Install them first if you don't have them already
# install.packages("tidyverse")
# install.packages("ggvenn") 


# Load required packages
library(tidyverse) # data manipulation
library(ggvenn) # Venn diagram
```


Now we need to read the data in R. <font color="SteelBlue"> In the code below, replace the text with your annotated file names. Make sure the name is within double quotes</font>:

```r
# Read in data
A <- read_table("WRITE_THE_NAME_OF_YOUR_SampleA_FILE")
B <- read_table("WRITE_THE_NAME_OF_YOUR_SampleB_FILE")

# Inspect the data
colnames(A)
knitr::kable(head(A), caption = "Sample A")
```
     

<!--
```{r, echo=FALSE}
# Read in data
A <- read_table("SampleA_aUaYGmGJov17rFmQ.txt")
B <- read_table("SampleB_pWKLMpLg7CqPlITz.txt")

colnames(A)
```

```{console}
Table: Sample A

|#Uploaded_variation |Location             |Allele                                    |Consequence                                  |IMPACT   |SYMBOL    |Gene   |Feature_type |Feature     |BIOTYPE                |EXON |INTRON |HGVSc |HGVSp |cDNA_position |CDS_position |Protein_position |Amino_acids |Codons |Existing_variation |DISTANCE |STRAND |FLAGS |SYMBOL_SOURCE |HGNC_ID |MANE_SELECT |MANE_PLUS_CLINICAL |TSL |APPRIS |REFSEQ_MATCH |REFSEQ_OFFSET |GIVEN_REF |USED_REF |BAM_EDIT |SIFT |PolyPhen |AF     |CLIN_SIG |SOMATIC |PHENO |PUBMED |MOTIF_NAME |MOTIF_POS |HIGH_INF_POS |MOTIF_SCORE_CHANGE |TRANSCRIPTION_FACTORS |
|:-------------------|:--------------------|:-----------------------------------------|:--------------------------------------------|:--------|:---------|:------|:------------|:-----------|:----------------------|:----|:------|:-----|:-----|:-------------|:------------|:----------------|:-----------|:------|:------------------|:--------|:------|:-----|:-------------|:-------|:-----------|:------------------|:---|:------|:------------|:-------------|:---------|:--------|:--------|:----|:--------|:------|:--------|:-------|:-----|:------|:----------|:---------|:------------|:------------------|:---------------------|
|.                   |11:49359646-49359646 |A                                         |intergenic_variant                           |MODIFIER |-         |-      |-            |-           |-                      |-    |-      |-     |-     |-             |-            |-                |-           |-      |rs7929980          |-        |-      |-     |-             |-       |-           |-                  |-   |-      |-            |-             |-         |-        |-        |-    |-        |-      |-        |-       |-     |-      |-          |-         |-            |-                  |-                     |
|.                   |11:49359664-49359664 |C                                         |intergenic_variant                           |MODIFIER |-         |-      |-            |-           |-                      |-    |-      |-     |-     |-             |-            |-                |-           |-      |rs73475109         |-        |-      |-     |-             |-       |-           |-                  |-   |-      |-            |-             |-         |-        |-        |-    |-        |-      |-        |-       |-     |-      |-          |-         |-            |-                  |-                     |
|.                   |11:49737518-49737518 |G                                         |intron_variant,non_coding_transcript_variant |MODIFIER |LOC440040 |440040 |Transcript   |NR_027044.1 |transcribed_pseudogene |-    |2/6    |-     |-     |-             |-            |-                |-           |-      |rs77352298         |-        |1      |-     |EntrezGene    |-       |-           |-                  |-   |-      |-            |-             |A         |A        |OK       |-    |-        |-      |-        |-       |-     |-      |-          |-         |-            |-                  |-                     |
|.                   |11:80291755-80291792 |ATCTATCTATCTATCTATCTATCTATCTATCTATCTATCTA |intergenic_variant                           |MODIFIER |-         |-      |-            |-           |-                      |-    |-      |-     |-     |-             |-            |-                |-           |-      |rs63220460         |-        |-      |-     |-             |-       |-           |-                  |-   |-      |-            |-             |-         |-        |-        |-    |-        |-      |-        |-       |-     |-      |-          |-         |-            |-                  |-                     |
|.                   |11:80292380-80292380 |T                                         |intergenic_variant                           |MODIFIER |-         |-      |-            |-           |-                      |-    |-      |-     |-     |-             |-            |-                |-           |-      |rs17364751         |-        |-      |-     |-             |-       |-           |-                  |-   |-      |-            |-             |-         |-        |-        |-    |-        |0.0443 |-        |-       |-     |-      |-          |-         |-            |-                  |-                     |
|.                   |11:80292484-80292484 |T                                         |intergenic_variant                           |MODIFIER |-         |-      |-            |-           |-                      |-    |-      |-     |-     |-             |-            |-                |-           |-      |rs17298955         |-        |-      |-     |-             |-       |-           |-                  |-   |-      |-            |-             |-         |-        |-        |-    |-        |0.0635 |-        |-       |-     |-      |-          |-         |-            |-                  |-                     |
```
-->

## Summarizing data 

It is important to have an overview of the entire dataset, so summary statistics and graphs are quite helpful to scan our data. We will look at:

1. Amount of mutations per sample
2. Amount of mutations per chromosome per sample
3. Distribution of mutations based on their annotated consequences
4. Distribution of mutations based on selected consequences
5. Distribution of mutations based on functional effects

### 1. Amount of mutations per sample

```r
# How many mutations per sample
A %>% 
  distinct(Location, Allele, .keep_all = TRUE) %>% 
  nrow

B %>% 
  distinct(Location, Allele, .keep_all = TRUE) %>% 
  nrow
```

### 2. Amount of mutations per chromosome per sample


```r
# How many mutations per chromosome per sample
A %>% 
  mutate(CHROM = str_replace(Location, ":.+", "")) %>% 
  group_by(CHROM) %>% 
  distinct(Location, Allele) %>% 
  summarise(N_mutations=n())

B %>% 
  mutate(CHROM = str_replace(Location, ":.+", "")) %>% 
  group_by(CHROM) %>% 
  distinct(Location, Allele) %>% 
  summarise(N_mutations=n())
```

>Q31. Which chromosome has more mutations in each sample? Was this expected?
<!--

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
chr11 has more SNPs, it is expected since our data is mostly only form chr11
```

</details><br>
-->

### 3. Distribution of mutations based on their annotated consequences

```r
A_tmp <- A %>% select(Consequence) %>% mutate(Sample = "A"); head(A_tmp)
B_tmp <- B %>% select(Consequence) %>% mutate(Sample = "B"); head(B_tmp)

# Barplot
bind_rows(A_tmp, B_tmp) %>% 
          ggplot(aes(x=Consequence, fill=Sample)) + 
          geom_bar(stat="count", position="dodge") +
          theme_classic() +
          theme(axis.text.x = element_text(angle = 45, vjust = 0.9, hjust=1))
```


### 4. Distribution of mutations based on selected consequences

Sometimes we need to show partial results, showing all the results is not always the best, specially when the data does not add any value.

To list the different ``Consequences`` values run:

```r
unique(A$Consequence)
```

>Q32. Which consequences would you select to create a simplified overview? [Here](http://www.ensembl.org/info/genome/variation/prediction/predicted_data.html) is a reminder of what each consequence means.

<!--

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
* intronic_variant: this is interesting because the data is exome, this of course may look different if we load the complete datasets
* intron_variant,non_coding_transcript_variant: overlaping ncRNAs are always interesting
* synonymous_variant: even if they do not make any damage (hopefully) is good to have an idea of how mutated are the coding regions
* missense_variant: most important
* regulatory and upstream_variants: may affect the level of transcription of a gene

This will of course depend on what you want to show!
```

</details><br>
-->

For our example, let's display only the ``synonymous_variant``, ``missense_variant``, ``protein_altering_variant`` and  ``regulatory_region_variant``. **In the code below, add these consequences. Remember to add the term within double quotes**: 

```r

bind_rows(A_tmp, B_tmp) %>% 
  filter(Consequence %in% c("ADD_CONSEQUENCE_TERM", "ADD_CONSEQUENCE_TERM", "ADD_CONSEQUENCE_TERM", "ADD_CONSEQUENCE_TERM")) %>% 
  ggplot(aes(x=Consequence, fill=Sample)) + 
  geom_bar(stat="count", position="dodge") +
  theme_classic() +
  theme(axis.text.x = element_text(angle = 45, vjust = 0.9, hjust=1))

```
<!--

```{r, echo=FALSE}

bind_rows(A_tmp, B_tmp) %>% 
  filter(Consequence %in% c("synonymous_variant", "missense_variant", "protein_altering_variant",  "regulatory_region_variant")) %>% 
  ggplot(aes(x=Consequence, fill=Sample)) + 
  geom_bar(stat="count", position="dodge") +
  theme_classic() +
  theme(axis.text.x = element_text(angle = 45, vjust = 0.9, hjust=1))

```
-->


### 5. Distribution of mutations based on functional effects

Let's look at the ``SIFT`` score distribution. Remember that SIFT predicts whether an amino acid substitution is likely to affect protein function based on sequence homology and the physico-chemical similarity between the alternate amino acids. 

```r
A_tmp <- A %>% select(SIFT) %>% mutate(Sample = "A"); head(A_tmp)
B_tmp <- B %>% select(SIFT) %>% mutate(Sample = "B"); head(B_tmp)

# Barplot
bind_rows(A_tmp, B_tmp) %>% 
          ggplot(aes(x=SIFT, fill=Sample)) + 
          geom_bar(stat="count", position="dodge") +
          theme_classic() +
          theme(axis.text.x = element_text(angle = 45, vjust = 0.9, hjust=1))
```

>Q33. At first sight, what can you conclude form this plot?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
It seems as if no mutation has been annotated in terms of functional effects
```
</details><br>
-->
Display the counts for the different functional effects:

```r
knitr::kable(table(A_tmp), caption="Functional effect for Sample A")
knitr::kable(table(B_tmp), caption="Functional effect for Sample B")
```

>Q34. Was your previous conclusion valid?

<!--

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
The annotated SNPs are few in comparison to the unannotated ones
that is why we can not see them in the plot. Be careful and always
inspect your data from different angles
```
</details><br>
-->

**A quick note on annotation tools**

As we have discussed, there are a lot of algorithms and software for one task. In Bioinformatics, we need to set some initial assumptions to analyze the data and therefor, different tools give different results. Specially because these are predictions.

To exemplify this, compare the scores from ``SIFT`` and ``Polyphen-2``:

```r
A %>% 
  mutate(SIFT_num = parse_number(SIFT),
         PolyPhen_num = parse_number(PolyPhen)) %>% 
  ggplot(aes(x=SIFT_num, y=PolyPhen_num)) + 
  geom_point(alpha=0.2, size = 3) +
  scale_x_reverse()+
  annotate("text", x=0.8, y=0.2, label= "benign/tolerated") + 
  annotate("text", x=0.2, y=0.8, label= "damaging/deleterious") + 
  annotate(geom="rect", xmin=0.5, xmax=0, ymin=0, ymax=0.5, fill="#F8766D", alpha=0.2) +
  annotate(geom="rect", xmin=1, xmax=0.5, ymin=0.5, ymax=1, fill="#619CFF", alpha=0.2) +
  theme_classic() 
```

As you can see there are mutations being predicted as benign by ``SIFT`` while those same mutations are annotated as damaging by ``PolyPhen-2`` (red rectangle) and viceversa (blue rectangle). Always be critical about the results you get.

## Data filtering

Now that we have an overall look of our data, it is time to filter the mutations. A common strategy is to focus on mutations that:

* are within exons (or ``protein_coding``)
* are annotated as a ``missense_variant``
* are classified other than ´´tolerated/benign`` 

Let's do this step by step:

```r
# 1. BIOTYPE == protein_coding 
A %>% 
  filter(BIOTYPE == "protein_coding") %>% 
  distinct(Location, Allele, .keep_all = TRUE) %>% 
  nrow

B %>% 
  filter(BIOTYPE == "protein_coding") %>% 
  distinct(Location, Allele, .keep_all = TRUE) %>% 
  nrow
```

>Q35. Which percentage of mutations did you filter out?
<!--

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
A - 94.76113%
B - 94.73759%
```
</details><br>
-->

```r
# 2. CONSEQUENCE == missense_variant
A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant") %>% 
  distinct(Location, Allele) %>% 
  nrow

B %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant") %>% 
  distinct(Location, Allele) %>% 
  nrow
```

>Q36. Which percentage of mutations did you filter out from the total?
<!--

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
```{console}
A - 99.98375%
B - 99.98321%
```

</details><br>
-->
**For this filtering step, select either ``SIFT`` or ``PolyPhen`` (without quotes in the code). Remember that SIFT label is ``tolerated``, while PolyPhen uses ``benign`` (in between double quotes in the code).**


```r
# 3. SIFT != tolerated and Polyphen != benign
A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(ADD_SIFT_OR_PolyPhen, "ADD_tolerated_OR_benign")) %>% 
  distinct(Location, Allele) %>% 
  nrow

B %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(ADD_SIFT_OR_PolyPhen, "ADD_tolerated_OR_benign")) %>% 
  distinct(Location, Allele) %>% 
  nrow
```

<!--

```{r}
as <- A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(SIFT, "tolerated")) %>%  
  distinct(Location, Allele) %>% 
  nrow; head(as)

ap <- A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(PolyPhen, "benign")) %>% 
  distinct(Location, Allele) %>% 
  nrow

bs <- B %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(SIFT, "tolerated")) %>%  
  distinct(Location, Allele) %>% 
  nrow

bp <- B %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(PolyPhen, "benign")) %>% 
  distinct(Location, Allele) %>% 
  nrow

knitr::kable(data.frame(as,bs,ap,bp), caption="SIFT vs PolyPhen")
```
-->

>Q37. Why are we using the ``Location`` and ``Allele`` to differentiate between mutations? Wouldn't the ``Location`` be enough?
<!--

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
In a same location we can have different mutations

1:10-10   A > C
1:10-10   A > G

We need to include both to make sure it is the same mutation causing the effect
```
-->
</details><br>

Display the filtered information adding the name of the gene (``SYMBOL``), the aminoacid change (``Amino_acids``) and the dbSNP identifier (``Existing_variation``). **In the code below, add the column names under the ``distinct()`` function**:

```r
# 3. SIFT != tolerated and Polyphen != benign
A_filtered <- A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(ADD_SIFT_OR_PolyPhen, "ADD_tolerated_OR_benign")) %>% 
  distinct(Location, Allele, ADD_HERE_THE_COLUMN_NAMES) 

knitr::kable(A_filtered, caption = "Filtered mutations from Sample A")

B_filtered <- A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(ADD_SIFT_OR_PolyPhen, "ADD_tolerated_OR_benign")) %>% 
  distinct(Location, Allele, ADD_HERE_THE_COLUMN_NAMES) 

knitr::kable(A_filtered, caption = "Filtered mutations from Sample B")
```

<!--


```{r, echo=FALSE}
A_filtered <- A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(SIFT, "tolerated")) %>%  
  distinct(Location, Allele, SYMBOL, Amino_acids, Existing_variation) 

A_filtered_p <- A %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(PolyPhen, "benign")) %>% 
  distinct(Location, Allele, SYMBOL, Amino_acids, Existing_variation)

B_filtered <- B %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(SIFT, "tolerated")) %>%  
  distinct(Location, Allele, SYMBOL, Amino_acids, Existing_variation) 

B_filtered_p <- B %>% 
  filter(BIOTYPE == "protein_coding" & Consequence == "missense_variant" & !str_detect(PolyPhen, "benign")) %>% 
  distinct(Location, Allele, SYMBOL, Amino_acids, Existing_variation)

knitr::kable(A_filtered, caption = "SIFT filtered mutations from Sample A")

knitr::kable(A_filtered, caption = "PolyPhen filtered mutations from Sample B")

knitr::kable(A_filtered, caption = "SIFT filtered mutations from Sample A")

knitr::kable(A_filtered, caption = "PolyPhen iltered mutations from Sample B")

```
-->

## Sample comparison

Since we have two samples from two patients that suffer the same disease, we should focus on those mutations that are shared by both individuals. **In the code below, select two different colors for the venn diagram. Don't forget to add them within double quotes**:

```r
A_mutations <- A_filtered %>%  
  mutate(Mutation = paste(Location, Allele, SYMBOL, Amino_acids, Existing_variation, sep="|")) %>% 
  pull(Mutation)

B_mutations <- B_filtered %>% 
  mutate(Mutation = paste(Location, Allele, SYMBOL, Amino_acids, Existing_variation, sep="|")) %>% 
  pull(Mutation)

ggvenn(list(A=A_mutations, B=B_mutations), fill_color = c("ADD_COLOR1_HERE", "ADD_COLOR2_HERE"))

```
<!--

Filtered mutations based on ``SIFT``:

```{r, echo=FALSE}
A_mutations <- A_filtered %>%  
  mutate(Mutation = paste(Location, Allele, SYMBOL, Amino_acids, Existing_variation, sep="|")) %>% 
  pull(Mutation)

B_mutations <- B_filtered %>% 
  mutate(Mutation = paste(Location, Allele, SYMBOL, Amino_acids, Existing_variation, sep="|")) %>% 
  pull(Mutation)

ggvenn(list(A=A_mutations, B=B_mutations), fill_color = c("red", "blue"))
```

Filtered mutations based on ``PolyPhen``:

```{r, echo=FALSE}

A_mutations <- A_filtered_p %>%  
  mutate(Mutation = paste(Location, Allele, SYMBOL, Amino_acids, Existing_variation, sep="|")) %>% 
  pull(Mutation)

B_mutations <- B_filtered_p %>% 
  mutate(Mutation = paste(Location, Allele, SYMBOL, Amino_acids, Existing_variation, sep="|")) %>% 
  pull(Mutation)

ggvenn(list(A=A_mutations, B=B_mutations), fill_color = c("green", "purple"))

```
-->

To get the final candidate mutations:

```r
# Table/List of common mutations
intersect(A_mutations, B_mutations)
```

From this result, you should end up with 7 candidate genes: ``CTSC``, ``CHORDC1``, ``FOLH1B``, ``NOX4``, ``SYTL2``, ``TMEM135`` and ``TRIM49C`` with a total of 13 point mutations.

The next step would be to read about these genes and try to find a connection to the disease, in our case, to *PLS*. Once you have justified some of those genes to be causitive, then you would do some experimental validations to probe that your mutation(s) is indeed responsible for *PLS*. 


>Q38. For each gene, justify why/why not they could be a disease causing gene for **Papillion-Lefèvre Syndrome**. Hint: Browse ``Pubmed`` for some biological information.

<!--

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
CTSC 88 309 301
```
-->
</details><br>












*Well done! now you have the general workflow to identify disease causing mutations!*

***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/bcfgothenburg/HT21/wiki/Next-Generation-Sequencing-Analysis-with-clinical-applications) 
***



_Developed by Marcela Dávila, Jari Martikainen and Björn Andersson, 2021_