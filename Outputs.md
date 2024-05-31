## Output Folders 

Results are stored in the output folder (default 'mercat_results' of the current working directory)
  - The 'report' folder contains an html report with interactive plotly figures
    - If at least 4 samples are provided a PCA plot will be included in the html report
  - The 'tsv' folder contains counts tables in tab separated format
    - If protein files are given, or the ```-prod ``` option, a .tsv file is created for each sample containing k-mer count, pI, Molecular Weight, and Hydrophobicity metrics
    - If nucleotide files are given a .tsv file is created for each sample containing k-mer count and GC content
  - If .fastq raw reads files are used, a 'clean' folder is created with the clean fasta file.
  - If the ``` -prod``` option is used, a 'prodigal' folder is created with the amino acid .faa and .gff files
  - If the ``` -fgs``` option is used, a 'fgs' folder is created with the amino acid .faa file

![GitHub Logo](https://github.com/raw-lab/mercat2/raw/master/doc/PCA.png)


***
