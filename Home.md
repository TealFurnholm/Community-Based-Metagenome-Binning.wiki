# Community-Based-Metagenome-Binning - ! under construction !
## Process Overview
1. Contig Analysis:
> These scripts are designed to match the genes of an assembly to genes in a Universal Reference Database.
> Each gene-URDB hit gets a score = %identity x %gene coverage (maximum score: %100 x %100 = 10000).
> Due to orthology, some assembly genes will have many URD hits. 
> The gene-URDB scores are summed for all organisms found from the assembly genes-URDB hits.
> In order of descending score, the minimum number of organisms needed to explain all assembly genes are kept.
> This process removes organisms that had neither unique gene hits nor top-scoring orthology (for multi-matching genes).
> The remaining URD gene hits from the remaining organisms are used to create a gene lowest common ancestor (LCA) and to functionally annotate each gene.
The contig is also given a LCA based on all of it's gene LCAs.
Because of lysogeny - viral genes in a contig are given a viral LCA, but if the contig has other genes that are from cellular organisms, the contig is considered originating from the cellular organism, and thus not 



#### Required Inputs
1. Contig genes .fasta - Prodigal
2. Gene read Coverage
3. Contig assembly .fasta
4. Contig read coverage
4. Gene alignments to the Universal Reference Database/UniProt - Diamond
5. 
Align Genes To The Universal Reference Database
> * Get Gene And Contig Coverage
> * 
