_Course: HT21 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

Due to limit in time, we will be working with chr11. The control sample has already been analyzed from top to toe, 
while the patient sample was only mapped as shown below. You will be in charge of running the last steps of the analysis for the 
patient sample. 

The data was trimmed using ``trim_galore`` **(DON'T RUN!)**:

```
time $TRIMGALORE_HOME/trim_galore \
     -q 20 \
     --phred33 \
     --fastqc \
     --gzip \
     --length 20 \
     --paired \
     Fastq/AS_2.chr11.R1.fastq.gz \
     Fastq/AS_2.chr11.R2.fastq.gz  
```

>Q. How does the quality look like, before and after trimming? How many reads were trimmed for both the control and the patient sample? Have a look under the ``FastQC`` folder for the raw fastq files, and under the ``TrimGalore`` for the filtered fastq files.

Then, the trimmed data was mapped towards ``$chr11_ref`` using ``bwa-mem2`` **(DON'T RUN!)**:

```
time $BWAMEME2_HOME/bwa_mem2 \
     $chr11_ref \
     TrimGalore/AS_2.chr11.R1_val_1.fq.gz \
     TrimGalore/AS_2.chr11.R2_val_2.fq.gz | \
     $SAMTOOLS_HOME/samtools view \
     -b \
     -o Alignment/AS_2.bwa.bam \
     - &
```
Metadata was added with ``picard`` and then sorted and indexed with ``samtools`` **(DON'T RUN!)**.

```
time $SAMTOOLS_HOME/samtools sort -o Alignment/AS_2.bwa.sort.bam Alignment/AS_2.bwa.bam 

time java -jar $PICARD_HOME/picard.jar AddOrReplaceReadGroups \
   I=Alignment/AS_2.bwa.sort.bam \
   O=Alignment/AS_2.bwa.sort.fix.bam \
   SO=coordinate \
   RGID=AS_2 \
   RGLB=AS_2 \
   RGPL=Illumina \
   RGPU=AS_2 \
   RGSM=AS_2 & 

$SAMTOOLS_HOME/samtools index Alignment/AS_2.bwa.sort.fix.bam
```
>Q. What is the mapping rate in the sample? Is it really sequencing data from chr11? _Hint: Use ``$SAMTOOLS_HOME/samtools idxstats YOUR_BAM_FILE``_  

## On-target coverage

Since the data was from a targeted approach, let's inspect the on-target coverage plots. ``GATK``'s ``DepthOfCoverage`` can help us in this task, however, in the current version (4.1.8.1) the tool is still in its BETA version, so using a previous version (3.5) **(DON'T RUN!)**:

```
time java -Xmx16g -jar  /apps/bio/apps/gatk/3.5/GenomeAnalysisTK.jar -T DepthOfCoverage \
   -I AS_2.bwa.sort.fix.bam \
   -R chr11.fa \
   -o AS_2 \
   -L chr11.exon.intervals \
   --summaryCoverageThreshold 10 \
   --summaryCoverageThreshold 30 \
   --summaryCoverageThreshold 50 
```

Several files are generated, have a look at ``*.sample.summary`` files. 

>Q. What is the mean coverage per sample? Do you think it is enough sequencing?

Now, have a look a the ``*.sample_interval_summary`` files. The coverage of each targeted region (exons) is displayed at different depths (last seven columns).

>Q. For each sample, which exon (if any) is 100% covered more than 300 times? What percentage of the exons are covered at least 50 times? 
  
The ``*.sample_cumulative_coverage_proportions`` files have two rows (really long rows!). Showing the first five columns:

```
        gte_0   gte_1   gte_2   gte_3
AS_ctrl 1.00    0.96    0.94    0.93
```

We can see that the first row, indicates the coverage while the second row shows the aggregated proportion of the regions with >= of the corresponding coverage. In other words, ``gte_0 - 1.00`` tells us that 100% of the regions are covered cero or more times; ``gte_1 - 0.96`` tells us that 96% of the regions are covered one or more times; and so on. 

To better understand this data, let's make a plot with this information. 

* First we transform our file so we have columns instead of rows and convert it to percentage (remember you can use your own code, this is just one way of doing it):

```
tail -1 SAMPLE_NAME.sample_cumulative_coverage_proportions  | sed 's/\t/\n/g' | tail -n +2 | awk 'OFS="\t" {print $1*100,num++}' > SAMPLE_NAME.proportions
```

* Open R in the terminal by typing ``R``
* Type in the following code (Remember to change the name of the file you want to use):

```r
data <- read.table("SAMPLE_NAME.proportions")
png("SAMPLE_NAME.coverage.png")
plot (data$V2,data$V1,type="l",log="x",ylim=c(0,100),
      ylab ="% On-target",xlab="Depth", main="On-target coverage SAMPLE_NAME")
abline(v=c(10,20,30,50),col="gray",lty=2)
abline(h=c(50,70,80),col=c(51,"gray",51),lty=2)
text(c(8,17,26,43),c(100,100,100,100),c("10x","20x","30x","50x"),col="gray")
text(c(1,1,1),c(47,67,77),c("50%","70%","80%"),col=c(51,"gray",51))
dev.off()
```
* Type ``q()`` to exit the ``R`` session
* Plot both samples

>Q. Looking at the plots, do we need to be worried about under-sequencing?


***
### Next: [Exome III: Alignment processing and variant discovery](https://github.com/bcfgothenburg/HT21/wiki/NGS-Exome-III:-Alignment-processing-and-variant-discovery)

### Previous: [Exome I: Intro](https://github.com/bcfgothenburg/HT21/wiki/NGS-Exome-I:-Intro)
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._
_Modified by Marcela Davila, 2020._
_Modified by Marcela Davila, 2021._