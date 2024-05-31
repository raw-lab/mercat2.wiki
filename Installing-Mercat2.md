 ## Getting started

There are two different ways of installing mercat2: Bioconda Installer and Source Installer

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


