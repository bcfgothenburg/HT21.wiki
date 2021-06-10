_Course: HT21 Analysis of next generation sequencing data (SC00204)_
<hr>

**The purpose of this exercise for you to become familiar with the workflow used to analyze RNAseq expression sequencing data.**

>Your task is to run different tools for the analysis of RNAseq data (from raw data to count matrices) and perform differential expression analysis focusing on paired experiments. <br><br>Write a report where you shortly describe the different steps taken to analyze this dataset: from Raw fastq files to DE expressed genes. Include graphs and the list of the top 10 DE expressed genes. **See CANVAS for more detailed information.**

>>Answers to marked questions with a 'Q', are for you to explore different output files, you do not need to include them in the report.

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



***
### Next: [RNAseq III: Alignment QC](https://github.com/bcfgothenburg/HT21/wiki/NGS-RNAseq-III:-Alignment-QC)
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Sanna Abrahamsson and Katarina Truvé, 2018._
_Modified by Marcela Davila, 2019._
_Modified by Marcela Davila, 2021._