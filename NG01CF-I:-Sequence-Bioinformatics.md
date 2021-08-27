_Course: HT21 Next Generation Sequencing Analysis with clinical applications (NG01CF)_
<hr>


**The purpose of this exercise is to introduce you to general webtools used in Sequence Bioinformatics.**

***
<p  align="center">
<img src="https://github.com/bcfgothenburg/HT21/blob/main/Bioinf_practical.png" width="40%"></p>

***



## Introduction

To explore different databases and tools, you will be using data from the Severe Acute Respiratory Syndrome Coronavirus-2 (SARS-CoV-2). This is a new strain of coronavirus that just recently has been identified and has been associated with the disease commonly known as COVID-19 (as if you don't already know that!)

We will use these articles to compare our analyses:

* [Wu, Fan et al. “A new coronavirus associated with human respiratory disease in China.” Nature vol. 579,7798 (2020): 265-269. doi:10.1038/s41586-020-2008-3](https://github.com/bcfgothenburg/HT21/blob/main/41586_2020_Article_2008.pdf) reported the genomic sequence of this virus from a single patient using NGS technology, in December 2019. 

* [Huang, Y., Yang, C., Xu, Xf. et al. Structural and functional properties of SARS-CoV-2 spike protein: potential antivirus drug development for COVID-19. Acta Pharmacol Sin 41, 1141–1149 (2020). https://doi.org/10.1038/s41401-020-0485-4](https://github.com/bcfgothenburg/HT21/blob/main/s41401-020-0485-4.pdf) provided a nice overview of the ``spike protein`` structure and its relevance to antivirus drug development. This ``spike protein``  will be the focus of this practical.

## The genome

To have a better insight of the genomic organization of ``SARS-CoV-2``, _Wu, Fan et al._ compared this new virus to 2  representative members of the same taxonomic genus (Betacoronavirus). One associated with humans: ``SARS-CoV Tor2`` and the other associated with bats ``bat SL-CoVZC45``.

Go to [NCBI](https://www.ncbi.nlm.nih.gov/) and using the accession numbers of these sequences, answer the following questions. _Note: The accession numbers are within the article_ 

>Q1. How long are ``SARS-CoV Tor2`` and ``SL-CoVZC45`` genomes?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
AY274119.3 - SARS coronavirus Tor2, complete genome - 29751 bp
MG772933.1 - Bat SARS-like coronavirus isolate bat-SL-CoVZC45, complete genome - 29802  bp 
  
```
![](masters_bioinf_1.png)
<hr>
![](masters_bioinf_2.png)
<hr>

![](masters_bioinf_3.png)
<hr>
![](masters_bioinf_4.png)
</details><br>
-->




>Q2. Which country reported each sequence?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
AY274119.3 - Canada
MG772933.1 - China
```
![](masters_bioinf_5.png)
<hr>
![](masters_bioinf_6.png)
</details><br>
-->

>Q3. For each genome, How many proteins do they seem to have? Which ones are the three longest ones? _Hint: you can click on the ``Protein`` link under **Related information** or you can click on ``Graphics`` under the **name of the sequence** for a more visual inspection)_

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
AY274119.3 - 14, Ribosomal slippage (7073 aa), spike protein (1255 aa) and  nucleocapsid protein (422)
MG772933.1 - 11, Ribosomal slippage (7092 aa), spike protein (1200 aa) and  nucleocapsid protein (419)
```

![](masters_bioinf_7.png)
<hr>
![](masters_bioinf_8.png)
<hr>
![](masters_bioinf_9.png)
<hr>
![](masters_bioinf_10.png)

</details><br>
-->


Now let's inspect the ``SARS-CoV-2 isolate Wuhan-Hu-1``. The ID for this sequences is: **MN908947**, according to _Wu F. et al._ However there is newer version:  ``NC_045512``, let's use this one.

>Q4. How long is this genome?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
NC_045512.2 - Severe acute respiratory syndrome coronavirus 2 isolate Wuhan-Hu-1, complete genome - 29903 bp -18-JUL-2020 
```
![](masters_bioinf_11.png)

</details><br>
-->


We will analyze this data as if we didn't know anything about it, hopefully we will reach to the same information that has been published!

## Sequence similarity using BLAST

One first thing to do would be to compare our "unknown" sequence to a database to get some annotation. In this case we will compare our sequence with the ones from the article.


Download the nucleotide sequence in **FASTA** format:  

* Click on the ``FASTA`` link (_just below the name of the sequence_)<br>
  You will see only the genomic sequence
* Click on ``Send to`` (_on the right side_)
* Select ``File``
* Select ``FASTA`` as **Format**
* Select ``Show GI``
* Click on ``Create File``
* Save it as ``covid_genome.fasta``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_bioinf_12.png)
</details><br>
-->

_Note: When using webtools it is common to use only the ID number, since the tools are coupled to the database. So this is just to let you know that you can download the data in case you need to._



Go to the NCBI's [BLAST webpage](https://blast.ncbi.nlm.nih.gov/Blast.cgi)

* Select ``Global Align`` under **Specialized searches**<br>
  We will be aligning 2 sequences rather than ons sequence against a database
* Type ``AY274119`` under **Enter Query Sequence** <br>
  The ID for the ``SARS-CoV Tor2``
* Upload the ``covid_genome.fasta`` file under **Enter Subject Sequence**<br>
  Our "unknown" sequence
* Leave the default parameters as they are
* Click on ``BLAST``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_bioinf_13.png)
<hr>
![](masters_bioinf_14.png)
</details><br>
-->

You will see the report and the hits that produced significant alignments, in our case only one.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_bioinf_15.png)
</details><br>
-->

Go to the **Graphic Summary** tab:<br>
You can see how sequences aligned all the way with a high score (depicted with a red line, from position 1 to >27500)

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_bioinf_16.png)
</details><br>
-->

Go to the  **Alignments** tab:

>Q5. How similar are both sequences? Are there any gaps?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
similarity: 23791/29981(79%) 	
gaps: 299/29981(0%)
```
![](masters_bioinf_17.png)
</details><br>
-->

Go to the  **Dot Plot** tab:

>Q6. Which sequence is depicted in the X-axis? What can you conclude from this graph?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
TOR sequence in x-axis. almost identical
```
![](masters_bioinf_18.png)
</details><br>
-->


Repeat the same analysis, but now using ``Bat SARS-like`` sequence.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```{console}
Similarity: 26283/29926(88%)
Gaps: 147/29926(0%)
```
![](masters_bioinf_19.png)
</details><br>
-->


This text is from the _Wu F. et al._: _"WHCV was most closely related to the bat coronavirus SL-CoVZC45 with 82.3% amino acid identity (and around 77.2% amino acid identity to SARS-CoV;"_

>Q7. Did your analysis give similar results? Why?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
yes, although we used nucleotides it is similar
```
</details><br>
-->

## The proteome

Now let's identify potential proteins by searching ORFs (Open Reading Frames). 

Go to [ORFfinder](https://www.ncbi.nlm.nih.gov/orffinder/). This is an NCBI tool that searchers for ORFs given a DNA sequence, in our case, the ``SARS-CoV-2`` genome.

* Copy/paste your sequence or Type the accession number.
* Leave the default parameters as they are
* Click on ``Submit``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_bioinf_20.png)
</details><br>
-->

You will see the entire genomic sequence displayed, where every red box is a predicted ORF:

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
![](masters_bioinf_21.png)
</details><br>
-->

>Q8. How many ORFS were found?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
159 ORFs
```
</details><br>
-->

>Q9. How many nucleotides are there in the longest and shortest ORF? _Hint: You can order the table below the visualization by clicking on the headers_

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
ORF9 13218 nt| 4405 aa
9 other ORFS with 78 nt | 25 aa
```
![](masters_bioinf_22.png)

</details><br>
-->

Compare these ORFs with the longest proteins from ``SARS-CoV Tor2`` and the ``bat SL-CoVZC45``, you made a note on them when we inspected the genome of these viruses:

>Q10. Which ORFs from ``SARS-CoV-2`` correspond to the longest proteins from the other two organisms? From which strand and Frame are they transcribed?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


| Protein | SARS-CoV Tor2 | SL-CoVZC45 | SARS-CoV-2 |
|---------|---------------|------------|------------|
| Ribosomal slippage     | 7073 aa     | 7092 aa | ORF9 (F2) and ORF2 (F1) |
| spike protein          | 1255 aa     | 1200 aa | ORF26 (F2) |
| nucleocapsid protein   | 422  aa     | 419 aa  | ORF31 (F2) |

![](masters_bioinf_10.png)
<hr>
![](masters_bioinf_23.png)

</details><br>
-->


In Figure 1 of _Wu F. et al._, you can visualize the similarity between the 3 genomes.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_24.png)

</details><br>
-->

## The spike glycoprotein 

Go back to the GenBank record of ``NC_045512`` and locate the gene _``S``_ (the spike glycoprotein). You can see that this gene produces a structural protein called ``spike protein`` and is coded from nucleotides 21563 to 25384. 


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_25.png)

</details><br>
-->

Let's download the sequences so we can have a closer look:


* Click on the ``CDS`` link of **CDS 21563..25384**<br>
  You will see it highlighted at the end of the entry
* Click ``FASTA`` as **Display**<br>
  Now you have the nucleotide sequence of the region where the ``spike protein`` is coded
  
<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_27.png)

</details><br>
-->

* Click on the **Send to** link, on the right side
* Select ``File``
* Select ``FASTA`` as **Format**
* Select ``Show GI``
* Click on ``Create File``
* Save it as ``spike_genomic.fasta``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_28.png)

</details><br>
-->

Let's translate it into a protein. Go to [EMBL-EBI services](https://www.ebi.ac.uk/services). The European Bioinformatics Institute (EMBL-EBI) has a lot of freely available and up-to-date molecular data resources. Here we will use ``sixpack``, a tool that will give us the translation of our DNA for each frame:

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_29.png)

</details><br>
-->

* In the **Search box** type ``sixpack``
* Go to the tool
* Upload the ``spike_genomic.fasta`` file
* Leave the default parameters as they are
* Click on ``Submit``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_30.png)

</details><br>
-->

Now you can see all the different frames and the actual sequence, with a summary of the ORFs at the end of the screen.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_31.png)
![](masters_bioinf_32.png)

</details><br>
-->

>Q11. How many ORFs were found by sixpack?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Total ORFs :   430
```
</details><br>
-->

Click on the **Tool Output** tab, here you will have each ORF in FASTA format

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_26.png)

</details><br>
-->

>Q12. Which ORF codes for the ``spike protein``?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
ORF 1, frame 1
```
</details><br>
-->


>Q13. Do you think there is another protein coded in this region besides the ``spike protein``? Why?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Doesn't seem likely all other proteins are quite short, though it has been shown that short peptides can be functional.
```
</details><br>
-->

Save the ``spike protein``:
* Copy/paste the aminoacid sequence into a text editor 
* Name it ``spike_protein.fasta``

## Functional annotation with Pfam

Now, let's check what possible functions this protein may have. Go to the [PFAM](http://pfam.xfam.org/) database, a database of a large collection of protein families.

* Click on ``Sequence search``
* Under **Sequence**, copy/paste the sequence of the ``spike_protein.fasta``
* Click on ``Submit``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_33.png)

</details><br>
-->

>Q14. Which matches did you find? Give a small description of each significant hit.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Corona_S2  Coronavirus S2 glycoprotein 
Spike_rec_bind 	Spike receptor binding domain 
```
![](masters_bioinf_34.png)

</details><br>
-->

Click on the ``Spik_rec_bind`` Family name to investigate a little further:

>Q15. What is the overall function of this domain? Explain it in no more than 10 words

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
binding between virus and host via ACE2
```
![](masters_bioinf_35.png)

</details><br>
-->

>Q16. What does RBD stand for?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
receptor binding domain
```
</details><br>
-->

Go to the **HMM logo** tab:

>Q17. What are the most conserved aminoacids? Save a screenshot

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
mostly C's
```
![](masters_bioinf_36.png)

</details><br>
-->


## Functional annotation with BLAST


Go to the NCBI's [BLAST](https://blast.ncbi.nlm.nih.gov/Blast.cgi) webpage.

>Q18. Which blast algorithm should we use and why?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
protein blast because we have a protein and we want to search the protein dababase
```

![](masters_bioinf_37.png)
</details><br>
-->

>Q19. Is it necessary to translate our gene into a protein before using BLAST?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
No because we could've used blastx, which takes a nucleotide sequence, translates it and matches against a protein db
```
</details><br>
-->

* Select ``Protein BLAST`` under **Web BLAST**
* Upload the ``spike_protein.fasta`` file
* Select ``UniProtKB/Swiss-Prot(swissprot)`` as **Database**
* Check that ``blastp`` is selected as **Algorithm**
* Leave the default parameters as they are
* Click on ``BLAST``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_38.png)

</details><br>
-->


>Q20. Based on the description of the matching sequences, what is the name of our protein? Make a note of the Sequence ID of the best matching sequence.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Spike glycoprotein
P0DTC2
```
![](masters_bioinf_39.png)

</details><br>
-->


Go to the **Graphic Summary** tab:

>Q21. Are all the sequences covering the entire length of our protein sequence?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
No, some are shorter and other have big gaps in between
```
![](masters_bioinf_40.png)

</details><br>
-->


Go to the **Alignments** tab and scroll down until the last hit is shown. The expected value is quite small (~3e-87), however the identity to our protein is only around 30%:

>Q22. Do you think this is a true hit? Why?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
It is a true hit, blast is a local alignment so it doesn't look to match the entire sequence. It is likely that the portions it matches nicely are conserved functional domains specially since these hits are not even SARS viruses but Porcine epidemic diarrhea virus CV777 and Canine enteric coronavirus INSAVC-1, however we have to be aware that sometimes small hits may be biased due the the amount of sequences in the database and may represent false positives
```
![](masters_bioinf_41.png)

</details><br>
-->


Go to the **Taxonomy** tab:

>Q23. Are the sequences found afecting only human?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
No, blast allow us to identify other organisms (when using an inclusive db), thus we find viruses affecting bats, pigs, dogs, cats rats, birds and cattle
```
![](masters_bioinf_42.png)

</details><br>
-->



>Q24. Are all the sequences from viruses infecting the respiratory system?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
No, there are viruses affecting the digestive system, hepatitis, enchephalomyelitis
```
</details><br>
-->


## Functional annotation with UniProt


Go to [UniProt](https://www.uniprot.org/) and use the sequence ID from the best hit we got (you made a note under the Functional annotation with BLAST) and search the database:

>Q25. What is the UniProt ID for this sequence?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
SPIKE_SARS2
```
![](masters_bioinf_43.png)

</details><br>
-->

Have a look at the **Function** section:

>Q26. What does ``SPIKE_SARS2`` do? No more than 20 words

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
SPIKE_SARS2 attaches and fuses the virus to the human cell via the ACE2 receptor
```
</details><br>
-->


Go to the **Family & Domains** section:

>Q27. What can you gather from this information?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
several databases same info in different formats
```
![](masters_bioinf_44.png)
![](masters_bioinf_45.png)
</details><br>
-->


To corroborate our knowledge on the function of the ``spike protein``, watch any of these 2 videos (or both):

1. [Animation of SARS-CoV-2 entry into human host-cell](https://www.youtube.com/watch?v=Xuc9D4LVJdg) from the [Thorn Lab](https://github.com/thorn-lab/coronavirus_structural_task_force) 

2. [Model of Membrane Fusion by SARS CoV-2 Spike Protein](https://youtu.be/e2Qi-hAXdJo) from [Digizyme](https://www.digizyme.com/).

## Evolution of the spike protein

Let's retrieve some ``spike protein``sequences, align them and create a phylogenetic tree. Let's check if we get similar results as those described in the **Extended Data Fig. 5** from the _Wu F. et al._ paper.

We are still in UniProt, so:

* Click on the **BLAST** tab
* Select ``Advanced``
* Click on ``Go``
* Select ``UniProtKB/Swiss-Prot`` as **Target database**
* Click on ``Run BLAST``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_46.png)
![](masters_bioinf_47.png)
</details><br>
-->

>Q28. How many sequences were found?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
94 on the 21st of october
```
![](masters_bioinf_48.png)

</details><br>
-->


``SARS-CoV-2`` is an RNA virus strain from the kingdom **Orthonavirae**, so let's restrict our results to this taxonomy.

* Under  **Popular organisms** (menu to your left), click on _All (94)_
* Select ``Othornavirae``
* Under **Alignments** tick the box next to **Entry**, to select all 50 sequences
* Click on the ``Download`` tab
* Select ``Download all (50)``
* Select ``FASTA`` as **Format**
* Select ``Uncompressed``
* Click ``Go``
* Save the file as ``spike_proteins.fasta``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_49.png)
</details><br>
-->

Go to [Clustal Omega](https://www.ebi.ac.uk/Tools/msa/clustalo/), another service from EMBL-EBI. This is a program that aligns multiple sequences, in our case 50 ``spike proteins`` from different organism:

* Upload the ``spike_proteins.fasta`` file
* Leave the default parameters as they are
* Click on ``Submit``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_50.png)
</details><br>
-->


In the **Alignments** tab, you will see already some differences between the sequences (in terms of length and aminoacid identity). If you click on **Show Colors** it may be easier to see similarities and differences.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_51.png)
</details><br>
-->

Now, let's download the alignment file so we can use it in a third party tool:

* Click on the **Download Alignment File** tab
* Save the file as ``spike_proteins.clustal_num``


Go to the **Phylogenetic Tree** tab. Here you will see the graphical representation of the alignment:

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_52.png)
</details><br>
-->


>Q29. Is this phylogenetic distribution similar to the one is shown in the **Extended Data Fig. 5**. This task is quite difficult since we don't know which sequences belong to the different taxonomic groups. So, try to use [this document](https://github.com/bcfgothenburg/HT21/blob/main/spike_proteins.xlsx) to annotate your proteins. You could save the phylogenetic tree as an image and just highlight the sequences according to its taxonomy.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
ADD ANSWER HERE
```
![](masters_bioinf_53.png)
<hr>
![](masters_bioinf_55.png)
<hr>
![](masters_bioinf_54.png)

</details><br>
-->

Let's explore a little more the alignment file with ``JalView``, a free program for multiple sequence alignment editing, visualisation and analysis.


First, download ``JalView`` (if you don't already have it):

* Check that Java is installed in your computer:
     * Follow [this instructions](https://java.com/en/download/help/version_manual.html) to check:
          * If Java is installed go ahead with the Jalview installation
          * If not, follow [this instructions](https://www.java.com/en/download/manual.jsp)
* Go to this [Download page](http://www.jalview.org/getdown/release/#)
* Download an installer or archive for your platform
* Follow the instructions 



Open ``JalView`` and open the ``spike_proteins.clustal_num`` file.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_56.png)
</details><br>
-->

Try the following color schemes:

* ``Color`` -> ``Percentage Identity``<br>
  Here you can see how each column is colored according to the percentage of the residues that agree with the consensus sequence.

>Q30. Is there any particular region(s) where the percentage of Identity is evidently high?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
maybe in the second part of the protein
```
![](masters_bioinf_57.png)

<hr>

![](jalview_1.png)

</details><br>
-->


* ``Color`` -> ``Clustalx``<br>
  This coloring scheme represents the category of the mayority of the residues in each column, for example:
  * Blue -> Hydrophobic
  * Red -> Positive charged
  * Magenta-> Negative charged
  * Green-> Polar
  * Pink-> Cysteines
  * Orange -> Glycines
  * Yellow-> Prolines
  * Cyan-> Aromatic

>Q31. Is there any particular region(s) where a specific residue category is more evidentt?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
maybe at the end were several columns are hydrophobic, at the beginning of the sequence as well
```

![](masters_bioinf_58.png)

<hr>

![](jalview_2.png)

</details><br>
-->



* ``Color`` -> ``Hydrophobicity``<br>
  This is color scale, where the most hydrophobic residues are colored red, while the most hydrophilic are colored blue

>Q32. Is there any particular region(s) that are highly hydrophobic/hydrophilic?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
matching previous answer for hydrophobic
```
![](masters_bioinf_59.png)

<hr>

![](jalview_3.png)
</details><br>
-->

To help in the visualization, we can cluster our sequences based on their phylogeny:

* Select all the sequences ID (use \<shift\>)
* ``Calculate`` -> ``Calculate Tree or PCA ...``
* Check ``Neighbour Joining`` as **Tree**
* Click on ``Calculate``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
![](masters_bioinf_60.png)

</details><br>
-->


In the **Tree** window, click within the screen. A red line will appear (where you clicked). This will color the different sequences depending on their branch. Draw a line as indicated in the figure, this will separate the Alphacoronavirus, Gammacoronavirus, Sarbecovirus (Betacoronavirus) and Merbecovirus (Betacoronavirus) by color. 

<!--
![](tree_jalview.png)
-->


Go to the **Alignment** window. You will see how the different sequences are now grouped and easier to identify (hopefully!).


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
![](masters_bioinf_61.png)
</details><br>
-->


In **Extended Data Fig. 7** from the _Wu F. et al._ paper, a partial alignment of different SARS-like CoVs is shown. There are 5 key aminoacids and 2 motifs that are involved in the interaction with human *ACE2*, marked by orange squares and red boxes respectively.

Identify both motifs in our alignment. You could use ``Select`` -> ``Find``, to search for short aminoacid patterns. 


>Q33. In which sequences did you find the patterns? Are these conserved in other taxonomic groups?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
Paper: Y422, L473, N480, T488 and Y493  
SARS:  Y442, L472, N479, T487 and Y491  
SARS2: L455, F486, N479, N501 and Y505  


CONSENSUS: TGNYN AND FSPDGKPCTP-PAL
SARS:      TGNYN and FSPDGKPCTP-PAF
SARS2:     GGNYN and YQAGSTPCNGVEGF  700  741

only found in these sequences
```

![](masters_bioinf_62.png)

<hr>

![](masters_bioinf_63.png)

</details><br>
-->



Let's create a sequence logo of this alignment:

* Go to [WebLogo 3](http://weblogo.threeplusone.com/create.cgi) 
* Upload the alignment file (``spike_proteins.clustal_num``) 
* Leave the default parameters as they are
* Click on ``Create WebLogo``

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
![](masters_bioinf_64.png)
</details><br>
-->

>Q34. Is this seqlogo similar to the one you obtained from Pfam?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
yes, however this is a seqlogo of the entire protein and the one from Pfam is only the RBD, some positions are clearly more conserved, we have 50 sequences
```
![](masters_bioinf_65.png)

</details><br>
-->

## The structure of the spike protein

To visualize the spike protein structure, go to [PDB](https://www.rcsb.org). Search for ``spike ace2``, this entry will show us the region where the spike protein is binding the ``ACE2 receptor``. 

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
![](masters_bioinf_66.png)
</details><br>
-->

Several hits will appear, try to narrow it down by refining the **Source Organism** to ``Severe acute respiratory  syndrome-related coronavirus``. You should have around 45 structures. Look for the structure ``6VW1`` and click on it.

>Q35. Which method was used to elucidate this structure?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
x ray difraction
```
![](masters_bioinf_67.png)

</details><br>
-->


Under **Macromolecules**, there are 2 molecules listed, one is the ``ACE2 receptor`` and the other is the RBD region of the ``spike protein``.


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
![](masters_bioinf_68.png)
</details><br>
-->
  
>Q36. What are the four small molecules included in the solution used to elucidate the structure of the spike protein?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
2-acetamido-2-deoxy-beta-D-glucopyranose, zinc ion, 1,2-ethanediol and cloride ion
```
![](masters_bioinf_69.png)

</details><br>
-->


Go to the **3D View** tab. ``ACE2`` is depicted in green while the RBD portion in the ``spike protein`` is in purple.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
![](spike_ace_2.png)
</details><br>
-->

If you zoom in, you will also see the other molecules and their interactions.

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
![](masters_bioinf_70.png)
</details><br>
-->


* Select ``2: SARS-CoV-2 chimeric RBD`` under the **Sequence of** section
* In the sequence window identify the ``TGNYN`` motif
* Click in one of the residues<br>
  This will highlight the residue in the structure view
* Check all the residues

>Q37. Do all the residues interact with ``ACE2``?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
only Y  only A for the other motif
```
![](masters_bioinf_71.png)

</details><br>
-->


## A clinical application


Now let's investigate some clinical samples from the ``spike protein``.

Go to the [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/) portal. 

* Click on the ``Find Data`` drop down menu at the top of the page
* Select ``Up-to-date SARS-CoV-2``
  Under the ``Refine Results`` menu (to your left), you will see how the **Virus** has already been set
* Click on the ``Protein`` tab (since we are looking for the spike protein)
* Under **Proteins** type ``surface glycoprotein`` and select it
* Under **Nucleotide Completeness** select ``complete`` 

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_72.png)
<hr>
![](masters_bioinf_73.png)

</details><br>
-->


All these sequences (more than 200,000) are from patients from different countries (``Geographic Regions``) that have been obtained from different tissues or fluids (``Isolation Sources``) at different time points (``Collection Date``). To make this easier (and quicker!) select around 20-30 sequences as follows:

* Define what you want to compare, for instance, you may be interested in how the spike protein differs in samples from:
    * lung vs placenta, or
    * swabs done in Asia vs Oceania, or
    * oronasopharynx in Egypt through time, etc!
* You must select at least 3 groups and at least 4 sequences per group, for a total of 20-30 sequences
* In a text file, make note of the protein accession numbers of your selected sequences

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_74.png)

</details><br>
-->

Once you have selected all your sequences:

* Reset the ``Refine Results`` menu
* Open the ``Accession`` category
* Paste your accession numbers
* Click ``Submit``


<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_75.png)

</details><br>
-->

* Check that under the **Protein** tab you get the correct number of proteins to download
* Select all the proteins 
* Click on the ``Download`` drop down menu (at the top of the page)
* Under **Sequence data (FASTA format)** select ``Protein`` 
* Select ``Download Selected Records``
* Select ``Build custom``
* Select ``GenBank Title`` on the right panel and click ``Remove``
* Select ``Geo Location``, ``Isolation Source`` and ``Collection Date`` <br>
  This will help you to identify your sequences in the alignment and phylogenetic tree.
  If for example, you don't care about the **Collection Date** you can skip it
* Click ``Add``  
* Click ``Download``  
* Save the file as ``spike_samples.fasta``  

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

![](masters_bioinf_76.png)

</details><br>
-->

Now you are ready to investigate the phylogenetic relationship of your selected sequences. Run Clustal Omega and answer the following questions. _Note: You can have a look at the results from Clustal Omega or you can use JalView._



>Q38. What is your interpretation of the phylogenetic tree? Does it make sense?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
ADD ANSWER HERE
```
![](masters_bioinf_77.png)
<hr>
![](masters_bioinf_78.png)


</details><br>
-->

>Q39. Are there any mutations in any of the 2 motifs involved in the interaction with human ``ACE2`` ?

>Q40. Are there any mutations in other regions? Do you think those positions are important for the interaction with ``ACE2``?

<!--
<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```{console}
ADD ANSWER HERE
```
![](masters_bioinf_79.png)
<hr>
![](masters_bioinf_80.png)

</details><br>
-->


**Well done! now you have the general idea of databases and general tools used in sequence bioinformatics**

***
### Home: [Next Generation Sequencing Analysis with clinical applications](https://github.com/bcfgothenburg/HT21/wiki/Next-Generation-Sequencing-Analysis-with-clinical-applications) 
***

_Developed by Marcela Dávila, 2021._

