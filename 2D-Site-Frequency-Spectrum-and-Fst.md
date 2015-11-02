This method calculates a 2D site frequency spectrum as well as estimates Fst using [ANGSD](http://www.popgen.dk/angsd/index.php/Main_Page) and [ngsPopGen](https://github.com/mfumagalli/ngsPopGen). Please see ANGSD's [tutorial page](http://popgen.dk/angsd/index.php/2d_SFS_Estimation) and the [tutorial page](https://github.com/mfumagalli/ngsTools/blob/master/TUTORIAL.md) at ngsTools for full details.

## Basic Usage

To run this method, use the following command

```shell
angsd-wrapper 2DSFS 2D_SFS_Fst_Config
```

where `2D_SFS_Fst_Config` is the full path to the configuraiton file for the 2D site frequency spectrum and Fst estimations.

## Input files

All inputs should be specified in `2D_SFS_Fst_Config`.

### Common Variables
This method does make use of [`Common_Config`](https://github.com/mojaveazure/angsd-wrapper/wiki/Common-Config), those that are used are listed below:

| Variable | Function |
| -------- | -------- |
| `ANC_SEQ` | Path to ancestral sequence |
| `REF_SEQ` | Path to reference sequence |
| `PROJECT` | Name given to all outputs in ANGSD-wrapper |
| `SCRATCH` | Place to store files, the full path is `SCRATCH/Project/2DSFS` |
| `REGIONS` | Limit the scope of ANGSD-wrapper to certain regions |

### Method-Specific Variables
These variables are specific to this method:

| Variable | Function |
| -------- | -------- |
| `GROUP_1` | The name of the first population |
| `G1_SAMPLE_LIST` | A list with the full file path to all BAM files in `GROUP_1`|
| `G1_INBREEDING` | A list of inbreeding coefficients for `GROUP_1` |
| `GROUP_2` | The name of the second population |
| `G2_SAMPLE_LIST` | A list with the full file path to all BAM files in `GROUP_2`|
| `G2_INBREEDING` | A list of inbreeding coefficients for `GROUP_2` |

## Method Parameters
The parameters for this method can be tweaked as necessary, they have been set for optimal generalized function:

| Parameter | Function |
| --------- | -------- |
| `DO_SAF` | Creates a site frequency spectrum |
| `UNIQUE_ONLY` | Use uniquely mapped reads only |
| `MIN_BASEQUAL` | Minimum base quality score |
| `BAQ` | Adjust Q scores around indels |
| `MIN_IND1` | Minimum number of individuals in `GROUP_1` needed to use this site |
| `MIN_IND2` | Minimum number of individuals in `GROUP_2` needed to use this site |
| `GT_LIKELIHOOD` | Estimates genotype likelihoods |
| `MIN_MAPQ` | Minimum base mapping quality |
| `N_CORES` | Number of cores to use, please do not set above the limits of your system |
| `DO_MAJORMINOR` | Estimate major/minor alleles |
| `DO_MAF` | Calculate per-site frequencies |
| `DO_POST` | Calculate the posterior probability using per-site frequencies |
| `BLOCKSIZE` | Number of site in each chunk |
| `OVERRIDE` | If `true`, will recalculate files that already exist |

## Output files
> *To be fixed*

- `results/TAXON1_Intergenic.arg` details of arguments
- `results/TAXON1_Intergenic.saf` site frequency data
- `results/TAXON1_Intergenic.mafs.gz` minor allele frequencies
- `results/TAXON1_Intergenic.saf.pos.gz` position data of the saf file
- `results/TAXON2_Intergenic.arg` details of arguments
- `results/TAXON2_Intergenic.saf` site frequency data
- `results/TAXON2_Intergenic.mafs.gz` minor allele frequencies
- `results/TAXON2_Intergenic.saf.pos.gz` position data of the saf file
- `results/intersect.TAXON1.TAXON2_intergenic.txt` overlapping sites of both taxa
- `results/intersect.TAXON1.TAXON2_intergenic.txt.bin` binary intersect file
- `results/intersect.TAXON1.TAXON2_intergenic.txt.idx` intersect file index
- `results/TAXON1_Intergenic_Conditioned.arg` details of arguments
- `results/TAXON1_Intergenic_Conditioned.saf` site frequency data
- `results/TAXON1_Intergenic_Conditioned.mafs.gz` minor allele frequencies
- `results/TAXON1_Intergenic_Conditioned.saf.pos.gz` position data of the saf file
- `results/TAXON2_Intergenic_Conditioned.arg` details of arguments
- `results/TAXON2_Intergenic_Conditioned.saf` site frequency data
- `results/TAXON2_Intergenic_Conditioned.mafs.gz` minor allele frequencies
- `results/TAXON2_Intergenic_Conditioned.saf.pos.gz` position data of the saf file
- `results/2DSFS_Intergenic.TAXON1.TAXON2.sfs` 2DSFS results

The `2DSFS_Intergenic.*.sfs` file will contain the 2DSFS results in matrix form. Files labeled as `Conditioned` are the results of the second SFS calculation conditioned on sites in the intersect file. The intersect file is needed for Fst analysis.
