## Install R

- Windows: https://cran.r-project.org/bin/windows/base/
- MacOS: https://cran.r-project.org/bin/macosx/
- Linux (Ubuntu): https://cran.r-project.org/bin/linux/ubuntu/

## Download the app

Run this code in a local R console

```r
options(repos = c(getOption("repos"), PANDORA = "https://Pandora-IsoMemo.github.io/drat/"))
```

Load and Install R Package

```r
install.packages("MpiIsoApp")
```

## Start the app

Load and attach package

```r
library("MpiIsoApp")
```

Run the app

```r
MpiIsoApp::startApplication()
```
