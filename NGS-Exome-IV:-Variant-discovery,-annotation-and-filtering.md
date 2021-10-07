_Course: HT21 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>


## Variant discovery (GATK)

The Genome Analysis Toolkit or [GATK](https://software.broadinstitute.org/gatk/) is a software package developed to analyze
next-generation resequencing data, focusing on variant discovery and genotyping.
For the variant calling we will use the ``HaplotypeCaller``, which is an SNP/indel
caller that uses a Bayesian genotype likelihood model to estimate simultaneously
the most likely genotypes and allele frequency in a population of N samples.

Run the variant calling and save the results under your ``Variants`` folder:

```
time  $GATK_HOME/gatk HaplotypeCaller \
     --reference $chr11_ref \
     --input YOUR_SAMPLE.bwa.sort.fix.mkdup.recal.bam \
     --output YOUR_SAMPLE.gatk.raw.vcf  \
     --max-alternate-alleles 1
```

Inspect the VCF  file you just created and get familiar with its information.

>Q. How do you differentiate between a homozygous mutations from an heterozygous? 
How many SNPs do you have in each sample? Are there any
insertions/deletions?

Let's convert the VCF file into a tab delimited file. Use ``VariantsToTable`` from ``$GATK_HOME/gatk``:

```
$GATK_HOME/gatk \VariantsToTable \
     --reference $chr11_ref \
     --variant YOUR_SAMPLE.gatk.raw.vcf \
     --fields CHROM \
     --fields POS \
     --fields ID \
     --fields REF \
     --fields ALT \
     --fields QUAL \
     --fields FILTER \
     --genotype-fields AC \
     --genotype-fields GT \
     --genotype-fields AD \
     --genotype-fields DP \
     --output YOUR_SAMPLE.gatk.raw.table 
```

We will use this file later. Have a look and understand the output.

SNP-callers emit a number of false-positive mutations, as any prediction program. Some of these false-positives can be
detected and rejected by various statistical tests. Filtering or flagging the variant calls
in the VCF file is a useful step to detect such false-positives. For this run GATK's ``VariantFiltration``:

```
$GATK_HOME/gatk VariantFiltration \
     --reference $chr11_ref \
     --variant  YOUR_SAMPLE.gatk.raw.vcf \
     --output YOUR_SAMPLE.gatk.raw.flag.vcf \
     --filter-name "LowDP" \
     --filter-expression "DP < 10.0"
```

These are hard filters that are applied when a variant callset is too small or when training sets are not available. Try to understand the filtering done above. You may find some info at the beginning of the VCF file.

>Q. How many variants have passed our filtering criteria for both files?



## Variant annotation (Annovar)

Now we need to annotate our variants in terms of genomic context, aminoacid change and effect, previous mutation knowledge, etc. so we can evaluate and filter mutations that are irrelevant.

[ANNOVAR](http://annovar.openbioinformatics.org/en/latest/) is a tool that annotates genetic variants. The overall procedure is to create an input file from the VCF file and then annotate the variant positions with information from several databases. 

Let's use ``$ANNOVAR_HOME/convert2annovar`` to create the table:

```
$ANNOVAR_HOME/convert2annovar.pl \
    -format vcf4 \
    YOUR_FILE.gatk.raw.flag.vcf \
    -outfile YOUR_FILE.gatk.raw.flag.annovar
```

and then ``$ANNOVAR_HOME/table_annovar.pl`` to add the annotation:

```
time $ANNOVAR_HOME/table_annovar.pl \
     YOUR_FILE.gatk.raw.flag.annovar \
     -buildver hg19 \
     -protocol dbsnp_137_chr11_gatk,refGene,ljb2_all,1000g2012apr_all,clinvar_20200316 \
     -operation f,g,f,f,f \
     -outfile YOUR_FILE.gatk.raw.flag.annovar.table \
     --nastring - \
     --remove \
     $ANNOVAR_HOME/humandb 
```

>Q. What kind of information are we adding to our mutations? Have a look at the file with ``.hg19_multianno.txt`` extension. [Here](http://annovar.openbioinformatics.org/en/latest/user-guide/download/) you can find some information.


Now merge the file you created from the ``VariantsToTable`` tool and the ``AS_2*hg19_multianno.txt`` (you can use ``paste)``. Save it in a file with extension ``.tsv``. 

This file now has statistics and annotations for the mutations. If you have a look here is a description of some columns:

| Column         | Description                                                                              |
|----------------|------------------------------------------------------------------------------------------|
| AC             | Allele count                                                                                    | 
| GT             | Genotype                                                                                 |
| AD             | Allele depth                                                                             |
| DP             | Depth                                                                                    | 
| SIFT           | D = damaging, T = tolerated                                                              |
| HDIV           | D = probably damaging, P = possibly damaging, B = benign                                 |
| HVAR           | D = probably damaging, P = possibly damaging, B = benign                                 |
| LRT            | D = deleterious, N = Neutral , U = Unknown                                               |
| MutationTaster | A=disease_causing_automatic, D=disease_causing, N=polymorphism, P=polymorphism_automatic |            
| phyloP100way   | the higher the value the more conserved is the aminoacid in other organisms              |

This is how you read the ``AAChange`` column:
	
	PGM1:NM_001172818:exon2:c.A316G:p.I106V,PGM1:NM_002633:exon2:c.A262G:p.I88V

	PGM1 -> Gene name
		NM_001172818 => Transcript ID_1
			exon2 => exon where the mutation is found
				c.A316G => in the DNA, at position 316 the reference base A is changed to an G
				p.I106V => in the protein, at positon 106 the reference aminoacid I is changed to a V
	PGM1 => Gene name
		NM_002633 => Transcript ID_2
			exon2 => exon where the mutation is found	
				A262G => in the DNA, at position 262 the reference base A is changed to a G
				p.I88V => in the protein, at position 88 the reference aminoacid I is changed to a V
	
## Variant filtering

With all this information, it is possible to narrow down the list of 
mutations to a handful of SNPs. Think of a filtering strategy and filter your SNPs. Don't forget to look at both samples (Affected and Unaffected). 

>Q. Which are your candidate genes? What was your filtering strategy?

Once you have your list, visual inspection of your candidates helps 
in assessing them further. Have a look at your candidates in ``IGV``, 
you may want to load both of your VCF files as well as the BAM files

When you have multiple files and positions to investigate in IGV you can save time by creating a ``bat script``. The following script take snapshots of the coordinate chr11:1017135 across AS_2 and Control using both their bams and mutation files. 

Copy this script to a file called ``bashIGV.bat``, make sure that the paths to the bams and vcf files are correct. 

```
new # open new igv session
genome hg19 
load AS_2.sort.mkdup.bam 
load AS_2.gatk.raw.flag.vcf
load AS_ctrl.sort.mkdup.bam
load AS_ctrl.gatk.raw.flag.vcf
snapshotDirectory . 
squish 
goto chr11:1017135 
snapshot 1017135_Exomedata.png 
exit  

```

run your script with the following command 

```
$igv -b bashIGV.bat
```
Examine the resulting png ``1017135_Exomedata.png``. 

Change the script to zoom into other mutations of interest, don't forget to change the output name of the png file  ``snapshot`` to the corresponding position.

>Q. How are the mutations distributed? Are they all in exons?
How do you differentiate between heterozygous and homozygous mutations?
Some mutations are slightly faded, what does this mean?

>Q. Could you filter out some of your candidates with your visual inspection? Which are you final candidate genes? 



***
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)
### Previous: [Exome III: Alignment processing](https://github.com/bcfgothenburg/HT21/wiki/NGS-Exome-III:-Alignment-processing)

***
_Developed by Marcela Dávila, 2017._
_Modified by Marcela Davila, 2021._