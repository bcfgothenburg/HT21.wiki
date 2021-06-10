_Course: HT21 Analysis-of-next-generation-sequencing-data (SC00204)_
<hr>

With [FastQ Screen](https://www.bioinformatics.babraham.ac.uk/projects/fastq_screen/) you can check that your libraries  contain the genomes that are supposed to have, along with PhiX, Vectors or other contaminants commonly seen in sequencing experiments. 

To run ``fastq_screen`` we need to determine which aligner will be used as well as which databases (or organisms) we want to use. For this exercise we will be using ``bowtie2`` as aligner and _Human, Mouse, PhiX and Leishmania_ as genomes to scan our samples. The _Human_ and _Mouse_ genomes are already in the server together with their corresponding bowtie2 indexes, ready to use! However, we will practice on how to set the _PhiX_ and the _Leishmania_ databases with 2 different approaches.

Create a directory called ``db``, follow the following steps within that directory:


* PhiX: 

  1. [iGenomes](https://support.illumina.com/sequencing/sequencing_software/igenome.html) are a collection of reference sequences and annotation files for commonly analyzed organism. 

  1. Go to the webpage and download the PhiX - Illumina - RTA build with ``wget webaddress`` 

  1. Uncompress it with ``tar -xvzf file``

  1. Check that the bowtie2 index is at ``PhiX/Illumina/RTA/Sequence/Bowtie2Index/genome``

* Leishmania 
  
  1. [Ensembl](https://protists.ensembl.org/index.html) is a huge source for genomic data (among others).

  1. Find your way to the Leishmania infantum webpage in Ensembl

  1. Download ``Leishmania_infantum_gca_900500625.LINF.dna.toplevel.fa.gz`` which contains all chromosomes for this protist. Use ``wget webaddress``

  1. Build the bowtie2 index using ``$BOWTIE2_HOME/bowtie2-build -h``

  1. Check that ``*bt2`` files are created


Now that we have all the data needed, we need to tell ``fastq_screen`` where it can find the indexes. Copy the ``fastq_screen.conf.example`` from ``/home/teacher3/doctos``. Have a look and modify the following:

* Locate the ``BOWTIE2`` line and correct the path. You can find out the ``bowtie2`` path by ``echo $BOWTIE2_HOME``. Uncomment the line
* Set the ``THREADS 8`` line  to ``1``, though this make things quicker, we may overload the server!
* Set the ``DATABASE Human`` to ``/home/erik/iGenomes/Homo_sapiens/UCSC/hg19/Sequence/Bowtie2Index/genome``, uncomment the line
* Set the ``DATABASE Mouse`` to ``/home/erik/iGenomes/Mus_musculus/UCSC/mm9/Sequence/Bowtie2Index/genome``, uncomment the line
* Set the ``DATABASE PhiX`` to ``/your_home_directory/db/PhiX/Illumina/RTA/Sequence/Bowtie2Index/genome``, uncomment the line
* Add a new line for Leishmania so it looks like: 

  ``DATABASE<tab>Leishmania<tab>/your_home_directory/db/Leishmania_infantum_gca_900500625.LINF.dna.toplevel.fa``

Create a directory called ``FastQScreen`` and run ``$FASTQSCREEN_HOME/fastq_screen``, selecting the flags you think are important. Don't forget to use ``bowtie2`` as aligner.

Once you are done have look at the output files.

>Q. Do you have any contamination in your samples? Does the composition of the samples make sense?


***
### Next: [QC IV: Quality filtering](https://github.com/bcfgothenburg/HT21/wiki/NGS-QC-IV-Quality-filtering)
### Previous: [QC II: Quality check](https://github.com/bcfgothenburg/HT21/wiki/NGS-QC-II:-Quality-check)
### Home: [Analysis of next generation sequencing data (SC00024)](https://github.com/bcfgothenburg/HT21/wiki/Analysis-of-next-generation-sequencing-data)
***

_Developed by Marcela Dávila, 2017._