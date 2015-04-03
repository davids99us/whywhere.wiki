The R whywhere package provides species distribution modelling with advanced features:

* mapping the distribution of species from presence only or presence/absence data 
* user supplied or cloud-based environmental data sets
* explains by small conjunctive expression
* robust fuzzy set methods works on arbitrary response functions 
* scales linearly on number of data sets
* implements the species modelling algorithm called WhyWhere documented in the article 
    "Improving ecological niche models by data mining large environmental datasets for surrogate models" 
    by David R.B. Stockwell in Ecological Modelling Volume 192, Issues 1–2, 15 February 2006, Pages 188–196. [PDF](http://arxiv.org/abs/q-bio/0511046)

##Installation

### To install development version in R
    >library(devtools)
    >install_github("davids99us/whywhere", build_vignettes = FALSE)

### Documentation
Main wrapper function

    >?ww

Then go to index.

### Example
    >result=ww(Bradypus_Pres,Bradypus_files)
    >plot.dseg(result)