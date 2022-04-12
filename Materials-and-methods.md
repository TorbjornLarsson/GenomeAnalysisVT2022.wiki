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

The analysis [3] results in a html file as well as a zip file which includes a data report text file. The reads were similar in between samples and paired ends, examples are shown.

### Raw RNA reads

![RR4342137 1_fastqc_per_base_quality](https://user-images.githubusercontent.com/25792353/161604202-b021f54a-3c4b-4535-b050-ba3179c8d4a2.png)
_RR4342137.1_fastqc per base quality_

None of the raw reads were flagged for poor quality. Since they are contaminated by primer and adapter sequences which will be trimmed in the next pre processing step we can't say much more.

The _1 reads were dominantly overrepresented by the 49 bp [base pair] AGATCGGAAGAGCACACGTCTGAACTCCAGTCACATCACGATCTCGTATG TruSeq Adapter sequence.
This is then the 3' sequence end [4].

The _2 reads were dominantly overrepresented by the 50 bp AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCC Illumina Single End PCR Primer 1 sequence.

### Trimmed DNA reads

![RR4342129_1 paired trimmed_fastqc per base quality](https://user-images.githubusercontent.com/25792353/161603031-a6d903b7-f45b-4d2a-b6ae-2819a1e56c5f.png)
_RR4342129_1.paired.trimmed_fastqc per base quality_

The trimmed reads show a constant per base sequence content after the first 8 bp, attesting to a generally good quality of the reads. Here we can study the GC content of the samples. 

![RR4342129_1 paired trimmed_fastqc per_sequence_gc_content](https://user-images.githubusercontent.com/25792353/161607514-3489de02-f5d5-4fff-b5f1-16aaca11e62c.png)
_RR4342129_1.paired.trimmed_fastqc per_sequence_gc_content_

The per sequence GC content is spread over the convolution of the population GC distribution and the sequencing method sensitivity distribution, which is likely the dominant reason why we see several peaks in a broad region. This could be taken as further evidence of a generally good read quality.

## Trimming
Trimming is not trivial with balances between quality and downstream analysis time [5]. 

Before we proceed we should first assess if the project quality would be affected by further trimming the DNA reads. Running the suggested trimming software Trimmomatic [6] uses a window based algorithm aimed at cutting at the 3' read end [7]. The standard trim method which has both adapter trimming and quality trimming should suffice in most cases, so there is no obvious problem here.

We should also ask if trimming the RNA reads is necessary. Mapping software can for some purposes do without [8]. But it is generally recommended [9] and it will will be educational to trim the RNA reads and compare the results before, after and against the trimmed DNA reads.

Since the sequencing was done in a Illumina HiSeq 2000 chemistry the correct adapter to trim paired-end reads against would be the TruSeq3-PE [10], which is also the overrepresented sequence in the raw reads. To save time the adapter was fetched from the Trimmomatic git [11].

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

The main difference to the trimmed DNA samples is that resulting reads have overrepresented and duplicated sequences. This should be remaining rRNA contamination that wasn't removed by Ribo-Zero kit treatment. There is also residual adapter sequences indicating that despite the hard trimming there are remaining quality issues compared to the DNA reads. Those residuals are mostly prominent in the unpaired read samples, likely deriving from chimeric reads, and should not be a problem. 

The initially more heterogeneous and later more chemically treated RNA reads cannot be expected to have as good quality as the DNA reads. A remaining question is how much the hard trimming has biased the result for any abundance analyses that may follow. It would likely take a more comprehensive work than alloted time allows to explore the quality effects.

## DNA assembly
After trimming and quality control we can proceed to DNA paired-end read assembly. 

Assembly is often analyzed as a graph problem of traversal. If reads are then decomposed into k-mers we again have a complex balance, now between long and short k-mers. Long k-mers simplifies graph nodes and tend to result in larger contigs. And short k-mers can overlap at small read coverage so tend to result in an assembly under such conditions.

Megahit is an assembler that iterates over several k-mer lengths and is considered the most efficient de novo assembler [12]. It also reconsiders discarded k-mers for low coverages so could possibly better resolve low abundances. The k-mer list should cover overlaps of the hard trimmed read cutoff length [50 bp] as well as the sequenced length [100 bp]. As a sanity check the paper [13] uses a similar assembler IDBA-UD with a k-mer list 65, 75, ..., 105.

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
### Assembly result
220410_RR4342129_dna_assembly.megahit_asm
Run time 02:17:02
161952 contigs, total 123859441 bp, min 200 bp, max 131335 bp, avg 764 bp, N50 824 bp

220410_RR4342133_dna_assembly.megahit_asm
Run time 03:08:09
166148 contigs, total 150487838 bp, min 200 bp, max 266140 bp, avg 905 bp, N50 1156 bp

Defaults:
    --bubble-level           <int>          intensity of bubble merging (0-2), 0 to disable [2]
    --merge-level            <l,s>          merge complex bubbles of length <= l*kmer_size and similarity >= s [20,0.95]
    --prune-level            <int>          strength of low depth pruning (0-3) [2]
    --prune-depth            <int>          remove unitigs with avg kmer depth less than this value [2]
    --disconnect-ratio       <float>        disconnect unitigs if its depth is less than this ratio times
                                            the total depth of itself and its siblings [0.1]
    --low-local-ratio        <float>        remove unitigs if its depth is less than this ratio times
                                            the average depth of the neighborhoods [0.2]
    --max-tip-len            <int>          remove tips less than this value [2*k]
    --cleaning-rounds        <int>          number of rounds for graph cleanning [5]

These results are both comparable to the Megahit example of an assembly [ https://github.com/voutcn/megahit/wiki/An-example-of-real-assembly ] and between samples. We can therefore proceed with this assembly for evaluation.

Suggested evaluation [Assembly statistics, Remapping and Coverage Calculations]:
- Run metaQUAST, which produce reports and Icarus plot files to view how well your assembly aligns with the reference genome.
- Visualize a contig graph using Bandage [ https://github.com/voutcn/megahit/wiki/Visualizing-MEGAHIT's-contig-graph ].
- Calculate the read coverage per contig and extract unassembled reads using BBMap and samtools [ https://github.com/voutcn/megahit/wiki/An-example-of-real-assembly ]. This will do read recruitment to see how well the reads that went into the assembly recruit back to it The indexed contigs sequences are backmapped on its own reads to create sam and bam file using BBMAP. The generated bam file can be used in IGV/IGB viewer for checking the alignment statistics. Depth file is generated from sorted bam file, which is then used for binning. 



To think about:
- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter apart from AGTC in your assembly? If so, what are
those?

## Assembly evaluation

To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

# References
1. http://www.ncbi.nlm.nih.gov/sra
2. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
* FastQC/0.11.8
4. https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html
5. https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0085024
6. http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf
7. https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html
8. https://dnatech.genomecenter.ucdavis.edu/faqs/when-should-i-trim-my-illumina-reads-and-how-should-i-do-it/
9. https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1004393&type=printable
10. https://support.illumina.com/bulletins/2016/12/what-sequences-do-i-use-for-adapter-trimming.html
11. https://github.com/usadellab/Trimmomatic/blob/main/adapters/TruSeq3-PE.fa
12. https://academic.oup.com/bib/article/20/4/1140/4075034
13. https://journals.asm.org/doi/10.1128/mBio.01017-17

* Metadata: Sample collection & Processing information 
* trimmomatic/0.39
* MEGAHIT v1.2.9