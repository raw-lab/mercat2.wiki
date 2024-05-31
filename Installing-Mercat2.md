 ## Getting started

There are two different ways of installing MerCat2: Bioconda Installer and Source Installer

> [!NOTE]
> Installing Conda should be done first before running any of these options on the terminal, download  [Conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) to install the latest version to your device


***


### Option 1: Bioconda Installer
1. Install mamba using conda


```bash 
conda activate base
conda install mamba
```

> [!IMPORTANT] 
> Make sure you install mamba in your base conda environment. We have found that mamba is faster than conda for installing packages and creating environments. Using conda might fail to resolve dependencies.

2. Install MerCat2

This step is done via Bioconda

```bash
mamba create -n mercat2 -c conda-forge -c bioconda mercat2
conda activate mercat2
```


***


### Option 2: Source Installer

1. Clone mercat2 from github

2. Run install_mercat2.sh to install all required dependencies

This script creates a conda environment for you

```bash
git clone https://github.com/raw-lab/mercat2.git
cd mercat2
bash install_mercat2.sh
conda activate mercat2
```


***

## Copyright  
This is copyrighted by University of North Carolina at Charlotte, Jose L. Figueroa III, Andrew Redinbo, and Richard Allen White III.  All rights reserved.  DeGenPrime is a bioinformatic tool that can be distributed freely for academic use only. Please contact us for commerical use. The software is provided “as is” and the copyright owners or contributors are not liable for any direct, indirect, incidental, special, or consequential damages including but not limited to, procurement of goods or services, loss of use, data or profits arising in any way out of the use of this software.<br />

## Citing Mercat

If you are publishing results obtained using MerCat2, please cite: <br />
Figueroa JL*, Redinbo A*, Panyala A, Colby S, Friesen M, Tiemann L, White III RA. 2024. <br />
MerCat2: a versatile *k-mer* counter and diversity estimator for database-independent property analysis obtained from omics data <br />
*Bioinformatics Advances*, vbae061 [Bioinformatics Advances](https://doi.org/10.1093/bioadv/vbae061) <br />
*Co-first authors <br />

BioRxiv pre-print<br />
Figueroa JL, Panyala A, Colby S, Friesen M, Tiemann L, White III RA. 2022.  <br />
MerCat2: a versatile *k-mer* counter and diversity estimator for database-independent property analysis obtained from omics data.  <br />
[bioRxiv](https://www.biorxiv.org/content/10.1101/2022.11.22.517562v1)   <br />


### CONTACT
