# RNA mapping 

The next of the analysis is to utilize the provided RNA-seq Illumina data with a final goal of performing Differential expression (see [next page](https://github.com/AgapiSim/Genome_Analysis/wiki/VII.-Differential-Expression)). To do so, it is important that the RNA reads are first aligned on the assembly. To do so, the tools [BWA](https://github.com/lh3/bwa), and [samtools](https://www.htslib.org/) were employed. Burrows-Wheeler Aligner is a tool that performs local alignment of a read on the provided genome specifically designed for short reads. Then sorting and indexing takes place with the samstools.

Evaluation of the mapping was also performed. All reads were found to mapped on a percentage >97%. In detail the results can be found [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/results/spades_assembly/rna_mapping/stats.txt).


# Count reads

After obtaining the mapped reads, counting the depth of those associated with specific genomic regions is necessary for the differential expression. This process was performed using the [HTSeq](https://htseq.readthedocs.io/en/latest/tour.html#tour) package. HTSeq requires as an input the mapped reads and the annotation (.gff) file produced here with Prokka (see [here](https://github.com/AgapiSim/Genome_Analysis/wiki/IV.-Annotation)).

The count read outputs were then used for the Differential Expression Analysis in R. 

The code utilized for all this analysis is available [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/scripts/rna_map_count.sh). 
