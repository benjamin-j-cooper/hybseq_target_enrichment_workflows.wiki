# Target enrichment plastome analysis


#### This repository contains scripts for off-target plastome recovery, assembly, and analysis from target enrichment data (e.g. Hyb-Seq) 

#### If using the scripts from this repository you must cite

Morales-Briones, D.F., B. Gehrke, H. Chien-Hsun Huang, A. Liston, M. Hong. H.E. Marx, D.C. Tank & Y. Yang.  Analysis of paralogs in target enrichment data pinpoints multiple ancient polyploidy events in *Alchemilla* s.l. (Rosaceae). [ Systematic Biology, syab032](https://doi.org/10.1093/sysbio/syab032)

Yang, Y. and S.A. Smith. 2014. Orthology inference in non-model organisms using transcriptomes and low-coverage genomes: improving accuracy and matrix occupancy for phylogenomics. Molecular Biology and Evolution. [doi:10.1093/molbev/msu245](https://doi.org/10.1093/molbev/msu245)


### Dependencies needed to run the scripts. 


[hybpiper](https://github.com/mossmatters/HybPiper) Version 1.3 (the newer version should work. I recommend downloading using conda, otherwise you will need to also install hybpiper dependencies)

[RAxML](https://github.com/stamatak/standard-RAxML) Version 8.2.11  (newer versions should work)

[Phyx](https://github.com/FePhyFoFum/phyx) Version... (newer versions should work)

[MAFFT](https://mafft.cbrc.jp/alignment/software/) Version 7.307 (newer versions should work)

[OMM_MACSE](https://bioweb.supagro.inra.fr/macse/index.php?menu=pipelines) V2 (newer versions should work)


## Step 1: Make plastome target file

#### First you will need to select a reference genome
The reference you select for the target file can have a big impact on gene recovery.
For details see the [hybpiper documentation](https://github.com/mossmatters/HybPiper/wiki/Troubleshooting,-common-issues,-and-recommendations)

Download the reference plastome to your working directory (here I use the [beta vulgaris genome](https://www.ncbi.nlm.nih.gov/nuccore/NC_059019.1?report=fasta))
Select "coding sequences" and format "FASTA nucleotide" and downlaod. You will then need to manually curate (I used BBedit) the plastome CDS to:		
		
-make fasta headers in appropriate format for hybpiper - rename the fasta headers in "sample.name-gene.name" format.		

\>beta-psbA		
TGACTGCAATTTTAGAGAGACGCGAAAGCGAAAGCCTATGGGGTCGCTTCTGTAACTGGATAACTAGCA	
TGAAAACCGTCTTTACATTGGATGGTTTGGTGTTTTGATGATCCCTACCTTATTGACTGCAACTTCTGT	
TACTTTACGGAAA...	
\>beta-petB		
TGGATGGTTTGGTGTTTTGATGATCCCTACCTTATTGACTGCAACTTCTGTA	
TTTATTATAGCCTTCATTGCTGCTCCTCCAGTAGATATTGATG...		

-remove duplicated genes and short sequences - I removed duplicated genes keeping the longest of the copies, and very short genes < 100 bp.		

save as genus_species_plastome_target_file.fasta

#### add in additional samples to target file with blast		


## Step 2: Download raw reads and run hybpiper 
See Parts 1 & 2 on my [target enrichment orthology page](https://bitbucket.org/Calylophus/target_enrichment_orthology/src/master/)
When running hybpiper, use the plastome_target_file.fasta you created in Step 1		

## Step 3: Make Outgroups from genomes
For instructions on preparing genomes as outgroups see Part 3 on my [target enrichment orthology page](https://bitbucket.org/Calylophus/target_enrichment_orthology/src/master/) 		
I used 4 high quality genomes as outgroups in my PAFTOL Caryophyllaceae plastome analysis. 

## Step 4: Align with OMM_MACSE
See Part 4 on my [target enrichment orthology page](https://bitbucket.org/Calylophus/target_enrichment_orthology/src/master/) 		




