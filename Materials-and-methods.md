Here each analysis will get explanations on methods, the results, and short discussions as the project proceeds.

# Preprocessing

## Data collection
Data was gathered from the project archive and the SRA accession metadata from the NCBI archive [1].

## Read quality assessment 
We need to assess the data and its quality of the data before further processing. In the paper several passes of filtering out low quality DNA reads were done at the trimming, and since we receive already trimmed reads we must check that we have sufficient quality.

The paired _1 and _2 reads, whether DNA trimmed reads or RNA raw reads, fastq format files comes with rows of sequencing pipeline base caller base base calls and estimates of the Illumina sequencer base calling quality. The quality estimates are ASCII coded values of Phred quality scores. 

Files of this format can be run through software such as FastQC [2] which provides a set of analyses of the quality of such short read information. This was a first fast run while setting up the project and no multiple threads or batch script were run.

`fastqc [paired read file].fastq.gz -o [result folder]/`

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

### Trimming
Trimming is not trivial with balances between quality and downstream analysis time [6]. Before we proceed we should first assess if the project quality would be affected by further trimming the DNA reads. Running the suggested trimming software Trimmomatic [6] uses a window based algorithm aimed at cutting at the 3' read end which would not affect the initial 8 bp of reads. The standard trim method should suffice in most cases, so there is no obvious problem here.

C/P:

Notes:
- Trimmomatic will perform the different filtering steps in the same order as specified on the command line. In this case the order of the
settings is important!

To think about:
- How many reads have been discarded after trimming?
- How can this affect your future analyses and results?
- How is the quality of your data after trimming?
- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

# References
1. http://www.ncbi.nlm.nih.gov/sra
2. https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
3. FastQC/0.11.8
4. https://support.illumina.com/bulletins/2016/04/adapter-trimming-why-are-adapter-sequences-trimmed-from-only-the--ends-of-reads.html
5. https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0085024
6. http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf
7. https://github.com/usadellab/Trimmomatic/blob/main/adapters/TruSeq3-PE.fa