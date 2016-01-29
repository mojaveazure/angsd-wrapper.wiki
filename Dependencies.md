Below is a list of all dependencies for ANGSD-wrapper

| Dependency | Use | Installed Automatically? |
| ---------- | --- | ------------------------ |
| [ANGSD](http://www.popgen.dk/wiki/index.php/ANGSD) | Performs most analyses and serves as the backbone for ANGSD-wrapper | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [ngsF](https://github.com/fgvieira/ngsF) | Estimate inbreeding coefficients | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [ngsPopGen](https://github.com/mfumagalli/ngsPopGen) | Peforms principal component analyses and estimates F<sub>ST</sub> values | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [ngsAdmix](http://popgen.dk/software/index.php/NgsAdmix) | Performs admixture analyses | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [SAMTools](http://samtools.github.io/) | Works with ANGSD for analyses | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [HTSLib](http://www.htslib.org/) | Lets ANGSD work with BAM and CRAM files | *Yes*, upon running `./angsd-wrapper setup dependencies` |
| [Python](https://www.python.org/) | Performs dynamic pre-analysis data processing | **No**, please install on your own |
| [R](https://www.r-project.org/) | Performs some data analyses and provides basis for visualization package | **No**, please install on your own |
| [`shiny`](https://cran.r-project.org/web/packages/shiny/index.html) | R library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
| [`lattice`](https://cran.r-project.org/web/packages/lattice/index.html) | R library used in visualization package | *Yes*, upoon running `angsd-wrapper shiny graphing`|
| [`Hmisc`](https://cran.r-project.org/web/packages/Hmisc/index.html) | R library used in visualization package | *Yes*, upoon running `angsd-wrapper shiny graphing`|
| [`ape`](https://cran.r-project.org/web/packages/ape/index.html) | R library used in visualization package | *Yes*, upoon running `angsd-wrapper shiny graphing`|
| [`data.table`](https://cran.r-project.org/web/packages/data.table/index.html) | R library used in visualization package | *Yes*, upoon running `angsd-wrapper shiny graphing`|
| [`DT`](https://cran.r-project.org/web/packages/DT/index.html) | R library used in visualization package | *Yes*, upoon running `angsd-wrapper shiny graphing`|
| [`shinythemes`](https://cran.r-project.org/web/packages/shinythemes/index.html) | R library used in visualization package | *Yes*, upoon running `angsd-wrapper shiny graphing`|
| [`genomeIntervals`](http://bioconductor.org/packages/release/bioc/html/genomeIntervals.html) | [Bioconductor](http://bioconductor.org/) library used in visualization package | *Yes*, upon running `angsd-wrapper shiny graphing` |
