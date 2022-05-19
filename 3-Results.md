Main results and figures.

# Read quality is acceptable

FastQC assessment of the project reads were similar in between samples and paired ends, examples are shown.

None of the raw reads were flagged for poor quality. The reads were dominantly overrepresented by adapter and primer sequences.

Trimmed reads show a generally good quality of the reads.

![RR4342129_1 paired trimmed_fastqc per base quality](https://user-images.githubusercontent.com/25792353/161603031-a6d903b7-f45b-4d2a-b6ae-2819a1e56c5f.png)
_RR4342129_1.paired.trimmed_fastqc per base quality of trimmed DNA reads_

The per sequence GC content is spread over the convolution of the population GC distribution and the sequencing method sensitivity distribution with a resulting broad peak. This could be taken as further evidence of a generally good read quality.

![RR4342129_1 paired trimmed_fastqc per_sequence_gc_content](https://user-images.githubusercontent.com/25792353/161607514-3489de02-f5d5-4fff-b5f1-16aaca11e62c.png)
_RR4342129_1.paired.trimmed_fastqc per_sequence_gc_content of trimmed DNA reads_

Further trimming the DNA reads with the standard trim method which has both adapter trimming and quality trimming was deemed unproblematic. It is generally recommended that the RNA reads should be trimmed as well, which allowed us to compare the results before, after and against the trimmed DNA reads.

After trimming the samples had 24.95 % - 32.38 % of input reads dropped. The expectation from the initial quality analysis was that the two samples were not too dissimilar, and the trim report and the trim result confirmed it. In general the trimming tightened the quality and length distributions.

The main difference between trimmed RNA and trimmed DNA samples is that resulting reads have overrepresented and duplicated sequences. Contamination, residual adapter sequences and transcript activity can account for that.

![per_base_quality](https://user-images.githubusercontent.com/25792353/162052809-234fcfbf-c8c0-42ef-a0fe-0407245a1faf.png)

_RR4342137.paired.trimmed_1P_fastqc per base quality_

![per_sequence_gc_content](https://user-images.githubusercontent.com/25792353/162053762-096cce24-c402-41ac-99e7-f66704546ab0.png)

_RR4342137.paired.trimmed_1P_fastqc per_sequence_gc_content_

# Assembly could be improved
After trimming and quality control we can proceed to DNA paired-end read assembly. Megahit is an assembler that iterates over several k-mer lengths and is considered the most efficient de novo assembler.

Since the chosen assembly process is iterative it generates a progressive set of k-mer files with contig fasta and bubble information, as well as a top level final contigs fasta file where some short contigs have been filtered out. All of these can be converted by the package megahit_toolkit to fastg files for visualization. The log reports some basic statistics, that were both comparable to the Megahit example of an assembly and between samples. 

The assembly following evaluation was done in metaQUAST, which produce reports including alignment with reference genomes. Contig graphs was visualized in Bandage. Due to samtool pipeline issues, later solved, study of read recruitment back to the indexed assembly of contigs sequences was pushed to the annotation stage. But a depth file was generated from sorted bam file and showed that read back contigs had fair to good coverage at a depth of tens of reads.

The main output is the table summary heatmap. Of interesting figures we can look at the read recruitment curve, the sample GC content comparison and an example of an Icarus reference alignment plot.

![220413_metaquast_results_table_1](https://user-images.githubusercontent.com/25792353/163604296-49a55504-cc44-4e7d-bab0-e57437dec988.PNG)
![220413_metaquast_results_table_2](https://user-images.githubusercontent.com/25792353/163604320-502e3933-39d1-4db4-8bd2-3ebb974ee844.PNG)

_Results table_


![220413_metaquast_cumulative length](https://user-images.githubusercontent.com/25792353/163599724-4c59a8d6-ba08-4952-9bfa-3750e7f1bfd3.PNG)

_Contig cumulative length_


![220413_metaquast_GC_content](https://user-images.githubusercontent.com/25792353/163599958-df31c0ba-cde7-4783-92c0-a73524c37381.PNG)

_GC content_


![220413_metaquast_Alcanivorax_pacificus_W11_5](https://user-images.githubusercontent.com/25792353/163601330-4d2093c5-e46f-49c2-9423-9705f9a6f750.PNG)

_Icarus alignment plot of Alcanivorax pacificus W11 5, RR4342129 top, RR4342133 bottom_

To evaluate the assembly we would like to have a simple measure of its contiguity as well as its likelihood. The N50 sizewas in the 1000-2000 range of both assemblies, which are neither good nor bad.

A simple likelihood measure is the number of correctly aligned reads, naively correlating to the amount of information that is explained. Here we can see that the oxic sample RR4342129 is much likelier to reflect reality than the hypoxic sample RR4342133, likely because the latter was individ poor. The number of misassemblies in the oxic sample is not an order of magnitude of mismatches per aligned length from other assemblies.

As comparison the paper reports having 303 contigs were over 50 kbp while the smaller assembled set of samples here have 56 contigs over 50 kbp, and while they have a largest contig around 495 kbp these assemblies have 266 kbp. At this stage we were running the same raw data through much the same software analysis, so the remaining differences here can be assigned to their better filtering.

The D1 oxic sample is about an orer of magnitude better on many quality measures compared to the D3 hypoxic sample. Our sample may be heterogeneous and with organism variants not everywhere sequence close to the references sequence set.

To avoid uneccesary clutter without having to insert a downsampling the smaller final assembly contigs files from Megahit used to visualize them. The contig traversal graphs are fairly well resolved, apart from the largest contig in the information poor assembly that looks like a chimera, possibly caused by a recent transposon event.

![220410_RR4342129_dna_assembly final_contig_graph](https://user-images.githubusercontent.com/25792353/163608150-805e6f32-6275-4b6c-8f61-bee4192f228b.PNG)

_RR4342129 assembly final contig traversal graph_


![220410_RR4342133_dna_assembly final_contig_graph](https://user-images.githubusercontent.com/25792353/163608326-4fa1e226-bb3b-434d-b542-20e0531c16ea.PNG)

_RRR4342133 assembly final contig traversal graph_

# Binning quality varies

After assembly we want to label the assembled contigs according to organism by binning them. This should give us some degree of representation of their genomes. MetaBAT is software for metagenome binning that has good performance, and using tetranucleotides it gets what has been found to be distinctive compositional differences for binning and by using coverage depth it gets an informative proxy for abundance making each bin unique.

Eaxh sample had ~ 160,000 contigs before binning and ~ 10,000-20,000 contigs after. The resulting contig sum would match an average of several tens in coverage which we see in the coverage files. With the oxic sample assembly being better it could putatively have better average coverage so fewer binned contigs in proportion which is what we see.

As a comparison the paper recovered 76 genomes in 6 samples against our 57 genomes in 2 samples.

CheckM uses lineage-specific marker genes to do the estimates instead of universal ones, but group them to provide a set of independent evidences [24]. The marker sets were identified by single-copy presence in ≥ 97% of descendent genomes, which means absence is an estimate of incompleteness and multi-copy presence of contamination. To try to eliminate cases of multiple-copy genes from closely related strains or species a measure of strain heterogeneity based on Average Amino Acid Identity (AAI) is used. The paper has evaluated their method to be robust in prokaryotes to > 70 % incompleteness and < 10% contamination, so values inside that range can be compared at that clustering level of the marker sets but not outside that range.

The RR4342129 sample assembly has 2 near complete and 11 partial bins. It has 7 bins with no detectable and 6 bins with high or very high contamination. The RR4342133 sample assembly has 7 near complete and 12 partial bins. It has 6 bins with no detectable and 5 bins with high or very high contamination.  What appears to be incomplete bins from the marker set can be caused by binning eukaryotes or plasmids. 

From our binned 57 genomes we have a reduced set of 8 more or less complete and uncontaminated genomes in the D1 oxic and 17 in the D3 hypoxic sample. 

# Annotation was comparable

Prokka was used to annotate each bin features in Prokka for both the default kingdom Bacteria and for the kingdom Archaea. Most interesting for this project is summary reports in text files, nucleotide fasta files for all the predicted transcripts, protein fasta files for the CDS transcripts and tab separated files for the annotation of the predicted transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA). Since we don't do eukaryotes we don't have problems with introns and transcript variants but it remains likely that housekeeping genes are more reliable annotations.

Typical annotations had ~ 1000 genes per bin, which under the sampling hypothesis gives a gene number ~ 180,000 comparable to the paper total of 140,347 genes, which unfortunately is the level of comparison detail without making the exact taxonomic identifications as they have for the new organisms they concentrate on after their preliminary analysis. For instance, they identify rRNA through CheckM instead. 

The differences in COG annotations between Archaea and Bacteria is naturally stark.

# Phylogenetics looks promising

The coarse phylogenetic trees that were produced by CheckM supplementary commands on lineage-specific marker genes were run through a local analysis using FigTree. Since all support values are identical 1 it was impractical to collapse the tree, but instead the cladogram setting was cropped to produce schematic trees which can be rooted in the Archaea outgroup.

| RR4342129 checkm tree  | RR4342133_checkm tree |
| ------------- | ------------- |
| ![220501 RR4342129_checkm tree crop](https://user-images.githubusercontent.com/25792353/166155907-bd973fab-8d82-4fe9-b589-441f339abc1d.png)  | ![220501 RR4342133_checkm tree crop](https://user-images.githubusercontent.com/25792353/166155980-c0de2512-1bfb-4392-8ee6-bdd15ad7f613.png)  |

Despite the different sample locations the trees reflect the marker gene sets but the hypoxic sample appears to show more branching complexity.

Since the produced protein sequences are the same, choosing any partition between Archaea and Bacteria annotations should give the same result PhyloPhlAn, which was checked after running a project clean. Each tree had 3198 unique proteins out of 3230 provided and 6 bad splits out of 3195 used alignments. The worst delta-Log Lk likelihood is 0.752, which is higher than the ideal but not catastrophically so.

The annotated bins contains 13 clusters of bins across the tree, 8 of which contains both samples. Since 1 cluster is a potentially long branch attraction between a low imputed confidence bin and incomplete high imputed confidence bins it will be disregarded here. But it seems while the binning was problematic the placement can correct for some of that. The remaining 12 clusters are fairly coherent annotated and listed below with majority annotation or at least plausible guesses.

| Sample | Annotation |
| ------------- | ------------- |
| RR4342133 | d__Bacteria.p__Proteobacteria.c__Gammaproteobacteria.o__?.f__?.g__?.s__?.t__? |
| RR4342133 | d__Bacteria.p__Proteobacteria.c__Gammaproteobacteria.o__?.f__?.g__?.s__?.t__? |
| RR4342129 | d__Bacteria.p__Proteobacteria.c__Betaproteobacteria.o__Burkholderiales.f__Burkholderiaceae.g__Burkholderia.s__pseudomallei.t__? |
| RR4342129 | d__Bacteria.p__Proteobacteria.c__Gammaproteobacteria.o__?.f__?.g__?.s__?.t__? |
| RR4342129/133 | d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__Nitrosopumilales.f__Nitrosopumilaceae.g__?.s__?.t__? |
| RR4342129/133 | d__Bacteria.p__Planctomycetes.c__Planctomycetacia.o__Pirellulales.f__Pirellulaceae.g__?.s__?.t__? |
| RR4342129 | d__Bacteria.p__Cyanobacteria.c__Synechococcophycidae.o__Synechococcales.f__Synechococcaceae.g__?.s__?.t__? |
| RR4342133 | d__Bacteria.p__Actinobacteria.c__Actinobacteria.o__?.f__?.g__?.s__?.t__? |
| RR4342129/133 | d__Bacteria.p__Actinobacteria.c__Actinobacteria.o__Actinomycetales.f__?.g__?.s__?.t__? |
| RR4342129/133 | d__Bacteria.p__Actinobacteria.c__Actinobacteria.o__?.f__?.g__?.s__?.t__? |
| RR4342129/133 | d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__Nitrosopumilales.f__Nitrosopumilaceae.g__?.s__?.t__? |
| RR4342129/133 | d__Bacteria.p__Proteobacteria.c__Gammaproteobacteria.o__?.f__?.g__?.s__?.t__? |

We can confidently assume Thaumarchaeota (Nitrosopumilales) exists in both samples, as well as Gammaproteobacteria and Planctomycetes despite that they are found in the Archaea annotation setting. One bin was present in two clusters and a potential cause is implied by the Bandage analysis which revealed large contig chimeras where relatively short overlapping sequences with high coverage remain unresolved.

As a sanity check, the paper S1 tree contains these labels as well, including a single Bacteria Planctomycetes Planctomycetia Planctomycetales Planctomycetaceae Pirellula staleyi DSM 6068 with high support values.

# Expression is a strong hypothesis

A powerful way to know more about a sampled metagenomic community is to align transcript reads against aligned bin contigs. Since we study prokaryote communities the BWA-MEM combined with the samtool package is a software that works fast on Illumina reads.

The read statistics spread as one could expect between parts of percent to several percent over the tens of bins in each sample.

More detailed read counting was done with the Python package HTSeq, combining the Prokka genomic features files with the indexed BAM files.

In most bins single reads were found that did not have an aligned mate, but a few bins and especially the unbinned problematic contigs had several thousands such reads. The counts varied between 0 or 1 for most annotated genes and several tens for some which could be expressing. With such low counts we can't easily or at all tell statistically significant differences between samples. 

About half of the aligned reads mapped to genes in these dense genomes prokaryote contigs. The remaining reads can be non-annotated genes, random matches, et cetera.

Visualization of the mapping was done using the bam and bam bai index files against the contig fa nucleotide sequence files with a locally installed IGV package. The example shows a zoomed in part of the bin genome where the upper track is the read count and the lower is the mapped reads, with colors indicating variants and gaps and strengthening the hypothesis of found expression in a metagenomic sampled population.

![RR4342129_bin_1_mapped_reads](https://user-images.githubusercontent.com/25792353/168311850-eb03ad41-6e56-4fc0-b232-e2dea8526856.png)

_RR4342129 bin 1 mapped reads_

# Extra analyses

## Refine ID

Deep phylogenies can be elaborated on by finding new genomes such as in metagenomic samples and conversely metagenomic analyses are improved by large coverage and finer resolved trees. Due to widespread installation issues of the desired soiftware instead the plan became to refine taxonomic ID of a selected assembled genome. The largest signal in terms of bins that group together in placement is 7 bins from the hypoxic sample and 2 from the anoxic that are annotated as d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__Nitrosopumilales.f__Nitrosopumilaceae.g__?.s__?.t__? with high confidence protein fragments and short tree branches. The paper has two close leaves of a similar annotation in its 16S syntenic protein concatenation maximum likelihood tree, an Archaea Thaumarchaeota Nitrosopumilales Nitrosopumilaceae Nitrosopumilus sp. MY1 MY1 with 100 % support and an Archaea Thaumarchaeota Nitrosopumilales Nitrosopumilaceae Candidatus Nitrosopumilus koreensis AR1 with 100 % support. The NCBI database [1] contains several whole genomes from these and related taxons and the bin set contains some high confidence annotated fragments of some of them. Therefore it is feasible to improve the resolution around these bins to test that the annotation is correct and to see if we can resolve it better.

A test Blastp [33] protein local alignment with the RR4342129 bin 2 L3 resulted in a lucky support of Nitrosopumilus as well as a refinement since the top hit at 100 % identity came from a similar metagenome study of nitrification by Thaumarcheota in the same geographical area. After exclusion of incomplete genomes the concatenation contained 5 bins, 4 Nitrosopumilus, 3 other Thaumarchaeota and 1 Methanobrevibacter outgroup. To accommodate gaps the alignment was done with MAFFT L-INS-i and with a good alignment a simple NJ guide tree with 100 bootstraps to estimate support was produced by the site post-processing software.

The concatenation agree with good support that the oxic D1 sample RR4342129 bin 2 places close to Nitrosopumilus sp. and is related to a hypoxic D3 sample RR4342133 bin. Of the remaining bins the simple tree does not resolve the placement well but 4 of the 5 bins are attracted to the  Nitrosopumilus taxon.

![image](https://user-images.githubusercontent.com/25792353/169111121-6aa5fd0b-dd8f-4b29-b24b-512897961752.png)

_Guide tree with bin placement among closely related Archaea. The NJ tree was produced with support values from 100 bootstraps._

## Refine annotation

Based on the refined ID two selected bins that represent the D1 oxic respectively D3 hypoxic sample while clustering together in the tree was run through eggNOGmapper. The functional annotations for both bins show several proteins that are involved in use of ammonia as nitrogen source.

Both the refined ID and refined annotation were supported by species descriptions. They are very common while playing a huge role in the nitrogen cycle and can survive with minimal resources, including the possibility that they generate oxygen during hypoxia. 

# References
https://github.com/TorbjornLarsson/GenomeAnalysisVT2022/wiki/2-Materials-and-methods#references