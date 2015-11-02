This method calculates Abbababa statistics using [ANGSD](http://www.popgen.dk/angsd/index.php/Main_Page). Please see ANGSD's [tutorial page](http://popgen.dk/angsd/index.php/Abbababa) for full details on this method.

# This method is **NOT** yet implemented

## Basic Usage

To run this method, use the following command

```shell
angsd-wrapper Abbababa Abbababa_Config
```

where `Abbababa_Config` is the full path to the configuraiton file for the 2D site frequency spectrum and Fst estimations.

## Input files

All inputs should be specified in `Abbababa_Config`.

### Common Variables
This method does make use of [`Common_Config`](https://github.com/mojaveazure/angsd-wrapper/wiki/Common-Config), those that are used are listed below:

| Variable | Function |
| -------- | -------- |
| `ANC_SEQ` | Path to ancestral sequence |
| `REF_SEQ` | Path to reference sequence |
| `PROJECT` | Name given to all outputs in ANGSD-wrapper |
| `SCRATCH` | Place to store files, the full path is `SCRATCH/Project/2DSFS` |
| `REGIONS` | Limit the scope of ANGSD-wrapper to certain regions |

#### Necessary input files
- `data/TAXON_samples.txt` bam list
- `data/TAXON_F.txt` inbreeding coefficients

## Output files

- `results/TAXON.abbababa.txt`
- `results/TAXON.D.abbababa`
- `results/TAXON.D.arg`

## Mandatory `ABBA_BABA_TAXON.conf` Variables

- `TAXON`

## Optional `ABBA_BABA_TAXON.conf` Variables

- `UNIQUE_ONLY` uniquely mapped reads (default=0)
- `MIN_BASEQUAL` minimum base quality (default=20)
- `BAQ` adjust qscores around indels (as SAMtools) (default=1)
- `MIN_IND` minimum number of individuals needed to use site (default=1)
- `MIN_MAPQ` minimum base mapping quality to use (default=30)
- `N_CORES` number of cores to use (default=32)
- `DO_FASTA` create fasta file (default=2)
- `DO_COUNTS` count bases at each site after filtering (default=1)
- `DO_ABBABABA` sample a random base at each position (default=1)
- `CHECK_BAM_HEADERS` check bam headers (default=0)
- `BLOCKSIZE` size of each block. **choose a number higher than LD in the populations** (default=1000)