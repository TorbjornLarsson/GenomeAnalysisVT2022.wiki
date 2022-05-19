# Genome Analysis VT2022

## Overview

### Goals
* The project aim for expression data on functional roles in a metagenome assembly [1], under the constraints and with advice in the course manual [2].
* If there is time, test new vertically inherited gene set for phylogeny by merging into database.

### Questions and hypotheses
* How will running a metagenome subset turn out? Any attempt to early answer depends on heterogeneity. Using abundance profiling is hard. But we could assume ecological pockets (which is also one of the hypotheses of the paper). Then sample coverage goes as volume. A rough estimate will go as number or samples, so we can expect 2/6 or 1/3 the number of identified species. The paper identified 20 of the bins.
* The paper use cellular DNA/RNA after lysis. We could possibly look for plasmids, transposons, or viruses. It would be possible but hard.

## Timeline of Major Events
The course is 2 months long.
* Based on runtime estimates the basic analysis - until expression - should be finished after 60 % of the allocated time, at the end of April. Some evaluations may be run in parallel with the next analysis. The Date analyses comes from cuts, with Expression ended at 60 % of total time. The plan fulfill the deadlines [2].
* Presentation uploaded to Studium latest on Wednesday 18th May.

![220401~2](https://user-images.githubusercontent.com/25792353/161271731-30b213d1-68cb-4b41-93d4-73a7ef7f20b6.PNG)

## Data

### Type of biological data
* We will use soft links to an annotated data folder.
* rRNA was subtracted from total RNA, mRNA was reverse transcribed to cDNA.
* DNA is trimmed, RNA is not trimmed.
* 2 samples, differential dead zone/not dead zone samples.

### Type of sequencing data
* DNA and RNA were sequenced separately, with Illumina HiSeq 2000.
* 100 bp, paired-end reads (180 bp insert size).

## Type of metadata
* Sample accession and type
* Software versions and default parameters

## Analyses
Workflow

![220508 Project workflow](https://user-images.githubusercontent.com/25792353/167295171-ed3f5611-5700-49f0-b078-db7cc07f536a.png)

### Basic analyses 
These end with expression analysis to fulfill the project aim. Phylogenetic placement informs annotation (and vice versa), but the analyses can proceed in parallel depending on resources. Analysis of expression levels is done in BWA, we have no splicing and no read counting for differential analysis due to insufficient resolution.

### Extra analyses 
These can be done separately as time allows, and run in parallel depending on resources.
* Abundance of bins is quantified with RPKM (reads per kilobase per million) normalization. Uses BWA.
* Comparative genomics of bins is done with abundance profiling. Communities should be normalized by taking the size of the genome into account [3]. Uses BWA.
* Refine ID of bins can be done with Blast, perhaps using a gANI (genome-wide average nucleotide identity) pipeline [4]. A method to try is to augment the Phyloplan database with newly identified vertically evolving genes [5].

## Project Organization

![220502_corrected_simplified_folder_structure](https://user-images.githubusercontent.com/25792353/166432546-fa840738-9538-4cf5-b3c8-30c6bdbd89b1.PNG)

## Potential Benefits

Besides its educational value, we will learn how robust the methods are.

## Ethical, Legal, and Social Issues

This is an open source project based on data from an open access article distributed under the terms of the Creative Commons Attribution 4.0
International license.

## References
1. Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico “dead zone”. J. Cameron Thrash, Kiley W. Seitz, Brett J. Baker, Ben Temperton, Lauren E. Gillies, Nancy N. Rabalais, Bernard Henrissat, Olivia U. Mason. mBio Vol. 8, No. 5.
https://journals.asm.org/doi/10.1128/mBio.01017-17
2. Student Manual 2022.
3. Current challenges and best-practice protocols for microbiome analysis. Richa Bharti, Dominik G Grimm. Briefings in Bioinformatics, Volume 22, Issue 1, January 2021, Pages 178–193, https://doi.org/10.1093/bib/bbz155.
4. https://github.com/grimmlab/MicrobiomeBestPracticeReview
5. Metagenomic assembly through the lens of validation: recent advances in assessing and improving the quality of genomes assembled from metagenomes. Nathan D Olson, Todd J Treangen, Christopher M Hill, Victoria Cepeda-Espinoza, Jay Ghurye, Sergey Koren, Mihai Pop.
Briefings in Bioinformatics, Volume 20, Issue 4, July 2019, Pages 1140–1150, https://doi.org/10.1093/bib/bbx098.
6. Abundance profiling of specific gene groups using precomputed gut metagenomes yields novel biological hypotheses.
Konstantin Yarygin, Alexander Tyakht, Andrey Larin, Elena Kostryukova, Sergei Kolchenko, Vilgelm Bitner, Dmitry Alexeev. PLOS One.
https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0176154
7. JSpeciesWS: a web server for prokaryotic species circumscription based on pairwise genome comparison. Michael Richter, Ramon Rosselló-Móra, Frank Oliver Glöckner, Jörg Peplies. https://academic.oup.com/bioinformatics/article/32/6/929/1744508?login=true
8. An estimate of the deepest branches of the tree of life from ancient vertically-evolving genes. Edmund R. R. Moody, Tara A. Mahendrarajah, Nina Dombrowski, James W. Clark, Celine Petitjean, Pierre Offre, Gergely J. Szöllősi, Anja Spang, Tom A. Williams. https://elifesciences.org/articles/66695.pdf

## Project log
* 220330 Made symbolic links to data repository. Tested and ran FastQC preprocessing with latest FastQC module not in development, from the command line.
* 220401 Added detail to timeline and checked that it could fulfill the deadlines.
* 220403 Uploaded SRA accession metadata on .csv format, the first analysis code and the analysis results.
* 220405 Trimming is done, code and data uploaded.
* 220410 Assembly is done, code and data uploaded.
* 220413 MetaQUAST assembly evaluation finished.
* 220415 MetaQUAST and Bandage information reviewed. Updated wiki.
* 220424 Binning is done. Erased large intermediary data files. Updated wiki. Uploaded changes.
* 220429 Binning evaluations is done. Updated wiki. Uploaded changes.
* 220430 Annotation is done.
* 220607 Placement is done. Uploaded changes for both annotation and placement. Updated wiki.
* 220514 Expression is done. Uploaded changes for both annotation and placement. Updated wiki.
* 220518 RefineID done. Uploaded. Updated wiki.
* 220518 Refine annotation done. Uploaded. Updated wiki.
* 220519 Added Results and Discussion content.