Genome annotation is the process of identifying and labeling genes and other important features within a genome sequence. For this project, the annotation tool [Prokka](https://github.com/tseemann/prokka) was used. Prokka is a software tool designed for the rapid annotation of prokaryotic genomes. It integrates various tools to predict and annotate genes, tRNAs, rRNAs, and other genomic features.

## Prokka Annotation for Flye Pilon Assembly (Additional Step for Comparison)

Although the SPAdes assembly was selected for downstream analysis, the PacBio Pilon assembly was also annotated for comparison.

The following command was used to annotate the PacBio Pilon assembly:

`prokka 
        --outdir ../results/pac_assembly/prokka_annot --force 
        --prefix E_faecium --addgenes 
        --genus Enterococcus --species faecium --strain E745 
        --kingdom Bacteria 
        $pacbio_path/assembly.fasta`

## Prokka Annotation for SPAdes Assembly

The SPAdes assembly was annotated using Prokka with the following command:

`prokka 
        --outdir $spades_path/prokka_annot --force 
        --prefix E_faecium --addgenes 
        --genus Enterococcus --species faecium --strain E745 
        --kingdom Bacteria 
        $spades_path/scaffolds.fasta`

The annotated files for both assemblies provide detailed information about the identified genes and other genomic features. These annotations are crucial for understanding the functional elements of the genome and for downstream comparative genomics and functional analyses.

 The outputs of Prokka for Flye Pilon can be found [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/results/pac_assembly/prokka_annot/E_faecium.txt) and for SPades [here](https://github.com/AgapiSim/Genome_Analysis/blob/main/results/spades_assembly/prokka_annot/E_faecium.txt).