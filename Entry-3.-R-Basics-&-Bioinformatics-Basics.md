# R Basics & Bioinformatics Basics
### Objective
* Review the materials here [R Basics](https://bcb420-2020.github.io/R_basics/) & here [Bioinfo Basics](https://bcb420-2020.github.io/Bioinfo_Basics/)
* Prepare for the upcoming [quiz](https://github.com/bcb420-2020/General_Course_Info/wiki#Quiz) that is 20% of the grade
* Includes All of basic course prep, R basics, and the 4 units in Bioinformatics Basics
  * Abstractions, Storing Data, Bioinformatics DBs, NCBI Data Services
### Time
* Date: 1/14
* Time Expected: 4h
* Time Taken: 

### Progress
<B> R Basics </B>
* Basic Functions
```R
library() # lists the packages installed on computer
search() # shows which packages are currently loaded
browseVignette(package = "name") # to view the vignette associated with the package
library(help = "name") # To view the available functions in the package
library(seqinr)
ls("package:seqinr") # lists all the functions in seqinr when loaded
data(package="seqinr") # lists all the data set in seqinr package
data(aaindex, package = "seqinr") # loads aaindex dataset
?aaindex # List of 544 physicochemical and biological properties for the 20 amino-acids
getwd() # get current working directory
setwd() # set working directory
```
* [CRAN Task Views](https://cran.r-project.org/web/views/) allow us to check which packages are available under different themes, such as Bayesian Inference, Finance, Genetics, and many more.
* After a new R session (process) is started, from the project's main directory, the .RProfile is sourced, the .RData is loaded, the .RHistory file is loaded into the RStudio History panel, and current working directory is set to the project's directory. [<sup>1</sup>](#References)
* You can clone a new git project under `File -> New Project`


***

<B> Bioinformatics Basics </B>
#### 1. Abstractions for Bioinformatics
* Abstract biology so that it is computable, although beware that abstraction is not biology
  * Example: Theoretical physicists modelling tie tying as persistent random walks on a triangular lattice. Because now steps of tie tying are random walks on a triangular lattice, we can come up with additional rules to compute properties.
  * To make biology computable, need to rigorously define the system of objects and their categories and relationships (i.e. what people are doing in gene ontology)
    * Ontology: Set of terms with controlled vocab plus a set of relationships between them
  * Current definitions are insufficient because either knowledge has gone beyond the original idea we were trying to subsume with a term like gene or pathway, or inconsistent formal meaning of terms leads to ambiguities like function, or technical meaning of the terms are often misused like homology.
* No best abstraction, but there are most fit abstractions for certain tasks

### Conclusion
Most of this unit was a repeat from BCH441 I took last semester.

### References
1. RStudio Support. (2019, December 26). Using Projects. Retrieved from https://support.rstudio.com/hc/en-us/articles/200526207-Using-Projects. 