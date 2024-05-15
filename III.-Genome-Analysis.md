# Quality Control of reads & Preprocessing

Before starting the assembly, it is fundamental to examine the quality of our data. Typically, raw sequencing data may contain errors or low-quality reads. Hence, it is critical to filter out low-quality reads, sequencing adapters, and correct any sequencing errors to ensure that the assembly is of a reliable quality. 

For this purpose, [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) was utilized. FastQC is a tool for high-throughput sequencing data, particularly for Illumina reads which provides a comprehensive overview, summary graphs, and tables to assess the quality of the data.

The files _E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html_ and _E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html_ contain the FastQC report of the Illumina sequencing data provided for this project. Those provided data were already preprocessed and "clean" yet the preprocessing took place for typical; reasons.

After receiving the fastqc report, [Trimmomatic](https://github.com/usadellab/Trimmomatic) was used to remove low-quality reads and adapters. Given the reports mentioned above, we see that adapters are absent and the overall relative base quality is good. The additional trimming was realized with the below command: 

`java -jar /sw/bioinfo/trimmomatic/0.39/snowy/trimmomatic-0.39.jar PE -threads 2 ${data_path}/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz ${data_path}/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz E745-1.L500_1_paired.fq.gz E745-1.L500_1_unpaired.fq.gz E745-1.L500_2_paired.fq.gz E745-1.L500_2_unpaired.fq.gz ILLUMINACLIP:$adapters_path/TruSeq3-PE.fa:2:30:10:2:True LEADING:20 TRAILING:20`

The code above:
* Removes adapters for the paired-end reads (ILLUMINACLIP:TruSeq3-PE.fa:2:30:10)
* Sets a minimum quality required to keep a base at 20 (LEADING:20)
* Specifies the minimum quality required to keep a base (TRAILING:20)

No unpaired reads were found. The results of quality control after the additional trimming can be found in the files _E745-1.L500_1_trimmed_clean_fastqc.html_ and _E745-1.L500_1_trimmed_clean_fastqc.html_.

It is apparent that additional processing can lead to lower-quality data. In our case, we see that the overall quality is good but the length of the reads has a greater range (35-90 bases) than the ideally equal one (that we had in the provided data - 90 bases).

__For the next steps of the analysis the provided clean data were utilized.___

_All the mentioned files can be found at [results/QC_preprocessing](https://github.com/AgapiSim/Genome_Analysis/tree/main/results/QC_preprocessing)._

 



# Genome Assembly & Evaluation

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


