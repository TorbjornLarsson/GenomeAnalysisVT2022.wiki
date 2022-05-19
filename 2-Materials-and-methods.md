Here each analysis will get explanations on methods, the results, and short discussions as the project proceeds.

# Preprocessing

## Data collection
Data was gathered from the project archive and the SRA accession metadata from the NCBI archive [1].

## Read quality assessment 
We need to assess the data and its quality of the data before further processing. In the paper several passes of filtering out low quality DNA reads were done at the trimming, and since we receive already trimmed reads we must check that we have sufficient quality.

The paired _1 and _2 reads, whether DNA trimmed reads or RNA raw reads, fastq format files comes with rows of sequencing pipeline base caller base base calls and estimates of the Illumina sequencer base calling quality. The quality estimates are ASCII coded values of Phred quality scores. 

Files of this format can be run through software such as FastQC [2] which provides a set of analyses of the quality of such short read information. This was a first fast run while setting up the project and no multiple threads or batch script were run.

```
fastqc [paired read file].fastq.gz -o [result folder]/
```

The analysis results in a html file as well as a zip file which includes a data report text file. The reads were similar in between samples and paired ends, examples are shown.

### Raw RNA reads

![RR4342137 1_fastqc_per_base_quality](https://user-images.githubusercontent.com/25792353/161604202-b021f54a-3c4b-4535-b050-ba3179c8d4a2.png)
_RR4342137.1_fastqc per base quality_

None of the raw reads were flagged for poor quality. Since they are contaminated by primer and adapter sequences which will be trimmed in the next pre processing step we can't say much more.

The _1 reads were dominantly overrepresented by the 49 bp [base pair] AGATCGGAAGAGCACACGTCTGAACTCCAGTCACATCACGATCTCGTATG TruSeq Adapter sequence.
This is then the 3' sequence end [3].

The _2 reads were dominantly overrepresented by the 50 bp AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCC Illumina Single End PCR Primer 1 sequence.

### Trimmed DNA reads

![RR4342129_1 paired trimmed_fastqc per base quality](https://user-images.githubusercontent.com/25792353/161603031-a6d903b7-f45b-4d2a-b6ae-2819a1e56c5f.png)
_RR4342129_1.paired.trimmed_fastqc per base quality_

The trimmed reads show a constant per base sequence content after the first 8 bp, attesting to a generally good quality of the reads. Here we can study the GC content of the samples. 

![RR4342129_1 paired trimmed_fastqc per_sequence_gc_content](https://user-images.githubusercontent.com/25792353/161607514-3489de02-f5d5-4fff-b5f1-16aaca11e62c.png)
_RR4342129_1.paired.trimmed_fastqc per_sequence_gc_content_

The per sequence GC content is spread over the convolution of the population GC distribution and the sequencing method sensitivity distribution, which is likely the dominant reason why we see several peaks in a broad region. This could be taken as further evidence of a generally good read quality.

## Trimming
Trimming is not trivial with balances between quality and downstream analysis time [4]. 

Before we proceed we should first assess if the project quality would be affected by further trimming the DNA reads. Running the suggested trimming software Trimmomatic [5] uses a window based algorithm aimed at cutting at the 3' read end [6]. The standard trim method which has both adapter trimming and quality trimming should suffice in most cases, so there is no obvious problem here.

We should also ask if trimming the RNA reads is necessary. Mapping software can for some purposes do without [7]. But it is generally recommended [8] and it will will be educational to trim the RNA reads and compare the results before, after and against the trimmed DNA reads.

Since the sequencing was done in a Illumina HiSeq 2000 chemistry the correct adapter to trim paired-end reads against would be the TruSeq3-PE [9], which is also the overrepresented sequence in the raw reads. To save time the adapter was fetched from the Trimmomatic git [10].

The code below shows the Trimmomatic call in the bash script. By comparing the quality reports it became obvious that the resulting _1/2P output files correspond to the DNA paired.trimmed DNA reads.
 
```
trimmomatic PE -version -threads 2 -trimlog /home/tola2495/GenomeAnalysisVT2022/analyses/01_preprocessing/rna/02_trimming/RR4342137trimLogFile -summary /home/tola2495/GenomeAnalysisVT2022/analyses/01_preprocessing/rna/02_trimming/RR4342137statsSummaryFile \
/home/tola2495/GenomeAnalysisVT2022/data/raw_data/rna_untrimmed/RR4342137.1.fastq.gz /home/tola2495/GenomeAnalysisVT2022/data/raw_data/rna_untrimmed/RR4342137.2.fastq.gz -baseout /home/tola2495/GenomeAnalysisVT2022/data/trimmed_data/rna/RR4342137.paired.trimmed.fq.gz \
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:20 TRAILING:20 SLIDINGWINDOW:4:20 MINLEN:50 AVGQUAL:20 MAXINFO:50:0.5
```

Filter sequence is in order of the options, the adapter trim [ILLUMINACLIP] is followed by cutting bases of the start [LEADING] and end [TRAILING] of the read if below a threshold quality which is followed by an 5'-3' sliding trimming window [SLIDINGWINDOW] analysis targeting the 3' end before final trim. Those parameters as well as the following MINLEN, AVGQUAL threshold and MAXINFO adaptive quality trimming parameters were set analogous to the paper trimming by resulting length and quality of the read.

RR4342137statsSummaryfile shows that 24.95 % of the 1304686 input reads were dropped, and RR4342139statsSummaryfile shows that 32.38 % of the 1213040 input reads were dropped. 

### Trimmed RNA reads
The expectation from the initial quality analysis was that the two samples were not too dissimilar, and the trim report and the trim result was as expected.

![per_base_quality](https://user-images.githubusercontent.com/25792353/162052809-234fcfbf-c8c0-42ef-a0fe-0407245a1faf.png)

_RR4342137.paired.trimmed_1P_fastqc per base quality_

![per_sequence_gc_content](https://user-images.githubusercontent.com/25792353/162053762-096cce24-c402-41ac-99e7-f66704546ab0.png)

_RR4342137.paired.trimmed_1P_fastqc per_sequence_gc_content_

In general the trimming has tightened the quality and length distributions as we expected the trimming software to do.

The main difference to the trimmed DNA samples is that resulting reads have overrepresented and duplicated sequences. This should be remaining rRNA contamination that wasn't removed by Ribo-Zero kit treatment. There is also residual adapter sequences indicating that despite the hard trimming there are remaining quality issues compared to the DNA reads. Those residuals are mostly prominent in the unpaired read samples, likely deriving from chimeric reads, and should not be a problem. Possibly we have transcript activity as well.

The initially more heterogeneous and later more chemically treated RNA reads cannot be expected to have as good quality as the DNA reads. A remaining question is how much the hard trimming has biased the result for any abundance analyses that may follow. It would likely take a more comprehensive work than allotted time allows to explore the quality effects.

# DNA assembly
After trimming and quality control we can proceed to DNA paired-end read assembly. An assembly breaks down into scaffolds of oriented, ordered and distance assigned contigs, signifying a single sequence. Ideally they consist of unitigs, in turn consisting of overlapping reads consistent with remaining data.

Assembly is often analyzed as a graph problem of traversal. If reads are then decomposed into k-mers we again have a complex balance, now between long and short k-mers. Long k-mers simplifies graph nodes and tend to result in larger contigs. And short k-mers can overlap at small read coverage so tend to result in an assembly under such conditions.

Megahit [11] is an assembler that iterates over several k-mer lengths and is considered the most efficient de novo assembler [12]. It also reconsiders discarded k-mers for low coverages so could possibly better resolve low abundances. The k-mer list should cover overlaps of the hard trimmed read cutoff length [50 bp] as well as the sequenced length [100 bp]. As a sanity check the paper [13] uses a similar assembler IDBA-UD with a k-mer list 65, 75, ..., 105.

A feature of metagenome assemblers such as metaSPAdes is that they contain a error correction step. This can be achieved by estimating a k-mer coverage spectrum and k-mer modifications to lower the mismatches of the assembly [14]. It is possible to use metaSPAdes to perform this before running Megahit but it is time consuming [15].

The code below shows the Megahit call in the bash script. Two threads were used, the --kmin-1pass option reduces memory usage and analysis time and the k-mer list is as described above.

```
megahit -t 2 --kmin-1pass --k-list 65,75,85,95,105 \
-1 /home/tola2495/GenomeAnalysisVT2022/data/trimmed_data/dna/RR4342129_1.paired.trimmed.fastq.gz \
-2 /home/tola2495/GenomeAnalysisVT2022/data/trimmed_data/dna/RR4342129_2.paired.trimmed.fastq.gz \
-o /home/tola2495/GenomeAnalysisVT2022/analyses/02_dna_assembly/01_megahit/220410_RR4342129_dna_assembly.megahit_asm # 2 paired-end libraries

megahit -t 2 --kmin-1pass --k-list 65,75,85,95,105 \`
-1 /home/tola2495/GenomeAnalysisVT2022/data/trimmed_data/dna/RR4342133_1.paired.trimmed.fastq.gz \`
-2 /home/tola2495/GenomeAnalysisVT2022/data/trimmed_data/dna/RR4342133_2.paired.trimmed.fastq.gz \`
-o /home/tola2495/GenomeAnalysisVT2022/analyses/02_dna_assembly/01_megahit/220410_RR4342133_dna_assembly.megahit_asm # 2 paired-end libraries
```
## Assembly result
Since the assembly is iterative it generates a progressive set of k-mer files with contig fasta and bubble information, as well as a top level final contigs fasta file where some short contigs have been filtered out. All of these can be converted by the package megahit_toolkit to fastg files for visualization. The log reports some basic statistics:
  
> 220410_RR4342129_dna_assembly.megahit_asm
Run time 02:17:02
161952 contigs, total 123859441 bp, min 200 bp, max 131335 bp, avg 764 bp, N50 824 bp

> 220410_RR4342133_dna_assembly.megahit_asm
Run time 03:08:09
166148 contigs, total 150487838 bp, min 200 bp, max 266140 bp, avg 905 bp, N50 1156 bp

There are no ambiguous "N" letters in the two assemblies.

These results are both comparable to the Megahit example of an assembly [16] and between samples. We can therefore proceed with this assembly for evaluation. 

## Assembly evaluation
Suggested protocol [12] and Megahit instructions suggest the following evaluation:
* Run metaQUAST, which produce reports and Icarus plot files that show how the assembly aligns with reference genomes.
* Visualize contig graphs using Bandage [17].
* Calculate the read coverage per contig and extract unassembled reads. It can be done using BBMap and samtools [16]. This will do read recruitment back to the assembly of indexed contigs sequences to create sam and bam files. The generated bam file can be used in IGV/IGB viewer for checking the alignment statistics. However due to the assembly sizes the project run into repeated memory issues and bam files had to be consecutively erased so comparisons will be pushed to the annotation stage. But a depth file is generated from sorted bam file, which is then used for binning. This is a common sanity check, and it was briefly studied instead. Read back contigs had fair to good coverage at a depth of tens of reads. At binning evaluation we will get another set of coverage files to compare with.

### MetaQUAST

The metagenome assembly evaluation tool MetaQUAST, part of the QUAST package [18], generates metrics and various visualization on read coverage and contig alignments based on databases such as the default SILVA 16S rRNA database.

The code below shows the MetaQUAST call in the bash script. Two threads were used, the -L option take assembly names from their parent directory names, and the --circos draw Circos plot version of Icarus data.

```
metaquast.py -t 2 -L --circos -o /home/tola2495/GenomeAnalysisVT2022/analyses/02_dna_assembly/02_metaquast \
/home/tola2495/GenomeAnalysisVT2022/analyses/02_dna_assembly/01_megahit/220410_RR4342129_dna_assembly.megahit_asm/final.contigs.fa \
/home/tola2495/GenomeAnalysisVT2022/analyses/02_dna_assembly/01_megahit/220410_RR4342133_dna_assembly.megahit_asm/final.contigs.fa
```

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

To evaluate the assembly we would like to have a simple measure of its contiguity as well as its likelihood before we proceed to binning [12]. 

Most assemblies will have many small contigs because of sequencing errors or other artifacts so number of contigs and non-skewed size distribution measures can be misleading estimates of contiguity. A better measure is the N50 size, the minimum contig length in the set of contigs that comprise over half the assembly, which is a weighted median contig size. The 1000-2000 range of both assemblies are neither good nor bad.

A simple likelihood measure is the number of correctly aligned reads, naively correlating to the amount of information that is explained. Here we can see that the oxic sample RR4342129 is much likelier to reflect reality than the hypoxic sample RR4342133, likely because the latter was individ poor. The number of misassemblies reflects that since the oxic sample is not an order of magnitude of mismatches per aligned length from other assemblies [15].

As comparison the paper reports having 303 contigs were over 50 kbp while the smaller assembled set of samples here have 56 contigs over 50 kbp, and while they have a largest contig around 495 kbp these assemblies have 266 kbp. At this stage we were running the same raw data through much the same software analysis, so the remaining differences here can be assigned to their better filtering.

The main sample difference this far is that the oxic sample RR4342129 fares much better and the large covering of the top hit reference genomes reflects the above discussed larger likelihood. Consequently having genome fraction of the hypoxic sample RR4342133 of 1 % is an order of magnitude less than our other sample and typical metagenomic assemblies of datasets used to evaluate metagenomic assemblers [19]. It doesn't necessarily mean the assembly process was bad, but that our sample may be heterogeneous and with organism variants not everywhere sequence close to the references sequence set. 

### Bandage
There is no reason to go into detail on contigs when we use binning methods later. To avoid uneccesary clutter without having to insert a downsampling I purposefully used the smaller final assembly contigs files from Megahit. Those I converted to fastg graphic files and called the Bandage GUI from UPPMAX on my local machine in my code, shown below.

```
megahit_toolkit contig2fastg 105 final.contigs.fa > final.contigs.fastg
Bandage load final.contigs.fastg
Style: Double
Node segment length: 20 bp
```

The contig traversal graphs are fairly well resolved, apart from the largest contig in the information poor assembly. Its node at 97214 (in one segment) has a 860 bp length and mean mean depth of 9.72, and may possibly indicate a transposon insert. It can be interesting to keep it in mind at the annotation based on its genetic content.


![220410_RR4342129_dna_assembly final_contig_graph](https://user-images.githubusercontent.com/25792353/163608150-805e6f32-6275-4b6c-8f61-bee4192f228b.PNG)

_RR4342129 assembly final contig traversal graph_


![220410_RR4342133_dna_assembly final_contig_graph](https://user-images.githubusercontent.com/25792353/163608326-4fa1e226-bb3b-434d-b542-20e0531c16ea.PNG)

_RRR4342133 assembly final contig traversal graph_

# Binning
After assembly we want to label the assembled contigs according to organism by binning them. This should give us some degree of representation of their genomes. MetaBAT is software for metagenome binning that has good performance [20] and MetaBAT 2 does most of its own optimization [21]. It relies on contig coverage as well as a short k-mer statistics of 4 nucleotides [22]. By using tetranucleotides it gets what has been found to be distinctive compositional differences for binning and by using coverage depth it gets an informative proxy for abundance, each bin should have unique tetranucleotide frequency and depth.

Binning was done each assembly at a time in two scripts due to issues with lack of disk space. The code below shows the MetaBAT call in the bash script. Two threads were used, the -m option takes the filtered contigs lengths into consideration, and we want a verbose log as well as the unbinned contigs.
```
/sw/apps/bioinfo/MetaBat/2.12.1/rackham/runMetaBat.sh \
-t 2 \
-m 1500 \
-v \
--unbinned \
/home/tola2495/GenomeAnalysisVT2022/analyses/02_dna_assembly/01_megahit/220410_RR4342129_dna_assembly.megahit_asm/final.contigs.fa \
/home/tola2495/GenomeAnalysisVT2022/analyses/03_binning/01_metabat/220421_RR4342129_aln_sorted.bam
```

## Binning results
The RR4342129 sample assembly has 161952 contigs in final.contigs.fa and the RR4342133 sample assembly has 166148. 

The coverage files generated by BBTools and by MetaBat are fairly alike at 11684 contigs for sample RR4342129 and 16845 for sample RR4342133. The manuals indicate MetaBAT may do a better job of filtering out reads that can't be reliably placed or has errors so that clips, insertions, deletions and mismatches tend to be excluded.

The bins generated by MetaBAT has 11683 contigs in 24 bins for sample RR4342129 and 16844 contigs in 33 bins for sample RR4342133. One contig from each sample has been filtered out from the bins, likely due to some quality issues. The resulting contig sum would match an average of several tens in coverage which we see in the coverage files. With the oxic sample assembly being better it could putatively have better average coverage so fewer binned contigs in proportion which is what we see.

As a comparison the paper recovered 76 genomes in 6 samples against our 57 genomes in 2 samples.

## Binning evaluation.
Useful bins would be estimated against completeness and contamination, here by running ChecKM [23]. Before running CheckM files were renamed so that leading dots were replaced with underscore. Instead of calling the script with source of the shell €PATH the needed subshell $PATH were fully declared for each sample folder to make sure it works however used.

The code below shows the CheckM call in the bash script. Since we start with the memory intensive “lineage_wf” analysis, we use 4 cores and the flag “--reduced_tree”. We also specify the fasta file ending which is different from the assumed .faa defualt.

```
checkm lineage_wf \
 -t 4 \
 -x fa \
 --reduced_tree \
 /home/tola2495/GenomeAnalysisVT2022/analyses/03_binning/01_metabat/220422_metabat_RR4342129/final.contigs.fa.metabat-bins--unbinned \
 /home/tola2495/GenomeAnalysisVT2022/analyses/03_binning/02_checkm/220426_checkm_RR4342129

checkm lineage_wf \
 -t 4 \
 -x fa \
 --reduced_tree \
 /home/tola2495/GenomeAnalysisVT2022/analyses/03_binning/01_metabat/220422_metabat_RR4342133/final.contigs.fa.metabat-bins--unbinned \
 /home/tola2495/GenomeAnalysisVT2022/analyses/03_binning/02_checkm/220426_checkm_RR4342133
```

CheckM uses lineage-specific marker genes to do the estimates instead of universal ones, but group them to provide a set of independent evidences [24]. The marker sets were identified by single-copy presence in ≥ 97% of descendent genomes, which means absence is an estimate of incompleteness and multi-copy presence of contamination. To try to eliminate cases of multiple-copy genes from closely related strains or species a measure of strain heterogeneity based on Average Amino Acid Identity (AAI) is used. The paper has evaluated their method to be robust in prokaryotes to > 70 % incompleteness and < 10% contamination, so values inside that range can be compared at that clustering level of the marker sets but not outside that range.

The RR4342129 sample assembly has 2 near complete and 11 partial bins. It has 7 bins with no detectable and 6 bins with high or very high contamination. The RR4342133 sample assembly has 7 near complete and 12 partial bins. It has 6 bins with no detectable and 5 bins with high or very high contamination.  What appears to be incomplete bins from the marker set can be caused by binning eukaryotes or plasmids. In a more extensive project CheckM can be used as in the paper to try clean bins with high or very high contamination by a combination of methods targeting contig outliers for various measures. 

From our binned 57 genomes we have a reduced set of 8 more or less complete and uncontaminated genomes in RR4342129 and 17 in RR4342133. The software use its lineage-specific marker genes to give a ID of the bins which for these near complete bins can be useful for early evaluation. Due to the grouping over lineage descendants the ID is coarse and not to be confused with standard phylogeny methods to establish ID.

# Annotation
Originally planned to occur after phylogenetic placement, which information starts to become available after passing binning evaluation, annotation became advantageous since the available phylogenetic software is not the original version that could use contigs. Annotation will give predicted protein faa FASTA file of the translated CDS sequences which can be used instead of - or as a complement to - the more limited CheckM predictions.

Now we want to annotate each bin features in Prokka [25]. We go through each bin twice, first for default kingdom Bacteria, then for Archaea. Below is an excerpt of code for one of the four parts of the entire bash script. The option --metagenome improve gene predictions for highly fragmented genomes.

```
mkdir ~/GenomeAnalysisVT2022/analyses/05_annotation/prokka/RR4342129_Bacteria
cd ~/GenomeAnalysisVT2022/analyses/03_binning/01_metabat/220422_metabat_RR4342129/final.contigs.fa.metabat-bins--unbinned
for RR4342129_file in *.fa
do
prokka \
--metagenome \
--cpus 2 \
--prefix RR4342129_Bacteria \
--outdir ~/GenomeAnalysisVT2022/analyses/05_annotation/prokka/RR4342129_Bacteria/"$RR4342129_file" \
$RR4342129_file
done
```
Prokka is an analysis pipeline that combines several tools to give prokaryote structural as well as functional annotation that due can be used for metagenomes. It produces an ensemble of various files. Most interesting for this project is summary reports in text files, nucleotide fasta files for all the predicted transcripts, protein fasta files for the CDS transcripts and tab separated files for the annotation of the predicted transcripts (CDS, rRNA, tRNA, tmRNA, misc_RNA). Since we don't do eukaryotes we don't have problems with introns and transcript variants but it remains likely that housekeeping genes are more reliable annotations.

Typical annotations had ~ 1000 genes per bin, which under the sampling hypothesis gives a gene number ~ 180,000 comparable to the paper total of 140,347 genes, which unfortunately is the level of comparison detail without making the exact taxonomic identifications as they have for the new organisms they concentrate on after their preliminary analysis. For instance, they identify rRNA through CheckM instead. 

The differences in COG annotations between Archaea and Bacteria is naturally stark, which of course isn't the case for the hypothetical proteins that are fully uncharacterized or containing such domains. Doing targeted Blastp searches or using EggNOGmapper for complementary finding of orthologous genes is a good complement that may resolve some of these problems, however many proteins are simply still uncharacterized. Instead assessing quality of the functional annotation can be tackled in various ways from experimentally verification to mapping the structural distances for functionally coordinated genes which tend to be closer in prokaryotes.

# Phylogenetics
The coarse phylogenetic trees that were produced by CheckM supplementary commands were run through a local analysis using FigTree. A FigTree image can be downloaded from its GitHub repository and starting the program will initiate a necessary JME download if not already installed.

The code below shows the supplementary CheckM call in the bash script, the output folder is the one specified during lineage_:wf pipeline tree command. For the output -o we want the genome tree in Newick format decorated with taxonomy strings.

```
checkm tree_qa \
 -o 4 \
 --file /home/tola2495/GenomeAnalysisVT2022/analyses/04_phylogenetic_placement/220429_RR4342129_checkm.tree \
 /home/tola2495/GenomeAnalysisVT2022/analyses/03_binning/02_checkm/220426_checkm_RR4342129

checkm tree_qa \
 -o 4 \
 --file /home/tola2495/GenomeAnalysisVT2022/analyses/04_phylogenetic_placement/220429_RR4342133_checkm.tree \
 /home/tola2495/GenomeAnalysisVT2022/analyses/03_binning/02_checkm/220426_checkm_RR4342133
```

Since all support values are identical 1 it was impractical to collapse the tree, but instead the cladogram setting was cropped to produce schematic trees which can be rooted in the Archaea outgroup.

| RR4342129 checkm tree  | RR4342133_checkm tree |
| ------------- | ------------- |
| ![220501 RR4342129_checkm tree crop](https://user-images.githubusercontent.com/25792353/166155907-bd973fab-8d82-4fe9-b589-441f339abc1d.png)  | ![220501 RR4342133_checkm tree crop](https://user-images.githubusercontent.com/25792353/166155980-c0de2512-1bfb-4392-8ee6-bdd15ad7f613.png)  |

Despite the different sample locations the trees reflect the marker gene sets but the hypoxic sample appears to show more branching complexity.

### PhyloPhlAn
Resorting to an old PhyloPhlAn [26-27] version was complicated since it needed a installation directory clone with symbolic linking to the installation in order to work, and therefore an installation script was prepared. Similarly the old version doesn't run from nucleotide sequences and therefore the annotated proteins were used. They were moved and renamed with yet another script so that the different annotation settings of Archaea and Bacteria as well as the correct file ending was supplied.

However the final call is simple, after traversing to the output directory which PhyloPhlAn is called from. Due to an upcoming maintenance shutdown we could run many cores, and with the --integrate option we get the placements inserted into in PhyloPhlAn's tree.

```
phylophlan.py \
--integrate \
--taxonomic_analysis \
--nproc 8 \
metagenome
```

Since the produced protein sequences are the same, choosing any partition between Archaea and Bacteria annotations should give the same result, which was checked after running a project clean. Each tree had 3198 unique proteins out of 3230 provided and 6 bad splits out of 3195 used alignments. The worst delta-Log Lk likelihood is 0.752, which is higher than the ideal but not catastrophically so.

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

As a sanity check, the paper S1 tree contains these labels as well, including a single Bacteria Planctomycetes Planctomycetia Planctomycetales Planctomycetaceae Pirellula staleyi DSM 6068 with high support values. The expression analysis by RNA coverage will not suffer greatly from erroneous ID since we lack statistical power to confidently estimate significance in differential expression, it will still serve as a study example for the project purposes.

It is unfortunate that the old PhyloPhlAn has a fixed database since one way to improve the overall tree would have been to add newly found proteins that are vertically descendent. Instead we can use targeted Blastp sequence alignments of such proteins to refine the taxonomic identifications, which is now the extended plan and complements earlier annotation.

# Expression

## Mapping
A powerful way to know more about a sampled metagenomic community is to align transcript reads against aligned bin contigs. Since we study prokaryote communities the BWA-MEM is a software that works fast on Illumina reads [28]. It needs to be complemented with the extensive samtools package that handles genomic data [29]. 

A script combined those two to produce memory efficient BAM files wth the following looped central call when running on 2 cores with -@ 1 adding an extra core for samtools. The bwa index call is a necessary prerequisite for the bwa mem call. samtools view are called with the --with-header to make sure the BAM files will have the header information, and the output SAM file is piped to the samtools sort call to output a BAM format file with the -o option. Finally the samtools index and flagstat calls index the result respectively output the read statistics to the slurm file through the standard output for an aggregated overview.

```
bwa index $RR4342129_file
bwa mem -t 2 $RR4342129_file \
/home/tola2495/GenomeAnalysisVT2022/data/trimmed_data/rna/RR4342137.paired.trimmed_1P.fq.gz \
/home/tola2495/GenomeAnalysisVT2022/data/trimmed_data/rna/RR4342137.paired.trimmed_2P.fq.gz | \
samtools view -@ 1 --with-header - | \
samtools sort -@ 1 - -o ~/GenomeAnalysisVT2022/analyses/06_expression/bwa/RR4342129/$(basename "$RR4342129_file" .fa)_sorted.bam
samtools index -@ 1 ~/GenomeAnalysisVT2022/analyses/06_expression/bwa/RR4342129/$(basename "$RR4342129_file" .fa)_sorted.bam
samtools flagstat -@ 1 ~/GenomeAnalysisVT2022/analyses/06_expression/bwa/RR4342129/$(basename "$RR4342129_file" .fa)_sorted.bam
```

The read statistics spread as one could expect between parts of percent to several percent over the tens of bins in each sample. One benefit of studying the prokaryotic genomes is that the genomes are dense and for the genes without splice variants that combine to degrade the mapped read counts.

## Read counting
To get more detailed information about gene expression we can count the reads that map to genes.

That can be done with the Python package HTSeq [30]. In order to do that we can combine the Prokka GFF genomic features files, properly transformed and relabeled in HTSeq options, with the indexed BAM files [31].

First the ##FASTA sequence end of the GFF files was removed in local script. The central loop call was based on grep-ing the line number.
```
for file in *.gff
do
cp $file ../
first=$(grep -n -m 1 '##FASTA' $file | cut -d ":" -f 1)
head -n $first $file > ../result.gff
tg1="$(basename $file .gff)"
tg2="/home/tola2495/GenomeAnalysisVT2022/analyses/06_expression/htseq"
tg3="${tg2}/${tg1}_$(basename $dir .fa).gff"
mv ../result.gff "$tg3"
done
```

Then HTSeq was used count the mapped reads. The respective file names were produced by an IFS string list instead of the more laborious procedure used above, and the script was run with 2 cores and the recommended union mode which identifies ambiguous reads (aligning to two genes or ambiguously). The type and id labels were given with type and idattr options.
```
htseq-count -n 2 --mode union --order pos -type CDS --idattr ID --counts_output OUTPUT_FILENAME <alignment_file> <gff_file>, 
```

In most bins single reads were found that did not have an aligned mate, but a few bins and especially the unbinned problematic contigs had several thousands such reads. The counts varied between 0 or 1 for most annotated genes and several tens for some which could be expressing. With such low counts we can't easily or at all tell statistically significant differences between samples. 

About half of the aligned reads mapped to genes in these dense genomes prokaryote contigs. The remaining reads can be non-annotated genes, random matches, et cetera.

## Post-mapping analyses
At this point it was beneficial to visualize the mapping, which was done using the bam and bam bai index files against the contig fa nucleotide sequence files with a locally installed IGV package [32].

![RR4342129_bin_1_mapped_reads](https://user-images.githubusercontent.com/25792353/168311850-eb03ad41-6e56-4fc0-b232-e2dea8526856.png)

_RR4342129 bin 1 mapped reads_

The example shows a zoomed in part of the bin genome where the upper track is the read count and the lower is the mapped reads, with colors indicating variants and gaps and strengthening the hypothesis of found expression in a metagenomic sampled population.

# Extra analyses

## Refine ID

Deep phylogenies can be elaborated on by finding new genomes such as in metagenomic samples and conversely metagenomic analyses are improved by large coverage and finer resolved trees. Originally the plan was to take the opportunity to augment the whole tree by adding newly discovered syntenic genes, mostly vertically inherited, to the PhyloPhlAn placement database. However the available installation is an older version than allow this and the newer version PhyloPhlAn 3.0 hasn't been successfully installed on the HPC cluster that has the computational resources the software needs.

Instead we will refine taxonomic ID of a selected assembled genome. The largest signal in terms of bins that group together in placement is 7 bins from the hypoxic sample and 2 from the anoxic that are annotated as d__Archaea.p__Crenarchaeota.c__Thaumarchaeota.o__Nitrosopumilales.f__Nitrosopumilaceae.g__?.s__?.t__? with high confidence protein fragments and short tree branches. The paper has two close leaves of a similar annotation in its 16S syntenic protein concatenation maximum likelihood tree, an Archaea Thaumarchaeota Nitrosopumilales Nitrosopumilaceae Nitrosopumilus sp. MY1 MY1 with 100 % support and an Archaea Thaumarchaeota Nitrosopumilales Nitrosopumilaceae Candidatus Nitrosopumilus koreensis AR1 with 100 % support. The NCBI database [1] contains several whole genomes from these and related taxons and the bin set contains some high confidence annotated fragments of some of them. Therefore it is feasible to improve the resolution around these bins to test that the annotation is correct and to see if we can resolve it better.

The tentative plan was to produce a simple and by necessity still coarse localized 16S tree with the L3, L5, L6 syntenic genes and the bins, 5 Nitrosopumilus, 4 other Thaumarchaeota and 1 Euryarchaeota outgroup. If any of those genes are lacking the bin can be excluded from further analysis.

A test Blastp [33] protein local alignment with the RR4342129 bin 2 L3 resulted in a lucky support of Nitrosopumilus as well as a refinement since the top hit at 100 % identity came from a similar metagenome study of nitrification by Thaumarcheota in the same geographical area [34]. After exclusion of incomplete genomes the concatenation contained 5 bins, 4 Nitrosopumilus, 3 other Thaumarchaeota and 1 Methanobrevibacter outgroup. To accommodate gaps the alignment was done on a web site [35] with MAFFT L-INS-i [36] and with a good alignment a simple NJ guide tree with 100 bootstraps to estimate support was produced by the site post-processing software.

The site default settings were used apart from choosing the MAFFT command and the nootstrap option for the tree. The MAFFT call is shown below.

```
% mafft --reorder --maxiterate 2 --retree 1 --localpair input
```

![image](https://user-images.githubusercontent.com/25792353/169111121-6aa5fd0b-dd8f-4b29-b24b-512897961752.png)

_Sparse local tree with bin placement among closely related Archaea. The NJ tree was produced with support values from 100 bootstraps._

We can see that the concatenation agree with good support that the oxic D1 sample RR4342129 bin 2 places close to Nitrosopumilus sp. and is related to a hypoxic D3 sample RR4342133 bin. Of the remaining bins the simple tree does not resolve the placement well but 4 of the 5 bins are attracted to the  Nitrosopumilus taxon.

The refine ID project seems to have reached both targets of supporting the chosen annotation and improving it for a few bins but also resulted in a geolocation result.

## Refine annotation
Based on the refined ID two selected bins that represent the D1 oxic respectively D3 hypoxic sample while clustering together in the tree was run through the eggNOGmapper web service [37] at EMBL. Its pipeline does functional annotation with emapper-2.1.7 [38] based on eggNOG orthology data [39]. Sequence searches were done with [40]. Gene prediction was done with [41].

The functional annotations for both bins show several proteins that are involved in use of ammonia as nitrogen source.

Both the refined ID and refined annotation were supported by species descriptions [42]. They are very common while playing a huge role in the nitrogen cycle and can survive with minimal resources, including the possibility that they generate oxygen during hypoxia [43]. 

# References
1. http://www.ncbi.nlm.nih.gov/sra
2. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
3. https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html
4. https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0085024
5. http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf
6. https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html
7. https://dnatech.genomecenter.ucdavis.edu/faqs/when-should-i-trim-my-illumina-reads-and-how-should-i-do-it/
8. https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1004393&type=printable
9. https://support.illumina.com/bulletins/2016/12/what-sequences-do-i-use-for-adapter-trimming.html
10. https://github.com/usadellab/Trimmomatic/blob/main/adapters/TruSeq3-PE.fa
11. https://github.com/voutcn/megahit
12. https://academic.oup.com/bib/article/20/4/1140/4075034
13. https://journals.asm.org/doi/10.1128/mBio.01017-17
14. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5563063/
15. https://astrobiomike.github.io/genomics/de_novo_assembly
16. https://github.com/voutcn/megahit/wiki/An-example-of-real-assembly
17. https://github.com/voutcn/megahit/wiki/Visualizing-MEGAHIT's-contig-graph
18. http://quast.sourceforge.net/docs/manual.html
19. https://academic.oup.com/bioinformatics/article/32/7/1088/1743987
20. https://bitbucket.org/berkeleylab/metabat/wiki/Home
21. https://bitbucket.org/berkeleylab/metabat/src/master/
22. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4556158/
23. https://github.com/Ecogenomics/CheckM/wiki
24. https://genome.cshlp.org/content/25/7/1043.full.pdf
25. Seemann T (2014) Prokka: rapid prokaryotic genome annotation. Bioinformatics. 30(14):2068-9.
26. https://github.com/biobakery/phylophlan
27. Precise phylogenetic analysis of microbial isolates and genomes from metagenomes using PhyloPhlAn 3.0 
    Francesco Asnicar, Andrew Maltez Thomas, Francesco Beghini, Claudia Mengoni, Serena Manara, Paolo Manghi, Qiyun Zhu, Mattia Bolzan, Fabio Cumbo, Uyen 
    May, Jon G. Sanders, Moreno Zolfo, Evguenia Kopylova, Edoardo Pasolli, Rob Knight, Siavash Mirarab, Curtis Huttenhower, and Nicola Segata 
    Nat Commun 11, 2500 (2020) https://doi.org/10.1038/s41467-020-16366-7
28. http://bio-bwa.sourceforge.net/bwa.shtml
29. https://github.com/samtools/samtools
30. https://htseq.readthedocs.io/en/release_0.9.1/count.html#count
31. https://galaxyproject.org/learn/datatypes/
32. http://software.broadinstitute.org/software/igv/LoadData
33. https://blast.ncbi.nlm.nih.gov/Blast.cgi?CMD=Web&PAGE=Proteins&PROGRAM=blastp&RUN_PSIBLAST=on
34. https://github.com/TorbjornLarsson/GenomeAnalysisVT2022/blob/main/analyses/09_refineID/Archaea_L3_blastp_test_top_hit.PNG
35. https://mafft.cbrc.jp/alignment/server/
36. Katoh et al. (2005) describes G-INS-i, L-INS-i, E-INS-i and Mafft-homologs.
37. http://eggnog-mapper.embl.de/
38. eggNOG-mapper v2: functional annotation, orthology assignments, and domain prediction at the metagenomic scale.
    Carlos P. Cantalapiedra, Ana Hernandez-Plaza, Ivica Letunic, Peer Bork, Jaime Huerta-Cepas. 2021. 
    Molecular Biology and Evolution, msab293, https://doi.org/10.1093/molbev/msab293
39. eggNOG 5.0: a hierarchical, functionally and phylogenetically annotated orthology resource based on 5090 organisms and 2502 viruses. 
    Jaime Huerta-Cepas, Damian Szklarczyk, Davide Heller, Ana Hernandez-Plaza, Sofia K Forslund, Helen Cook, Daniel R Mende, Ivica Letunic, Thomas
    Rattei, Lars J Jensen, Christian von Mering and Peer Bork. 
    Nucleic Acids Research, Volume 47, Issue D1, 8 January 2019, Pages D309-D314, https://doi.org/10.1093/nar/gky1085 
40. Sensitive protein alignments at tree-of-life scale using DIAMOND.
    Buchfink B, Reuter K, Drost HG. 2021.
    Nature Methods 18, 366–368 (2021). https://doi.org/10.1038/s41592-021-01101-x
41. Prodigal: prokaryotic gene recognition and translation initiation site identification.
    Hyatt et al. 2010. BMC Bioinformatics 11, 119. https://doi.org/10.1186/1471-2105-11-119.
42. https://en.wikipedia.org/wiki/Nitrosopumilus
43. https://www.science.org/doi/10.1126/science.abe6733