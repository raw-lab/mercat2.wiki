## Dependencies

MerCat2 runs on python version 3.9 and higher.

### External dependencies

MerCat2 can run without external dependencies based on the options used.  

Required dependencies:

- When a raw read .fastq file is given
  - [Fastqc](<https://www.bioinformatics.babraham.ac.uk/projects/fastqc/>)
  - [Fastp](<https://github.com/OpenGene/fastp>)

- For bacteria/archaea rich samples (-prod option)
  - [Prodigal](<https://github.com/hyattpd/Prodigal>)

- For eukaryote rich samples or general applications (-fgs option)
  - [FragGeneScanRs](<https://github.com/unipept/FragGeneScanRs>)
- Use this script for FragGeneScanRS 

```bash
conda install -c bioconda fastqc fastp prodigal
```

>[!NOTE]
> These are available through BioConda, except FragGeneScanRS, which is included in the MerCat2 distribution.  


***
