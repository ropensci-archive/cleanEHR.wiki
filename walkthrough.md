---
title: "ccdata Walk through"
output: html_document
---

## Initial set up

### Install R and R studio

**R** which is a highly respected, free statistics package used by academics around the world. We recommend additionally installing _RStudio_ --- a _friendly_ interface to R.

1. Download and install R from [here](https://cran.rstudio.com)

2. Download and install RStudio. This is a nice shiny interface for R, and the easiest way to use it. Download it [here](https://www.rstudio.com/products/rstudio/download/). There should be an 'installer' for your operating system.

<div id="r">

  <!-- <h3>R</h3> -->

<!--   <p>
    <a href="http://www.r-project.org">R</a> is a programming language
    that is especially powerful for data exploration, visualization, and
    statistical analysis. To interact with R, we use
    <a href="http://www.rstudio.com/">RStudio</a>.
  </p>
 -->

 <p>Operating specific instructions and links are detailed below</p>
    <div class="col-md-4">
      <h4 id="r-windows">Windows</h4>
      <p>
  Install R by downloading and running
  <a href="http://cran.r-project.org/bin/windows/base/release.htm">this .exe file</a>
  from <a href="http://cran.r-project.org/index.html">CRAN</a>.
  Also, please install the
  <a href="http://www.rstudio.com/ide/download/desktop">RStudio IDE</a>.
      </p>
    </div>
    <div class="col-md-4">
      <h4 id="r-macosx">Mac OS X</h4>
      <p>
  Install R by downloading and running
  <a href="http://cran.r-project.org/bin/macosx/R-latest.pkg">this .pkg file</a>
  from <a href="http://cran.r-project.org/index.html">CRAN</a>.
  Also, please install the
  <a href="http://www.rstudio.com/ide/download/desktop">RStudio IDE</a>.
      </p>
    </div>
    <div class="col-md-4">
      <h4 id="r-linux">Linux</h4>
      <p>
  You can download the binary files for your distribution
  from <a href="http://cran.r-project.org/index.html">CRAN</a>. Or
  you can use your package manager (e.g. for Debian/Ubuntu
  run <code>sudo apt-get install r-base</code> and for Fedora run
        <code>sudo yum install R</code>).  Also, please install the
  <a href="http://www.rstudio.com/ide/download/desktop">RStudio IDE</a>.
      </p>
    </div>
</div>


### Installing the `ccdata` package

The latest version of the `ccdata` package will always be hosted on [github](https://github.com/UCL-HIC/ccdata).

To install from github you will the [devtools](https://cran.r-project.org/web/packages/devtools/index.html) package.

Within R Studio (main left-hand window) enter the following:

```{r devtools, eval=FALSE}
install.packages("devtools")
```

Wait for the installation to be complete, then:

```{r devtools, eval=FALSE}
library(devtools)
```

Once devtools is installed and made available, you can then pull the latest version of `ccdata` onto your machine:

```{r github, eval=TRUE, echo=FALSE} 
install_github("UCL-HIC/ccdata")
```

You may be asked to install additional build tools at this point - hit 'Yes'

_If you recieve an error in the form of_:

```{r github, eval=TRUE, echo=FALSE} 
WARNING: Rtools is required to build R packages, but is not currently installed.

Please download and install Rtools 3.4 from http://cran.r-project.org/bin/windows/Rtools/.
Error: Could not find build tools necessary to build ccdata
```

Download [Rtools](http://cran.r-project.org/bin/windows/Rtools/). If you have installed R version 3.3.x, download and run Rtools33.exe. If you have installed R version 3.2.x or lower, do not use Rtools33.exe but rather choose the most recent "frozen" version that supports the version of R you have installed.

Install R tools - anywhere is fine though within the Program Files/R directory seems cleanest.

During the Rtools install:
* Hit tick-box for 'Extras to build 64 bit R: TCL/TK' (assuming you're running 64bit, otherwise 32bit).
* Check the option to edit the system PATH

![](https://camo.githubusercontent.com/6fc0ce483a14c736ed4aa6da88cf8a0f972b5564/68747470733a2f2f7261772e6769746875622e636f6d2f77696b692f7374616e2d6465762f727374616e2f656469747061746872746f6f6c732e706e67)

##Check if Rtools can be used in R

Close the current R session

Open a new R session

Execute `Sys.getenv("PATH")` to see if Rtools is included in system PATH:
* In the following output you should see `c:\\Rtools\\bin` and `c:\\Rtools\\gcc-4.x-y\\bin` or the equivalent depending on your installation destination.
* If these two do not appear ensure you followed the above instructions
* The simplest option if there has been a mistake or error is to uninstall then re-install Rtools

##Installing `ccdata`

Once R tools is installed hit the `Install` option under the `Packages` tab on the bottom-right window. Then type 'chron' into the Packages text space - ensuring that you're installing from Repository (CRAN, CRANextra).

Once this has loaded select the following Packages from the `packges` tab on the bottom-right window:
* devtools
* yaml
* chron
* compiler
* datasets
* tcltk
* tools
* utils

Ensure these all load correctly

Then enter:

```{r github, eval=TRUE, echo=FALSE} 
install_github("UCL-HIC/ccdata")
```

Finally, load the `ccdata` data

```{r github, eval=TRUE, echo=FALSE} 
library(ccdata)
```

## Working with the `ccd` object

Data from the HIC project is shared in XML format from each site, and then re-assembled into an RData file which contains a single object that we normally call `ccd`. You will be provided with a copy of this data, or be using the raw data on the UCL IDHS.

The `ccd` object contains the raw data with no processing. It is up to you how you want to represent these data. The typical steps involve deciding what fields you want, and with frequency resolution you want to represent the information. The command you will issue will look somehing like this.

```{r eval=FALSE, echo=TRUE} 
ccd <- load("/Users/steve/projects/ac-CCHIC/data/delta_num.RData")
```

```{r eval=FALSE, echo=TRUE} 
dt <- create.cctable(ccd, freq=1, conf=NULL)
```

This uses the raw data (`ccd`) to fill in an empty table with one row per patient per time point with the fields you specify in the configuration file called `analysis.dict` here. 


### Choose your fields

If the `conf` argument is empty (no configuration provided), then the function returns _everything_ from the raw data. However, in most situations, you will want a subset of fields. You provide a list of these fields in a [`YAML`](http://yaml.org/start.html) configuration file.

    NIHR_HIC_ICU_0108:
    NIHR_HIC_ICU_0122:

Fields `NIHR_HIC_ICU_0108` and `NIHR_HIC_ICU_0122` are for heart rate, and the lactate from an arterial blood gas respectively.

Create an empty file, list the fields you want with a colon `:` after each (the colon indicates that these are 'nodes') in the file. Save the file (ideally with a `.yaml` extension), and then give the path to the file to `create.cctable` function.

You can find a full list of fields on the [ccdata wiki](https://github.com/UCL-HIC/ccdata/wiki/Data-set-1.0). For now the fields, must be specified with their NIHR HIC reference number.

### Choose your time cadence

The other argument is for the time cadence of the table you are building. Different fields will have information recorded at different times. In most cases, a 'wide table' with one row per episode per time point and columns for all the fields of interest. is desired.

You need to specify the 'time points', and you do this with the `freq` argument given in hours (e.g. 1,24,0.5,...)

If `freq=1`, then you will create an empty row for every hour between admission and discharge. Where raw data is available for that hour, then it will be filled in. Where no data is available, a 'missing' value will remain.  You can additionally choose to impute missing values is you wish (see later).


So putting this all together, and assuming you have a file called `walkthrough.yaml` that looks like the YAML code snippet above.

```{r eval=TRUE, echo=TRUE} 
library(ccdata)
ccd <- readRDS("/Users/steve/projects/ac-CCHIC/data/delta_num.RDS")     # the raw data
dt <- create.cctable(ccd, freq=24, conf="walkthrough.yaml")   # make a 'wide' table
```

## Cleaning `ccdata`

## Imputing missing data

## Programming utilities

`relabel_cols()` etc.





