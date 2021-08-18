_Course: HT21 Bioinformatics 2 (SC00038)_
<hr>

**The aim of these exercises is to introduce you to the Integrative Genome Viewer (IGV) so you can visualize sequencing data as well as some common statistics.**

>Provide answers to questions that are marked with 'Q' and include figures (screenshots) when needed.
   
***
<p  align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/IGV.png" width="60%"></p>

***

## Sequencing quality with FastQC

Alignment files can also be processed with ``FastQC``. Have a look at the ``Exome_fastqc.html``  and ``RNAseq_fastqc.html``.

>Q. What do you think about the quality of the samples?

## Statistics with samtools 

It is common to use ``samtools`` to generate some statistics from the ``BAM`` files.

Open in a text editor the ``Exome.bam.flagstat`` and ``Exome.bam.idxstats``. Inspect them and understand the different numbers, [here](http://www.htslib.org/doc/samtools.html) you can find some help.

>Q. Which chromosome has more sequencing data? 

>Q. What does "properly paired" mean?

>Q. Which percentage of reads may be used to predict fusion genes?



Now let's visualize the alignment files!

## Integrative Genome Viewer - IGV

Open ``IGV`` in your local computer. [Here](http://software.broadinstitute.org/software/igv/UserGuide) you can find some documentation. 
    
Make sure ``hg19`` is loaded.

In the viewer go to ``File -> Load from file`` and choose ``Exome.bam`` file.

Zoom in to see the alignments.

``Exome.bam`` track displays all the reads aligned to this position in the hg19 genome.  
``Exome.bam coverage`` track displays the coverage 

Hover over or click on one of the reads. You will see a window with read information including read name, mapping quality (MAPQ), position where the read is mapped, how different parts of the read is mapped (important when looking for structural variants), information where the mate is mapped etc.       

By right clicking in the alignment track you will find different options. 

```
- Color alignment by: 
   - insert size
   - read strand
   - first-of-pair strand

- View as pairs
```
- ``insert size``- the length of DNA/RNA between the adapters, includes read1, read2 and the inner distance.  
 ``red`` reads indicates inferred insertion site larger than expected.
 ``blue`` read indicates inferred insertion site smaller than expected.

- ``read strand``- ``red`` indicates reads in positive strand 5'->3', and ``blue`` the negative strand.

- ``first-of-pair stand``- Useful for directional RNA libraries. ``red`` shows the read or read pair with forward read first and ``blue`` for read and read pairs with reverse read first.

- ``view as pairs``- Link pairs together displayed with a band connecting them.      

Browse the alignments.

>Q. Are you able to identify any reads with an insertion site larger than expected? Take a screenshot with the read pair linked.

#### SNP

As you have noted, you need to zoom in quite a bit in order to see any alignment/coverage. To overcome this, let's generate a coverage track. Go to ``Tools -> Run igvtools``, select ``count``. Then select ``Exome.bam`` and click ``Run``. This will create a ``tdf`` file, a pre-processed file for faster display. 
Load ``Exome.bam.tdf`` once you have it. Now if you zoom out, you will be able to identify regions with coverage.

Except from reads, you can also view nucleotides. When zooming in, you can see the reference sequences. If any base in the reads do not match the reference sequence it will be highlighted in a different color. 
  
***
<p  align="left">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/igv_snp1.png " width="40%"></p>

***

Click on the stack in coverage track where you can see coloured nucleotides. The window that pops up include information about how many reads are mapped to this position and what nucleotides are represented. 
***
<p  align="left">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/igv_snp2.png " width="20%"></p>

***

Browse the alignments

>Q. Are you able to identify any heterogeneous SNP (about half of the neucleotides differ from the reference)? Take a screenshot.  

#### Insertions and deletions

* Insertions - are viewed as an ``purple I``. Hover over or click the I to see the inserted bases.  
***
<p  align="left">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/igv_insertion.png " width="30%"></p>

***

>Q. Are you able to identify any insertions? Take a screenshot displaying the inserted bases.

* Deletions - are displayed with a black bar spanning the deleted region. 
***
<p  align="left">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/igv_deletion.png " width="30%"></p>

***  

>Q. Are you able to identify any deletions? What sequence has been deleted? Take a screenshot.

#### Splice variants

You can ``right-click`` on the ``RefSeq Genes`` track, and select ``Expanded``. This will 
let you see the different splice variants.

>Q. Can you find splice variants that are not targeted? Are microRNAs or other non-coding RNAs targeted?

#### RNAseq

Now load ``RNAseq.bam`` and ``RNAseq.bam.tdf``

Adjust the height for the ``tdf`` tracks, this is useful when you want to compare the coverage of several samples. Select both tracks and right-click on one of them, then select ``Set data range`` and set a ``Max`` value. 

>Q. What differences do you see with the previous alignment?

>Q. Are there genes targeted in the exome data that are not expressed? What about expressed regions not covered by the exome data?

#### RNAseq and splice junctions

You probably see a lot of light blue bands connection reads in the RNAseq alignment track. This indicates that parts of an read map to one location in the reference genome and the other part of the read map to another location.
Look at splice junctions track by right clicking in the RNAseq alignment track and click ``Show Splice Junction track``. This track is a visual representation of breaks in read coverage due to splice junctions. ``red`` junctions are on the plus strand and ``blue`` on the negative strand. The thickness are proportional with the number of reads spanning a given splice junction. Click on a specific splice junction to see information about how many reads spanning this specific junction.  

***
<p  align="left">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/IGV_splice_junction.png " width="100%"></p>

*** 

You can ``right click`` in the ``Splice junction track`` and select ``Expanded`` to see all splice junctions covering the same region. 

Make sure you have the RefSeq track expanded. 

>Q. Are you able to identify a region where we have splice variants? Take a screenshot. 

  
 
***
### Home: [Bioinformatics 2](https://github.com/bcfgothenburg/HT21/wiki/Bioinformatics-II) 
***

_Developed by Marcela Dávila, 2017. Modified by Vanja Börjesson, 2021_
