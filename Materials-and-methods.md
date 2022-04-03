Here each analysis will get explanations on methods, the results, and short discussions as the project proceeds.

# Preprocessing

Data was gathered from the project archive and the SRA accession metadata from the NCBI archive [1].

We need to assess the data and its quality of the data before further processing. The reads, whether DNA trimmed reads or RNA raw reads, fastq format files comes with sequencing pipeline base caller estimates of the Illumina sequencer base calling quality. This can be run through software such as FastQC which provides a set of analyses of the quality of such short read information.

## Questions
- What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?


# References
1. http://www.ncbi.nlm.nih.gov/sra
