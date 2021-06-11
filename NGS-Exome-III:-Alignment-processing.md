_Course: HT21 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

## PCR duplicates

When dealing with variant calling, an important step is to identify possible PCR duplicates, this to remove any bias when we are doing the actual calling, for this use ``MarkDuplicates`` from ``picard`` tools. Once you have your new BAM file, don't forget to index it.

```
time java -jar $PICARD_HOME/picard.jar MarkDuplicates\
     I=YOUR_SAMPLE.bwa.sort.fix.bam \
     O=YOUR_SAMPLE.bwa.sort.fix.mkdup.bam \
     M=YOUR_SAMPLE.metrics 

$SAMTOOLS_HOME/samtools index YOUR_SAMPLE.bwa.sort.fix.mkdup.bam 
```

For **both samples**, generate some metrics. Here we are using ``$SAMTOOLS_HOME/samtools`` but you can also use ``$PICARD_HOME/picard.jar`` (``CollectAlignmentSummaryMetrics`` and ``BamIndexStats``). 

```
$SAMTOOLS_HOME/samtools flagstat YOUR_SAMPLE.bwa.sort.fix.mkdup.bam > YOUR_SAMPLE.bwa.sort.fix.mkdup.flagstat 

$SAMTOOLS_HOME/samtools idxstats YOUR_SAMPLE.bwa.sort.fix.mkdup.bam > YOUR_SAMPLE.bwa.sort.fix.mkdup.idxstats 
```

Run ``$MULTIQC_HOME/multiqc`` in the Alignment directory and have a look at the report.

```
$MULTIQC_HOME/multiqc \
     -i alignment \ 
     -n alignment \
     -o PATH_WHERE_YOU_WANT_TO_SAVE_THE_REPORT \
     PATH_WHERE_YOU_HAVE_SAVED_THE_CREATED_STATS_FILES
```


>Q. How many duplicates do the samples have? Which sample has more sequencing reads?

## Base Quality Score Recalibration (BQSR)

This pre-processing step detects systematic errors made by the sequencing machine when it estimates the accuracy of each base call. Most of the short variant calling tools rely on the base quality score, so it is important to correct these systematic technical errors.

First, we will produce a recalibration file from our input data using the ``BaseRecalibrator`` tool. To speed up the processing time, let's generate a file containing only SNPs from ``chr11``. (You can use your own code if you prefer):

```
# keeping the header of the VCF file
grep ^#  /home/teacher2/cancer_genomics/bundle/dbsnp_138.b37.vcf  > title  

# extracting SNPs in chr11
grep ^11 -w  /home/teacher2/cancer_genomics/bundle/dbsnp_138.b37.vcf  > 11

# merging title and data, formatting to add "chr", removing unwanted rows
cat title 11 more dbsnp_138.b37.chr11.vcf | \
     sed 's/^11/chr11/' | \
     sed 's/ID=11/ID=chr11/'  | \
     grep -P  "<ID=[1-9]" -v | \
     grep -P  "<ID=GL" -v > dbsnp_138.b37.chr11.vcf
``` 
Now we need to index the file using ``$GATK_HOME/gatk IndexFeatureFile``:

```
$GATK_HOME/gatk IndexFeatureFile -I dbsnp_138.b37.chr11.vcf 
```

Run the recalibration:

```
time $GATK_HOME/gatk BaseRecalibrator \
     -I YOUR_SAMPLE.bwa.sort.fix.mkdup.bam \
     -R $chr11_ref \
     --known-sites THE_VCF_FILE_YOU_JUST_CREATED \
     -O YOUR_SAMPLE.table 
```
>Q. What are the ``--known_sites``?

Now let's correct the scores of the sample by running ``$GATK_HOME/gatk ApplyBQSR``:

```
time $GATK_HOME/gatk ApplyBQSR \
     -R $chr11_ref \
     -I YOUR_SAMPLE.bwa.sort.fix.mkdup.bam \
     --bqsr-recal-file  THE_TABLE_FILE_YOU_JUST_CREATED \ 
     -O YOUR_SAMPLE.sort.fix.mkdup.recal.bam 
```

To visualize if this process helped our sample, we have to run ``$GATK_HOME/gatk BaseRecalibrator`` again, but now using the recalibrated ``BAM``:

```
time $GATK_HOME/gatk BaseRecalibrator \
     -I YOUR_SAMPLE.bwa.sort.fix.mkdup.recal.bam \
     -R $chr11_ref \
     --known-sites dbsnp_138.b37.chr11.vcf \
     -O YOUR_SAMPLE_after.table
```

And generate some graphs by running:

```
time $GATK_HOME/gatk AnalyzeCovariates \
     --before-report-file YOUR_SAMPLE.table  \
     --after-report-file YOUR_SAMPLE_after.table \
     -plots YOUR_SAMPLE.table.pdf
``` 

_Note: Since this program uses R, it may be that some libraries are missing. If this is the case, at the prompt, type ``R`` and install the following libraries_:

```r
install.packages("gsalib")
install.packages("gplots")
```

_Once installed, type ``quit()`` to leave ``R``_

>Q. Did the BQSR help? Have a look at the ``pdf`` files generated

***
### Next: [Exome IV: Variant discovery, annotation and filtering](https://github.com/bcfgothenburg/HT21/wiki/NGS-Exome-IV:-Variant-discovery,-annotation-and-filtering)

### Previous: [Exome II: QC, filtering and mapping](https://github.com/bcfgothenburg/HT21/wiki/NGS-Exome-II:-QC,-filtering-and-mapping)
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)
***
_Developed by Marcela Dávila, 2017._
_Modified by Marcela Davila, 2020._
_Modified by Marcela Davila, 2021._