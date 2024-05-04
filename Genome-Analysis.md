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


# Annotation


# Synteny Comparison


# RNA mapping & Count reads


# Differential Expression


