
After having preprocessed the reads, the next step is to use them to construct the assembly. As a first approach, the tool [Flye assembler](https://github.com/fenderglass/Flye/tree/flye) was selected in combination with the provided clean PacBio long reads. 

Flye is a de novo assembler for single-molecule sequencing reads, such as those from PacBio and Oxford Nanopore technologies. It is particularly suited for assembling high-quality, high-contiguity genome assemblies from long-read sequencing data utilizing the repeat graph as the main data structure.

## Running Flye assembler

Since the _Enterococcus faecium_ has already been assembled and a reference genome is available in the NCBI, the genome size was used to help in the construction of a more accurate assembly. Alternatively, an estimate of a closely related species' genome size, or information from experimental data could be used. In general the --genome-size flag is not mandatory to be employed.

`flye --pacbio-raw $data_path/PacBio/* --out-dir ${results_path}/pac_assembly --genome-size 2.9m --threads 4`

After running Flye, an assembly.fasta file should be produced containing the final assembly with all the contigs found from the analysis. Furthermore, additional files containing information on the final repeat graphs, the contigs, and the in-between steps will also be available.

### Improving Flye assembly with Pilon (Additional step)

Since Illumina reads were also available, to further improve the assembly the software tool [Pilon](https://github.com/broadinstitute/pilon?tab=readme-ov-file) was selected. Pilon uses Illumina short reads to correct base errors, small indels, and misassemblies in the provided assembly (the Flye assembly in our case). The code used can be seen below:

`java -jar $PILON_HOME/pilon.jar  --genome  $pacbio_path/assembly.fasta --frags $pacbio_path/assembly_pac_sorted.bam --output pac_pilon_assembly --outdir $pacbio_path`

Before using Pilon, preparation of the Illumina short reads is in need. This took place with the tools [bwa](https://github.com/lh3/bwa), and [samtools](https://www.htslib.org/) as advised by the Pilon manual. For more details on the code you can check the script [genome_assembly.sh](https://github.com/AgapiSim/Genome_Analysis/blob/main/scripts/genome_assembly.sh).

## Running SPades (Additional Analysis)

As a second approach to constructing a good quality assembly, another software was tested. [SPades](https://ablab.github.io/spades/index.html) assembles short Illumina reads and then uses the PacBio reads to scaffold and join reads together. Below is the code used:

`spades.py -1 $data_path/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz -2 $data_path/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz --pacbio ../generated_data/all_pacbio.fasta -o ${results_path}/spades_assembly`

SPades outputs various files containing information on the contigs, the graphs and all the intermediate steps. The file scaffolds.fasta containing the resulting scaffolds was selected for the downstream analysis as it utilizes both Illumina short and PacBio long reads and it is advised by the SPades manual to be used as the resulting assembly.

## Evaluation of the Genome Assemblies



# Annotation


# Synteny Comparison


# RNA mapping & Count reads


# Differential Expression


