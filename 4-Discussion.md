Summary and improvements discussion

# Workflow summary

We need to assess the data and its quality of the data before further processing. In the paper several passes of filtering out low quality DNA reads were done at the trimming. This also allow for checking GC content, where a broad peak could be taken as further evidence of good quality. 

Trimming the RNA reads is generally recommended. The correct adapter to trim paired-end reads against can be fetched from the Trimmomatic git. In general the trimming thightens the quality and length distributions as we expected the trimming software to do.

After trimming and quality control we can proceed to DNA paired-end read assembly. Assembly is often analyzed as a graph problem of traversal. The traversal graphs can be visualized. Due to the assembly sizes the project run into repeated memory issues before an improved samtools pipeline was made.

The metagenome assembly evaluation tool generates metrics and various visualization on read coverage and contig alignments based on databases such as the default SILVA 16S rRNA database. Of interesting figures we can look at the read recruitment curve and the sample GC content comparisons. Most assemblies will have many small contigs because of sequencing errors or other artifacts so number of contigs and non-skewed size distribution measures can be misleading estimates of contiguity. A better measure is the N50 size, the minimum contig length in the set of contigs that comprise over half the assembly, which is a weighted median contig size. A simple likelihood measure is the number of correctly aligned reads, naively correlating to the amount of information that is explained. 

After assembly we want to label the assembled contigs according to organism by binning them. This should give us some degree of representation of their genomes. Useful bins would be estimated against completeness and contamination, using Lineage-specific marker genes to do the estimates.

Annotation will give annotation of the predicted transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA) for each bin. Since we don't do eukaryotes we don't have problems with introns and transcript variants but it remains likely that housekeeping genes are more reliable annotations.

For phylogenetic placement choosing any partition between Archaea and Bacteria annotations should give the same result, which was checked after running a project clean.

A powerful way to know more about a sampled metagenomic community is to align transcript reads against aligned bin contigs.

The read statistics spread as one could expect between parts of percent to several percent over the tens of bins in each sample. One benefit of studying the prokaryotic genomes is that the genomes are dense and for the genes without splice variants that combine to degrade the mapped read counts.

To get more detailed information about gene expression we can count the reads that map to genes. But With low counts we can't easily or at all tell statistically significant differences between samples. 

About half of the aligned reads mapped to genes in these dense genomes prokaryote contigs. The remaining reads can be non-annotated genes, random matches, et cetera.

A selected assembled genome was used to refine taxonomic ID. Syntenic genes and mapped alignment was used to make sure of a tree. A simple NJ guide tree with 100 bootstraps to estimate support was produced.

Functional annotations were improved to show annotations of protein function.

# Biology summary

Both oxic and hypoxic sample had good, close alignments in the guide tree while they clearly were not identical. The placements provided a geolocation to the general area.

Refined annotation was made in eggNOGmapper. The taxon name name hinted at nitrogen metabolism and annotation had several ’uses ammonia’.

The project opened an inadvertent black box since the time hadn't allowed much context checking. Nitrosopumilus maritimus, related to the Nitrosopumilus sp. annotation, is extremely common and important for nitrogen cycle. It was the first isolated Thaumarchaeota, and is among the smallest identified organisms.

![Nitrosopumilus_maritimus](https://user-images.githubusercontent.com/25792353/169308880-2c22b32e-070b-4333-8697-79efcb65b767.png)

# Pipelines and scripts improvements

Github has implemented two-way and NCBI commercial 3d party login procedures.

The samtool pipeline and the awk/sed concatenation scripts were improved. The latter can be refined to assemble heterogeneous FASTA files from listings of their annotations.