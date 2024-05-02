## Data Information

| Data    | Organism               | Tissue              | Phase_of_extraction | Tool                | Reads_type         |
|---------|------------------------|---------------------|---------------------|---------------------|--------------------|
| WGS     | Enterococcus_faecalis | human_rectal_swamp | --                  | Illumina_HiSeq      | 100bp_paired_end  |
| WGS     | Enterococcus_faecalis | human_rectal_swamp | --                  | PacBio_RSII_SMRT   | --                 |
| WGS     | Enterococcus_faecalis | human_rectal_swamp | --                  | Oxford_MinION       | --                 |
| RNA_seq | Enterococcus_faecalis | BHI_medium_cultutr, Human_inactivated_serum_culture, | Exponential_growth | Illumina_HiSeq_2500_Plattform | 100bp_paired_end |
| Tn_seq  | Enterococcus_faecalis | BHI_medium_culture, Heat_inactivated_human_serum_culture, | Exponential_growth | Illumina_HiSeq_2500_Plattform | 50nt_single_end   |

_WGS: Whole Genome Analysis, RNA_seq: RNA sequencing, Tn_seq: Transposone sequencing_
## Timeline of Analysis

| Date       | Process                          | Status   | Data                                           | Software          | Estimated Analysis Time | Predicted Needed Time |
|------------|----------------------------------|----------|------------------------------------------------|-------------------|-------------------------|-----------------------|
| 27/03/2024 | Project_plan                     | active   | --                                             | draw.io           | --                      | 4h                    |
| 28/03/2024 | Github_setup                     | active   | --                                             |                   | --                      | 3h                    |
| 10/04/2024 | DNAseq_readsQC                  | complete | DNA_Illumina_short_reads                       | FastQC            | 10min                   | 1h                    |
| 10/04/2024 | Short_reads_preprocessing        | complete | RNA_Illumina_short_reads                       | Trimmomatic       | 50min                   | 2h                    |
| 12/04/2024 | Genome_Assembly_short_long       | complete   | DNA_PacBio_long_reads, DNA_Oxford_long_reads, DNA_Illumina_short_reads | Flye & Correction with Pilon, Spades      | 30min                      | 12h                   |
| 14/04/2024 | Assembly_Evaluation              | complete | Assembled_genomes                               | Quast, Busco             | 1.5h                    | 3h                    |
| 14/04/2024 | Annotation                       | complete | Assembled_genome                               | Prokka            | 5min                    | 5h                    |
| 18/04/2024 | Synteny_comparison/DNA_mapping   | complete | NCBI_reference_genome, DNA_reads               | Blastn & Artemis, Mummer            |                         |                       |
| 18/04/2024 | RNA_mapping                      | complete | Assembled_genome, RNA_Illumina_short_reads    | BWA, SAMtools               | 30min                   | 3h                    |
| 18/04/2023 | Reads_count_single_paired_ends   | complete | aligned_Illumina_short_reads                   | Htseq             | 4h                      | 10h                   |
| 20/04/2024 | Differential_Expression         | complete | aligned_Illumina_short_reads                   | DESeq2_R          | 10min                   | 4h                    |
| 25/04/2024 | Plasmid Identification          | complete | constructed assembly                       | PlasmidFinder (webtool DTU)               | 15min                   | 10min                    |

## Workflow of Analysis

![workflow_ga](https://github.com/AgapiSim/Genome_Analysis/assets/147267640/390689ea-e122-4d9f-960f-f4b626bc46d7)
![workflow_ga drawio](https://github.com/AgapiSim/Genome_Analysis/assets/147267640/0035a82a-b0f1-4710-bb20-255d7c08b158)



_* Same color steps can be performed parallely_