Differential Expression analysis is a powerful procedure used to discern between genes that appear difference in their expression levels under different conditions. In this project, we are interested in identifying differentially expressed genes in the bacterium _Enterococcus faecium_ cultivated under two different conditions, in Brain Heart infusion (BH) media that contains all the necessary nutrients for the growth of the bacterium and in human serum that simulates a poor in nutrients environment. By analyzing transcriptomic data obtained by bacteria growing in those different conditions (in the same growth phase - exponential) we can infer what are the genes responsible for the growth and survival in the different environments.

# Differential expression with DESeq2

[DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html) is a powerful tool designed for differential expression of RNA-seq data. It allows for various tasks such as:

* normalization as typically transcriptomic data have variations due to differences in sequencing depths and other factors
* statistical modeling by fitting count reads in a negative binomial distribution which has been found to work nicely with data with increased dispersion
* differential expression by calculating the log-fold change and statistical significance for each gene 
* shrinkage of log-fold change for improved accuracy and visualization

In this project the DESeq2 was utilized to identify the most significant genes affect the bacteria growth in BH and serum. The main results are presented below:

## MA plot

MA plots represent the log2-fold change (M) versus the average of normalized counts (A) across conditions. More specifically, in the y-axis the difference in expression of the genes in difference conditions is presented. Positive values indicate upregulation while negative values indicate downregulation. THe x-axis represents the average expression od the genes across conditions which provides information on the adudances of the genes. The horizontal line on 0 represents genes with no differential expression. The ablines here represent a threshold of genes with statistical significance<0.001 and and -1<log2-fold change<1 which is a typical-heuristic threshold in filtering non significantly differential expressed genes. 

![de_MAplot_shrunk](https://github.com/AgapiSim/Genome_Analysis/assets/147267640/6eb55ff3-16b7-4c43-ba71-44f45cd2fbdf)



## Heatmap of top differentially expressed genes

After Differential Expression, the top 20 upregulated and 20 downregulated genes were extracted to investigate their role and possible contribution to the growth of the bacteria in the different conditions.
 
Below the normalized count reads of the 20 top upregulated and 20 top downregulated genes are plotted in a heatmap. The first three columns refer to the condition of the bacteria cultivated in human serum while the last three ones on the refer to the control condition Brain Heart infusion (BH). The red color signifies high expression levels, the yellow color medium express

![de_heatmap](https://github.com/AgapiSim/Genome_Analysis/assets/147267640/5285a357-ffcd-47f6-8344-867a438d9d68)

In the tables below more information on the exact most significantly differentially expressed genes and their function can be found as extracted by Prokka (see [IV.Annotation](https://github.com/AgapiSim/Genome_Analysis/wiki/IV.-Annotation).

### Downregulated Genes

| locus_tag       | ftype | gene   | product                                                       |
|-----------------|-------|--------|---------------------------------------------------------------|
| EPBGNNHA_00096  | CDS   | yvdD   | LOG family protein YvdD                                       |
| EPBGNNHA_01076  | CDS   | glcR   | HTH-type transcriptional repressor GlcR                       |
| EPBGNNHA_01077  | CDS   | lacC_1 | Tagatose-6-phosphate kinase                                   |
| EPBGNNHA_01078  | CDS   | fruA_5 | PTS system fructose-specific EIIABC component                 |
| EPBGNNHA_01225  | CDS   | ahpF   | NADH dehydrogenase                                            |
| EPBGNNHA_01226  | CDS   | ahpC   | Alkyl hydroperoxide reductase C                               |
| EPBGNNHA_01706  | CDS   | accA   | Acetyl-coenzyme A carboxylase carboxyl transferase subunit alpha |
| EPBGNNHA_01707  | CDS   | accD   | Acetyl-coenzyme A carboxylase carboxyl transferase subunit beta |
| EPBGNNHA_01708  | CDS   | cfiB   | 2-oxoglutarate carboxylase small subunit                      |
| EPBGNNHA_01709  | CDS   | fabZ_2 | 3-hydroxyacyl-[acyl-carrier-protein] dehydratase FabZ         |
| EPBGNNHA_01710  | CDS   | accB   | Biotin carboxyl carrier protein of acetyl-CoA carboxylase     |
| EPBGNNHA_01711  | CDS   | fabF   | 3-oxoacyl-[acyl-carrier-protein] synthase 2                   |
| EPBGNNHA_01712  | CDS   | fabG_2 | 3-oxoacyl-[acyl-carrier-protein] reductase FabG               |
| EPBGNNHA_01713  | CDS   | fabD   | Malonyl CoA-acyl carrier protein transacylase                 |
| EPBGNNHA_01714  | CDS   | acpA   | Acyl carrier protein                                          |
| EPBGNNHA_01715  | CDS   | fabH   | 3-oxoacyl-[acyl-carrier-protein] synthase 3                   |
| EPBGNNHA_01716  | CDS   |        | hypothetical protein                                          |
| EPBGNNHA_02616  | CDS   |        | hypothetical protein                                          |
| EPBGNNHA_02700  | CDS   | lacS   | Lactose permease                                              |
| EPBGNNHA_02869  | CDS   |        | hypothetical protein                                          |

### Upregulated Genes

| locus_tag       | ftype | gene | product                                   |
|-----------------|-------|------|-------------------------------------------|
| EPBGNNHA_00324  | CDS   |      | hypothetical protein                      |
| EPBGNNHA_00425  | CDS   | dppE | Dipeptide-binding protein DppE            |
| EPBGNNHA_00426  | CDS   |      | hypothetical protein                      |
| EPBGNNHA_00427  | CDS   | oppB | Oligopeptide transport system permease protein OppB |
| EPBGNNHA_00428  | CDS   | dppC | Dipeptide transport system permease protein DppC |
| EPBGNNHA_01192  | CDS   | gspA_1 | General stress protein A                  |
| EPBGNNHA_01193  | CDS   | gspA_2 | General stress protein A                  |
| EPBGNNHA_01195  | CDS   |      | hypothetical protein                      |
| EPBGNNHA_01196  | CDS   | yghA | putative oxidoreductase YghA              |
| EPBGNNHA_01404  | CDS   |      | hypothetical protein                      |
| EPBGNNHA_01457  | CDS   | purD | Phosphoribosylamine--glycine ligase       |
| EPBGNNHA_01458  | CDS   | purH | Bifunctional purine biosynthesis protein PurH |
| EPBGNNHA_01459  | CDS   | purN | Phosphoribosylglycinamide formyltransferase |
| EPBGNNHA_01460  | CDS   | purM | Phosphoribosylformylglycinamidine cyclo-ligase |
| EPBGNNHA_01461  | CDS   | purF | Amidophosphoribosyltransferase            |
| EPBGNNHA_01462  | CDS   | purL | Phosphoribosylformylglycinamidine synthase subunit PurL |
| EPBGNNHA_01463  | CDS   | purQ | Phosphoribosylformylglycinamidine synthase subunit PurQ |
| EPBGNNHA_01464  | CDS   | purS | Phosphoribosylformylglycinamidine synthase subunit PurS |
| EPBGNNHA_01465  | CDS   | purC | Phosphoribosylaminoimidazole-succinocarboxamide synthase |
| EPBGNNHA_01815  | CDS   |      | hypothetical protein                      |

# Conclusions and Comparison with the Paper

## Downregulated genes

Genes that are found to be downregulated in different conditions usually indicate an inactivation or decrease of specific functions. By comparing the top downregulated found in this analysis with those of the [paper](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9#Sec20) the below were found to be in common:

_"yvdD"   "lacC_1"   "ahpF"   "ahpC"   "accA"   "accD"   "fabZ_2" "accB"   "fabF"   "fabD"   "fabH"_ 

By running those gene in the [Pathway Commons](https://apps.pathwaycommons.org/), 9 pathways were found to be associated with the mentioned gens:

* Fatty acid biosynthesis
* Tolerance of reactive oxygen produced by macrophages
* Cell redox homeostasis
* Tolerance by Mtb to nitric oxide produced by macrophages
* Propanoate metabolism
* Pyruvate metabolism
* Biosynthesis of unsaturated fatty acids
* TP53 Regulates Metabolic Genes

Here we can see that genes related to the metabolism of energy-consuming processes or pathways involved in the synthesis of macromolecules, such as fatty acids and amino acids are downregulated which might indicate an attempt to conserve energy in nutrient-poor environments as a survival strategy.


## Upregulated genes

Upregulation of genes usually signifies an increase in their products and hence significance of their function under different conditions. The common upregulated genes from the present analysis in comparison with the paper are:

_"dppE"   "oppB"   "dppC"   "gspA_1" "gspA_2" "yghA"   "purD"   "purH"   "purN"   "purM"   "purL" _


By utilizing the Pathway Commons, the below paths were associated with them:

* inosine-5'-phosphate biosynthesis II
* purine nucleotides de novo biosynthesis II
* One carbon pool by folate
* Xanthinuria Type I
* Xanthine Dehydrogenase Deficiency (Xanthinuria)
* Adenine Phosphoribosyltransferase Deficiency (APRT)
* Myoadenylate Deaminase Deficiency
* Xanthinuria Type II
* Mitochondnate Lyase Deficiency
* Adenosine Deaminase Deficiency
* Thioguanine Action Pathway
* Azathioprine Action Pathway
* Mercaptopurine Action Pathway
* Purine metabolism
* Purine ribonucleoside monophosphate biosynthesisduria
* Adenylosuccinate Lyase Deficiency
* Adenosine Deaminase Deficiency
* Purine Metabolism
* Thioguanine Action Pathway
* Azathioprine Action Pathway
* Mercaptopurine Action Pathway

Indeed as found in the paper, genes related to purine metabolism are appear to be upregulated. Additionally genes related to deficiencies are upregulated which indicates the attempts of the bacteria to survive in an environment with scarce nutrients. 

_As control the BH condition is selected_