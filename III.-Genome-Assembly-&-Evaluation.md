# Genome Assembly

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

# Evaluation of the Genome Assemblies

After obtaining an assembly it is critical to evaluate its quality. There are plenty of tools to do so but here [QUAST](https://github.com/ablab/quast) and [BUSCO](https://busco.ezlab.org/busco_userguide.html) were selected.

## Obtaining Statistic Metrics with QUAST

QUAST is a genome assembly evaluation toolkit that calculates various metrics to help assess the quality of an assembly. Some of the main interest are the number of large contigs and their length, N50 (length of a contig, so that when all contigs sorted by that specific contigs all together cover at least 50% of the assembly), the number of various types of misassemblies, the genome fraction (percentage of assembled genome compared to a reference) and many more. The detailed output of the QUAST for the Flye Pilon assembly can be found [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/results/pac_assembly/pac_pilon_quast_eval/report.pdf) and for the SPade assembly [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/results/spades_assembly/spades_quast_eval/report.pdf).

The code utilized for the QUAST analysis is:

Flye Pilons assembly:

`quast.py $pacbio_path/pac_pilon_assembly.fasta -r $gen_data_path/GCF_009734005.1_ASM973400v2_genomic.fna -g $gen_data_path/GCF_009734005.1_ASM973400v2_genomic.gff.gz -o $pacbio_path/pac_pilon_quast_eval` 

SPades assembly:

`quast.py $spades_path/scaffolds.fasta -r $gen_data_path/GCF_009734005.1_ASM973400v2_genomic.fna -g $gen_data_path/GCF_009734005.1_ASM973400v2_genomic.gff.gz -o $spades_path/spades_quast_eval`

Based on the results, it is apparent that both assemblies are quite similar, however, Flye Pilon assembly has an N50 = 1362712 (L50 = 2 contigs) while SPades N50 = 2057303 (L50 = 1 contigs) suggesting that SPades contains contigs with continuous information longer than Flye Pilon covering at least the 50% of the assembly's size. Additionally, although minor differences, SPades has 188 misassemblies corresponding to 2 contigs, while Flye Pilon 190 misassemblies corresponding to 3 contigs. Finally, the genome fraction seems to be pretty similar for both assemblies. 

Based on the above results and the BUSCO analysis (see below), the SPades assembly was selected as for downstream analysis as it was found to be slightly better than the Flye Pilon one. 
## Checking for Conserved Genes with BUSCO

BUSCO assesses genome assembly completeness by using a database of conserved genes. It is advised for the specific lineaged of the studied species to be selected to ensure more accurate and robust results.
                                      
Flye Pilons assembly:

`busco -i $pacbio_path/pac_pilon_assembly.fasta -m genome -l $BUSCO_LINEAGE_SETS/bacteria_odb10 -o ../results/pac_assembly/pac_pilon_busco_eval -f `

SPades assembly:

`busco -i $spades_path/scaffolds.fasta -m genome -l $BUSCO_LINEAGE_SETS/bacteria_odb10 -o ../results/spades_assembly/spades_busco_eval -f`


Both of the assemblies resulted in the same results. The results for Flye Pilon can be found [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/results/pac_assembly/pac_pilon_busco_eval/short_summary.specific.bacteria_odb10.pac_pilon_busco_eval.txt) and for SPades [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/results/spades_assembly/spades_busco_eval/short_summary.specific.bacteria_odb10.spades_busco_eval.txt)


