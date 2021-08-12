_Course: HT21 Bioinformatics 2 (SC00038)_
<hr>


Now we need to annotate our variants in terms of genomic context, aminoacid change and effect, previous mutation knowledge, etc. so we can evaluate and filter mutations that are irrelevant.

## Variant annotation with the Variant Effect Predictor (VEP)

[VEP](https://www.ensembl.org/Multi/Tools/VEP) is a tool that determines the effect of genetic variants. 

Create a filtered file from ``AS_1.gatk.raw.flag.vcf`` containing only the variants that have passed our filtering thresholds (you can also skip the header if you like as the program only reads the mutations), save it as ``AS_1.gatk.raw.flag.filtered.vcf``.

Go to the [VEP's](https://www.ensembl.org/Tools/VEP) web interface. 

By default the annotation will be done against the ``GRCh38`` version of the human genome, however in our case since the data was annotated with GRCh37, we need to change version. So go to the ``GRCh37 website``. _Note: Remember ALWAYS to work with the same organism version._

Upload the file that you just created (``AS_1.gatk.raw.flag.filtered.vcf``) and select ``Refseq transcripts`` under _``Transcript database to use``_. Good if you name the job according to the ``Sample ID``.

Have a look at the ``Additional configurations``, here you can customize what kind of annotation you will be adding to your mutations. For the time being you can ``Run`` the analysis with the default values.

Annotate also the other two samples. Usually the annotation is quick, let's hope there are not a lot of jobs run while we do the annotation!

Once the jobs are done, have a look at the results. You will see:

* Job details
* Summary statistics
* Results preview, where you can
   * _Inspect the results using the web interface._ Although this seems tempting, sometimes the service is quite slow!
   * _Filter, based on different thresholds/categories._ Ideally, we would use this tool to only download interesting mutations, however it is also quite slow!
   * _Download the information_, either in ``VCF``, ``VEP`` or ``TXT`` format as well as query BioMart and extract any information based on either the mutations or the genes to which they belong. 

>Q. What are the most common variants in terms of ``Consequences`` ? How many genes harbor variants in each sample?

## Variant filtering

To speed up the analysis, download the ``TXT`` annotation files of the three samples (this format is easier to work with, but you are more than welcome to work with any of the other formats). Remember to add the ``Sample ID`` in the name of the file.

Ideally we would use _Unix_ commands or _R_ to facilitate the filtering and comparison of samples. If you know any of these tools give it a try, otherwise just open the files in Excel. 

Inspect ``AS_1_annotation.txt``.

__Note: Remember that Excel is famous for converting numbers or gene names into dates, so instead of directly open the file:__

* Open an blank workbook in Excel
* Go to ``File`` -> ``Open``
* Select ``AS_1_annotation.txt``
* The ``Text Import Wizard`` will open
* Under ``Choose the file type that best describes your data`` select __``Delimited``__
* Click ``Next``
* Under ``Delimiters`` tick __``Tab``__
* Click ``Next``
* Under ``Data preview`` select the column __``Symbol``__ 
* Under ``Column data format`` select __``Text``__ 
* Set the columns __``Exon``__ and __``Intron``__ also to __``Text``__
* Click ``Finish``

Familiarize yourself with the annotated file.

With all this information, it is possible to narrow down the list of 
mutations to a handful of SNPs. Open ``AS_2_annotation.txt`` and ``AS_ctrl_annotation.txt`` and start filtering and comparing.

>Q. Which are your candidate genes? What was your filtering strategy?

Once you have your list, visual inspection of your candidates helps 
in assessing them further. Have a look at your candidates in ``IGV``, 
you may want to load ``AS_2.gatk.raw.flag.vcf``, ``AS_ctrl.gatk.raw.flag.vcf``, ``AS_2.sort.mkdup.bam`` and ``AS_ctrl.sort.mkdup.bam``. 

>Q. Could you filter out some of your candidates with your visual inspection? Which are you final candidate genes? What was your filtering strategy?

### Well done! now you have the general workflow to identify disease causing mutations!

***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-II) 
### Previous: [Exome V: Variant calling](https://github.com/bcfgothenburg/HT21/wiki/B2-Exome-V:-Variant-calling)
***

_Developed by Marcela Dávila, 2010._
_Modified by Marcela Dávila, 2017._
_Modified by Marcela Dávila, 2021._