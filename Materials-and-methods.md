Here each analysis will get explanations on methods, the results, and short discussions as the project proceeds.

# Preprocessing

## Data collection
Data was gathered from the project archive and the SRA accession metadata from the NCBI archive [1].

## Read quality assessment 
We need to assess the data and its quality of the data before further processing. In the paper several passes of filtering out low quality DNA reads were done at the trimming, and since we receive already trimmed reads we must check that we have sufficient quality.

The paired _1 and _2 reads, whether DNA trimmed reads or RNA raw reads, fastq format files comes with rows of sequencing pipeline base caller base base calls and estimates of the Illumina sequencer base calling quality. The quality estimates are ASCII coded values of Phred quality scores. 

Files of this format can be run through software such as FastQC which provides a set of analyses of the quality of such short read information. More threads can be used than in the basic command, as can batch scripts.

`fastqc [paired read file].fastq.gz -o [result folder]/`

The analysis results in a html file as well as a zip file which includes a data report text file. The reads were similar in between samples and paired ends, examples are shown.

### Raw RNA reads

![per_base_quality](https://user-images.githubusercontent.com/25792353/161518174-6619ebce-740d-4bc4-ae4e-2cb75573b64e.png)
_RR4342137.1_fastqc per base quality_

## Questions
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?


# References
1. http://www.ncbi.nlm.nih.gov/sra
