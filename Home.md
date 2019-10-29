Welcome to the TILPRED wiki!

### Package Installation

TILPRED requires [doParallel](https://cran.r-project.org/web/packages/doParallel/index.html), [doRNG](https://cran.r-project.org/web/packages/doRNG/index.html) and the Bioconductor packages [AUCell](https://bioconductor.org/packages/release/bioc/html/AUCell.html) and [SingleCellExperiment](https://bioconductor.org/packages/release/bioc/html/SingleCellExperiment.html)


```
install.packages(c("doParallel","doRNG"))
install.packages("BiocManager")
library(BiocManager)
BiocManager::install("AUCell")
BiocManager::install("SingleCellExperiment")
```

To install TILPRED directly from the GitHub Repo use [devtools](https://cran.r-project.org/web/packages/devtools/index.html)

```
install.packages("devtools")
library(devtools)
install_github("carmonalab/TILPRED")
```

### Package usage

Run TILPRED on a SingleCellExperiment object containing the single-cell expression matrix of CD8 T cells (Automatic cell type detection coming soon, meanwhile make sure to remove non CD8 T cells from your matrix) 
```
sce.pred <- predictTilState(sce)
```

View output
```
table(sce.pred$predictedState)
head(sce.pred$stateProbabilityMatrix)
```

For a running example please see this [R Notebook](https://github.com/carmonalab/testTILPRED)