## Data Information

| Data    | Organism               | Tissue              | Phase_of_extraction | Tool                | Reads_type         |
|---------|------------------------|---------------------|---------------------|---------------------|--------------------|
| WGS     | Enterococcus_faecalis | human_rectal_swamp | --                  | Illumina_HiSeq      | 100bp_paired_end  |
| WGS     | Enterococcus_faecalis | human_rectal_swamp | --                  | PacBio_RSII_SMRT   | --                 |
| WGS     | Enterococcus_faecalis | human_rectal_swamp | --                  | Oxford_MinION       | --                 |
| RNA_seq | Enterococcus_faecalis | BHI_medium_cultutr, Human_inactivated_serum_culture, | Exponential_growth | Illumina_HiSeq_2500_Plattform | 100bp_paired_end |
| Tn_seq  | Enterococcus_faecalis | BHI_medium_cultutr, Human_inactivated_serum_culture, | Exponential_growth | Illumina_HiSeq_2500_Plattform | 50nt_single_end   |

_WGS: Whole Genome Analysis, RNA_seq: RNA sequencing, Tn_seq: Transposone sequencing_
## Timeline of Analysis

| Day        | Hours_required | Process                          | Status  | Data                                           | Software          | Estimated_analysis_time | Predicted_needed_time |
|------------|----------------|----------------------------------|---------|------------------------------------------------|-------------------|------------------------|-----------------------|
| 27/03/2024 | --             | Project_plan                     | active  | --                                             | draw.io           | --                     | 4h                    |
| 28/03/2024 | --             | Github_setup                     | active  | --                                             |                   | --                     | 3h                    |
| 10/04/2024 | --             | DNAseq_readsQC                   | inactive| DNA_Illumina_short_reads                       | FastQC            | 10min                  | 1h                    |
| 10/04/2024 | --             | RNAseq_readsQC                   | inactive| RNA_Illumina_short_reads                       | FastQC            | 10min                  | 1h                    |
| 10/04/2024 | --             | Short_reads_preprocessing        | inactive| RNA_Illumina_short_reads                       | Trimmomatic       | 50min                  | 2h                    |
| 10/04/2024 | --             | DNA_Tnseq_readsQC               | inactive| DNA_Illumina_short_reads                       | FastQC            | 10min                  | 1h                    |
| 17/04/2024 | --             | Genome_Assembly_short_long       | inactive| DNA_PacBio_long_reads, DNA_Oxford_long_reads, DNA_Illumina_short_reads | Flye, Spades      | 6h                     | 12h                   |
| 23/04/2024 | --             | Assembly_Evaluation              | inactive| Assembled_genome                               | Quast             | 1.5h                   | 3h                    |
| 29/04/2024 | --             | Annotation                       | inactive| Assembled_genome                               | Prokka            | 5min                   | 5h                    |
| 29/04/2024 | --             | Synteny_comparison/DNA_mapping   | inactive| NCBI_reference_genome, DNA_reads               | Blastn            |                        |                       |
| 01/05/2024 | --             | RNA_mapping                      | inactive| Assembled_genome, RNA_Illumina_short_reads    | BWA               | 30min                  | 3h                    |
| 01/05/2024 | --             | DNA_Tnseq_reads_mapping          | inactive| TnSeq_single_short_reads                       | BWA               | 15min                  | 2h                    |
| 03/05/2023 | --             | Reads_count_single_paired_ends   | inactive| aligned_Illumina_short_reads                   | Htseq             | 7h                     | 10h                   |
| 07/05/2024 | --             | Differential_Expression         | inactive| aligned_Illumina_short_reads                   | DESeq2_R          | 30min                  | 4h                    |

## Workflow of Analysis

![workflow_ga](https://github.com/AgapiSim/Genome_Analysis/assets/147267640/390689ea-e122-4d9f-960f-f4b626bc46d7)

_* Same color steps can be performed parallely_