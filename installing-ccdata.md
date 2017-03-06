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

You will need the [devtools](https://cran.r-project.org/web/packages/devtools/index.html) package: https://www.rstudio.com/products/rpackages/devtools/.

Within R Studio (main left-hand window) enter the following:

```{r devtools, eval=FALSE}
install.packages("devtools")    # installs devtools from CRAN
library(devtools)               # loads devtools
```

Once `devtools` is installed and made available, you will then need to install `cleanEHR`


```{r} 
install.packages("cleanEHR")
library(cleanEHR)               # loads cleanEHR
```

You can see more information on the cleanEHR package [here](https://github.com/CC-HIC/cleanEHR).

## Installing from CRAN

Within R Studio hit the Install option with the Packages tab and type `cleanEHR` into the search box. This will automatically install the latest version of cleanEHR and all dependencies.

---

[Next](using-ccdata)