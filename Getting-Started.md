If you should run into any problems, please read the [**FAQ**](https://github.com/Pandora-IsoMemo/drat/wiki/FAQ) and the [**How to report bugs**](https://github.com/Pandora-IsoMemo/drat/wiki/How-to-report-bugs) section first!

# Install app in a docker container (preferred)

## Install docker

* Windows: https://docs.docker.com/desktop/windows/install/
* MacOS: https://docs.docker.com/desktop/install/mac-install/
* Linux: https://docs.docker.com/desktop/install/linux-install/

## Download and install docker image

Run this code in a local terminal 

```
docker pull ghcr.io/pandora-isomemo/iso-app:main`
```

## Start the application

Start the App with this command:

```
docker run -p 3838:3838 ghcr.io/pandora-isomemo/iso-app:main
```

Now you can access the app locally via your web browser at `http://0.0.0.0:3838`

---

# Install app with all dependencies locally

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
