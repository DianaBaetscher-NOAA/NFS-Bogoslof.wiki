Following Kim's excellent instructions for installing and setting up a config file for dadasnake...

```
4) OPTIONAL: Install snakemake via conda:
If you want to use snakemake via conda (and you've set SNAKEMAKE_VIA_CONDA to true), install the environment (as recommended by Snakemake https://snakemake.readthedocs.io/en/stable/getting_started/installation.html):
$ conda install -c conda-forge mamba
$ mamba create --prefix $PWD/conda/snakemake_env
$ conda activate $PWD/conda/snakemake_env
$ mamba install -c conda-forge -c bioconda snakemake
$ conda deactivate

## Need Giles to help with sedna install?

(base) [dbaetscher@node01 ~]$ conda install -c conda-forge mamba
Collecting package metadata (current_repodata.json): done
Solving environment: done


==> WARNING: A newer version of conda exists. <==
  current version: 4.12.0
  latest version: 24.3.0

Please update conda by running

    $ conda update -n base conda



## Package Plan ##

  environment location: /opt/bioinformatics/miniconda3

  added / updated specs:
    - mamba


The following packages will be downloaded:

    package                    |            build
    ---------------------------|-----------------
    ca-certificates-2024.2.2   |       hbcca054_0         152 KB  conda-forge
    certifi-2024.2.2           |     pyhd8ed1ab_0         157 KB  conda-forge
    openssl-1.1.1w             |       h7f8727e_0         3.7 MB
    ------------------------------------------------------------
                                           Total:         4.0 MB

The following packages will be UPDATED:

  ca-certificates                       2023.5.7-hbcca054_0 --> 2024.2.2-hbcca054_0
  certifi                             2023.5.7-pyhd8ed1ab_0 --> 2024.2.2-pyhd8ed1ab_0
  openssl                                 1.1.1u-h7f8727e_0 --> 1.1.1w-h7f8727e_0


Proceed ([y]/n)? y


Downloading and Extracting Packages
certifi-2024.2.2     | 157 KB    | ################################################################################################################################################################### | 100% 
ca-certificates-2024 | 152 KB    | ################################################################################################################################################################### | 100% 
openssl-1.1.1w       | 3.7 MB    | ################################################################################################################################################################### | 100% 
Preparing transaction: done
Verifying transaction: failed

EnvironmentNotWritableError: The current user does not have write permissions to the target environment.
  environment location: /opt/bioinformatics/miniconda3
  uid: 1184
  gid: 1184
```