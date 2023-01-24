first start by making a directory (I like to put this in my hybpiper_output directory, but you can store it anywhere you like):
`mkdir outgroup_genomes`

and enter this directory:

`cd outgroup_genomes`

In your outgroup_genomes directory, make a directory for each outgroup:

`mkdir beta_vulgaris`

Download the fasta files for the genome CDS's of your choosing into the outgroups' directory. In this example, I use [beta vulgaris](https://www.ncbi.nlm.nih.gov/nuccore/NC_059019.1?report=fasta) and downloaded the CDS manually onto my computer (you could use NCBI command line tools to do this directly to your remote workstation) and then I used filezilla to upload to my project directory.

Then, for each outgroup from the outgroups' named folder run [blast2fasta.py](https://github.com/benjamin-j-cooper/phylo_genomic_utilities) referencing the target file you used for hybpiper:

`python blast2fasta.py -i EL10_2_2.cdna.fa -o beta_vulgaris -q ../../caryophyllaceae_filtered_target_file.fasta -t nucl`

Followed by [targets2hybpiper_directory](https://github.com/benjamin-j-cooper/phylo_genomic_utilities), referencing the genelist.txt file you created earlier in the hybpiper_output directory.

`python targets2hybpiper_directory.py -s beta_vulgaris_CDS_outgroup -g ../../genelist.txt		`

*Make sure you at the chosen names of your outgroups' directory (-s) from this step to the sample_names.txt file located in the hybpiper_output directory. 

Finally, copy the newly created hybpiper-structured outgroup directory and subdirectories to your hybpiper_output root directory:

`cp -r beta_vulgaris_CDS_outgroup ../../	`	

Now you are ready to gather assemblies from hybpiper (including outgroups) by gene using hybpipers built in tools.