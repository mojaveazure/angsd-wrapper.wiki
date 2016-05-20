Below is a list of all dependencies for ANGSD-wrapper

| Dependency | Version | Use | Installed Automatically? |
| ---------- | ------- | --- |------------------------- |
| [ANGSD](http://www.popgen.dk/wiki/index.php/ANGSD) | Commit `8b89ba421e97c125f474b2217b710f178c27a51e` | Performs most analyses and serves as the backbone for ANGSD-wrapper | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [ngsF](https://github.com/fgvieira/ngsF) | Commit `c39b6ad35c8512d29f09dc4ffd7b6c30afcebd16` | Estimate inbreeding coefficients | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [ngsPopGen](https://github.com/mfumagalli/ngsPopGen) | Commit `abeabb73b547e067d32d620d6b58a54aad7c0070` | Performs principal component analyses and estimates F<sub>ST</sub> values | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [ngsAdmix](http://popgen.dk/software/index.php/NgsAdmix) | 32 | Performs admixture analyses | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [SAMTools](http://samtools.github.io/) | 1.3 | Works with ANGSD for analyses | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [HTSLib](http://www.htslib.org/) | Commit `306664a776435a1c86d7263f16deb43b30db55fd` | Lets ANGSD work with BAM and CRAM files | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [Python](https://www.python.org/) | 2.7 or higher | Performs dynamic pre-analysis data processing | **No**, please install on your own |
| [R](https://www.r-project.org/) | 3.2.4 | Performs some data analyses and provides basis for visualization package | **No**, please install on your own |
| [`ape`](https://cran.r-project.org/web/packages/ape/index.html) | 3.3 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing`|
| [`BiocGenerics`](https://bioconductor.org/packages/release/bioc/html/BiocGenerics.html) | 0.14.0 | [Bioconductor](http://bioconductor.org/) library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`data.table`](https://cran.r-project.org/web/packages/data.table/index.html) | 1.9.6 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing`|
| `datasets` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`DT`](https://cran.r-project.org/web/packages/DT/index.html) | 0.1 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `Formula` | 1.2-1 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`genomeIntervals`](http://bioconductor.org/packages/release/bioc/html/genomeIntervals.html) | 1.24.1 | [Bioconductor](http://bioconductor.org/) library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `ggplot2` | 1.0.1 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `graphics` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `grDevices` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `grid` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`Hmisc`](https://cran.r-project.org/web/packages/Hmisc/index.html) | 3.17-0 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing`|
| `intervals` | 0.15.1 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`lattice`](https://cran.r-project.org/web/packages/lattice/index.html) | 0.20-33 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing`|
| `methods` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `parallel` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`shiny`](https://cran.r-project.org/web/packages/shiny/index.html) | 0.12.2 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`shinythemes`](https://cran.r-project.org/web/packages/shinythemes/index.html) | 1.0.1 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing`|
| `stats` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `survival` | 2.38-3 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| `utils` | 3.2.4 | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |

