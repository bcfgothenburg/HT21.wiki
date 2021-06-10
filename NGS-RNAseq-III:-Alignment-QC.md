_Course: HT21 Analysis of next generation sequencing data (SC00204)_
<hr>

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

***
### Next: [RNAseq-IV:-Investigating the BAM file (Optional)](https://github.com/bcfgothenburg/HT21/wiki/NGS-RNAseq-IV:BAM-Optional)

### Previous: [RNAseq I: Intro](https://github.com/bcfgothenburg/HT21/wiki/NGS-RNAseq-I:-Intro)

### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Sanna Abrahamsson, 2018. Modified by Marcela Davila, 2021_

