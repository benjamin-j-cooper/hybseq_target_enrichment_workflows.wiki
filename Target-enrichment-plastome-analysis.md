#### This repository contains scripts for off-target plastome recovery, assembly, and analysis from target enrichment data (e.g. Hyb-Seq) 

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
See Parts 1 & 2 on my [target enrichment orthology page](https://github.com/benjamin-j-cooper/hybseq_target_enrichment_workflows)
When running hybpiper, use the plastome_target_file.fasta you created in Step 1		

## Step 3: Make Outgroups from genomes
For instructions on preparing genomes as outgroups see Part 3 on my [target enrichment orthology page](https://github.com/benjamin-j-cooper/hybseq_target_enrichment_workflows) 		
I used 4 high quality genomes as outgroups in my PAFTOL Caryophyllaceae plastome analysis. 

## Step 4: Align with OMM_MACSE
See Part 4 on my [target enrichment orthology page](https://github.com/benjamin-j-cooper/hybseq_target_enrichment_workflows) 		




