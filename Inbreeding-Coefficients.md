This method calculates inbreeding coefficients using [ngsF](https://github.com/fgvieira/ngsF). Please see the [paper](http://genome.cshlp.org/content/23/11/1852.full) for full details on the method.

## Basic Usage

To run this method, use the following command

```shell
angsd-wrapper Inbreeding Inbreeding_Coefficients_Config
```

where `Inbreeding_Coefficients_Config` is the full path to the configuraiton file for the 2D site frequency spectrum and Fst estimations.

## Input files

All inputs should be specified in `Inbreeding_Coefficients_Config`.

### Common Variables
This method does make use of [`Common_Config`](https://github.com/mojaveazure/angsd-wrapper/wiki/Common-Config), those that are used are listed below:

| Variable | Function |
| -------- | -------- |
| `SAMPLE_LIST` | A list of samples to be used in calculations |
| `SAMPLE_INBREEDING` | A list of inbreeding coefficients, where each line here corresponds to a line in `SAMPLE_LIST` |
| `ANC_SEQ` | Path to ancestral sequence |
| `REF_SEQ` | Path to reference sequence |
| `PROJECT` | Name given to all outputs in ANGSD-wrapper |
| `SCRATCH` | Place to store files, the full path is `SCRATCH/PROJECT/Inbreeding_Coefficients` |
| `REGIONS` | Limit the scope of ANGSD-wrapper to certain regions |

### Method-Specific Variables
This method has *no* method-specifc variables

## Method Parameters
The parameters for this method can be tweaked as necessary, they have been set for optimal generalized function:

| Parameter | Function |
| --------- | -------- |
| `MIN_BASEQUAL` | Minimum base quality score |
| `GT_LIKELIHOOD` | Estimates genotype likelihoods |
| `DO_GLF` | Specify the output filetype |
| `MIN_MAPQ` | Minimum base mapping quality |
| `N_CORES` | Number of cores to use, please do not set above the limits of your system |
| `DO_MAJORMINOR` | Estimate major/minor alleles |
| `DO_MAF` | Calculate per-site frequencies |
| `SNP_PVAL` | P-value cutoff for calling SNPs |
| `OVERRIDE` | If `true`, will recalculate files that already exist |
| `MIN_EPSILON` | Epsilon value for EM converging |
| `SEED` | Set the seed value, used the random number generator by default |

## Output files

| Naming Scheme | Contents |
| ------------- | -------- |
| `PROJECT.approx_indF` | Results from approximate EM calculation, used as a prior for full EM |
| `PROJECT.approx_indF.pars` | Results from approximate EM calculation in binary format |
| `PROJECT.mafs.gz` | Minor allele frequencies |
| `PROJECT.indF` | Inbreeding coefficients |
| `PROJECT.indF.pars` | Inbreeding coefficients in binary format |

Final results are in the `*.indF` file. Files labeled `*.approx.indF` are rough estimate files to speed up analysis in the full EM step of the calculation.
