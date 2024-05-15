# Correction of Flye assembly with Pilon and Assembly with Spades

See under [Genome Assembly page](https://github.com/AgapiSim/Genome_Analysis/wiki/III.-Genome-Assembly-&-Evaluation)

# Plasmid Identification

An additional step in the present analysis was to identify the plasmid in our samples. The genomic data were obtained from _E. faecium_ strain E745 that was isolated from a rectal swab of a hospitalized patient. Although the strain was extracted from one patient, variations between the different plasmids in the bacteria are expected due to genomic plasmicity, population dynamics and other evolutionary forces. Typically, the expected number of plasmids for the _E. faecium_ bacteria is from two to six, however, the precise number of plasmids is difficult to define due to strain variability, environmental conditions, and genetic diversity within the bacterial populations.

For the plasmid identification, the web tool [PlasmidFinder](https://cge.food.dtu.dk/services/PlasmidFinder/) was used. As an input, the SPades assembly was employed, Select database: Gram Positive, Select threshold for minimum % identity: 95% and Select minimum % coverage: 20%. Even when Select minimum % coverage was set to 60% or 40% the same results were produced. Here are the results:

| Database | Plasmid | Identity | Query / Template length | Contig | Position in contig | Note           | Accession number |
|----------|---------|----------|-------------------------|--------|---------------------|----------------|------------------|
| Rep3     | rep29   | 100      | 738 / 738               | NODE_8_length_9373_cov_146.758532 | 108..845   | EFAU085p4001(Aus0085p4) | Aus0085          |
| Inc18    | rep1    | 100      | 1491 / 1491             | NODE_6_length_31723_cov_213.337470 | 9834..11324 | repE(pAMbeta)          | AF007787         |
| Inc18    | rep2    | 100      | 1494 / 1494             | NODE_6_length_31723_cov_213.337470 | 20178..21671 | orf1(pRE25)            | X92945           |
| Inc18    | repUS7  | 100      | 1602 / 1602             | NODE_4_length_62897_cov_74.026034  | 21672..23273 | rep(pMG1)              | AB206333         |
| RepA_N   | rep17   | 100      | 1041 / 1041             | NODE_7_length_12383_cov_107.938514 | 4055..5095  | CDS29(pRUM)            | AF507977         |
| RepA_N   | repUS15 | 99.71    | 1041 / 1041             | NODE_3_length_223476_cov_101.276715 | 219456..220496 | repA(pNB2354p1)       | CP004064         |

As seen on the table above, six plasmids were found in total with their sequences belonging to 4 different contigs. 

_Note: the term contig referees to the scaffolds produced by SPades_
