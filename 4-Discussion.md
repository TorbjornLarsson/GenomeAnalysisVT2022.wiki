Summary and improvements discussion

# Workflow summary

We always need to assess the data and its quality of the data before further processing. 

The further workflow as sketched in https://github.com/TorbjornLarsson/GenomeAnalysisVT2022/wiki#analyses is fairly self explanatory for assembly or expression analysis while allowing for some flexibility. For a technical discussion including answers to the Student Manual 2022 questions see https://github.com/TorbjornLarsson/GenomeAnalysisVT2022/wiki/2-Materials-and-methods.

As discussed in the paper the assembly and binning can be iterated to improve quality. Luckily there was signal among the noise even in a basic workflow.

# Biology summary

Both oxic and hypoxic sample had good, close alignments in the guide tree while they clearly were not identical. The placements provided a geolocation to the general area.

Refined annotation was made to assess metabolic function. The taxon name name hinted at nitrogen metabolism and annotation had several ’uses ammonia’.

The project opened an inadvertent black box since the time hadn't allowed much context checking. Nitrosopumilus maritimus, related to the Nitrosopumilus sp. annotation, is extremely common and important for nitrogen cycle. It was the first isolated Thaumarchaeota, and is among the smallest identified organisms. The paper discusses it at the end, but note enlarged context provided by the paper that putatively find oxygen generation during hypoxia as described in https://github.com/TorbjornLarsson/GenomeAnalysisVT2022/wiki/2-Materials-and-methods.

![Nitrosopumilus_maritimus](https://user-images.githubusercontent.com/25792353/169310667-1980fd48-c128-455a-93e9-96cb1eb14a86.png)

_Nitrosopumilus maritimus [unknown source]_

# Pipelines and scripts improvements

Github has implemented two-way and NCBI commercial 3d party login procedures.

The samtool pipeline and the awk/sed concatenation scripts were improved. The latter can be refined to assemble heterogeneous FASTA files from listings of their annotations.