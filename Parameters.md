This is a list of all possible parameters for various methods in ANGSD-wrapper

## `DO_MAF`
### Function
Calculate allele frequencies

### Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Calculate per-site frequencies |
| 1 | Frequency with fixed major and minor alleles |
| 2 | Frequency, with fixed major alleles and unkown minor alleles |
| 4 | Frequency from genotype probabilities |
| 8 | AlleleCounts-based methods using known major and minor alleles |
| NB | Suppress file dumping if frequency is negative |

### Methods that use this parameter
 - [2D Site Frequency Spectrum and Fst Estimations](https://github.com/mojaveazure/angsd-wrapper/wiki/2D-Site-Frequency-Spectrum-and-Fst)


## `DO_POST`
### Function
Calculate the posterior probability

### Values
| Possible value | Meaning |
| -------------- | ------- |
| 0 | Calculate posterior probability from genotype probabilities |
| 1 | Use the per-site frequency as a prior |
| 2 | Use a uniform prior |

### Methods that use this parameter
 - [2D Site Frequency Spectrum and Fst Estimations](https://github.com/mojaveazure/angsd-wrapper/wiki/2D-Site-Frequency-Spectrum-and-Fst)
