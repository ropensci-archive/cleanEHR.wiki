# Contents

1. [Installing ccdata](installing-ccdata)
2. [Using ccdata](using-ccdata)
3. [Additional functions in `ccfun`](ccfun)

---

# Install R and R studio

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


# Installing the `ccdata` package

The latest version of the `ccdata` package will always be hosted on [github](https://github.com/UCL-HIC/ccdata). We will also submit a version to [CRAN](https://cran.r-project.org) in due course.

## Installing from Github

You will need the [devtools](https://cran.r-project.org/web/packages/devtools/index.html) package: https://www.rstudio.com/products/rpackages/devtools/.

Within R Studio (main left-hand window) enter the following:

```{r devtools, eval=FALSE}
install.packages("devtools")    # installs devtools from CRAN
library(devtools)               # loads devtools
```

Once `devtools` is installed and made available, you can then pull the latest version of `ccdata` onto your machine:

```{r github, eval=TRUE, echo=FALSE} 
install_github("UCL-HIC/ccdata")
```

### Potential Issues

You may be asked to install additional build tools at this point - hit 'Yes'

_If you recieve an error in the form of_:

```{r github, eval=TRUE, echo=FALSE} 
WARNING: Rtools is required to build R packages, but is not currently installed.

Please download and install Rtools 3.4 from http://cran.r-project.org/bin/windows/Rtools/.
Error: Could not find build tools necessary to build ccdata
```

Download [Rtools](http://cran.r-project.org/bin/windows/Rtools/). If you have installed R version 3.3.x, download and run Rtools33.exe. If you have installed R version 3.2.x or lower, do not use Rtools33.exe but rather choose the most recent "frozen" version that supports the version of R you have installed.

On Mac, install the Xcode command line tools.
On Linux, install the R development package, usually called r-devel or r-base-dev.

Install R tools - anywhere is fine though within the Program Files/R directory seems cleanest.

During the Rtools install:

* Hit tick-box for 'Extras to build 64 bit R: TCL/TK' (assuming you're running 64bit, otherwise 32bit).
* Check the option to edit the system PATH

![](https://camo.githubusercontent.com/6fc0ce483a14c736ed4aa6da88cf8a0f972b5564/68747470733a2f2f7261772e6769746875622e636f6d2f77696b692f7374616e2d6465762f727374616e2f656469747061746872746f6f6c732e706e67)

Check if Rtools can be used in R:

1. Close the current R session
2. Open a new R session
3. Check by typing `Sys.getenv("PATH")` to see if Rtools is included in system path. In the following output you should see `c:\\Rtools\\bin` and `c:\\Rtools\\gcc-4.x-y\\bin` or the equivalent depending on your installation destination.
    * If these two do not appear ensure you followed the above instructions
    * The simplest option if there has been a mistake or error is to uninstall then re-install Rtools

Installing `ccdata`

Once R tools is installed hit the `Install` option under the `Packages` tab on the bottom-right window. Then type 'chron' into the Packages text space - ensuring that you're installing from Repository (CRAN, CRANextra).
Also add 'yaml', 'scales', 'tibble', 'lazyeval' and 'gtable' if these are not already installed.

Once this has loaded select the following Packages from the `packages` tab on the bottom-right window:

* devtools
* yaml
* chron
* compiler
* datasets
* tcltk
* tools
* utils
* gtable
* scales
* lazyeval
* tibble

Alternatively, copy-paste the following into the R console. 

```
install.packages(c("devtools", "yaml", "chron", "compiler", "datasets", "tcltk", "tools", "utils"))
```

Ensure these all load correctly

Then enter:

```{r} 
install_github("UCL-HIC/ccdata")
```

It is possible other Packages will be required for ccdata to install properly; if you recieve an error message the required Package will be highlighted in the error code. Simple install this Package using the method above, reload the required Packages and proceed with the ccdata installation.

Finally, load the `ccdata` data

```{r} 
library(ccdata)
```
## Installing from CRAN

** NOT CURRENTLY AVAILABLE **

```
install.packages("cc-data")
```

---

[Next](using-ccdata)