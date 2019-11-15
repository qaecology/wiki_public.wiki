This page contains information and links to resources on coding and statistics.

##### Table of Contents  
[Research tools & cloud computing resources](#restools)  
[Using R](#usingr)  
[General coding](#gencode)  
[General statistics notes](#statsnotes)  
[Machine learning & modelling](#ml)  
[Models in Stan](#stanmodels)  
[Spatial data](#spatial)  
[Making a website](#websites)  
[Version control with git](#usinggit)  
[Reproducibility](#reproduce)  
[Structured decision making](#sdmaking)  
[Introduction to *unmarked*](#unmarked)   
[Species distribution modelling](#species_distribution_modelling)

<a name="restools"/>

## Research tools & computing resources
- The university has a [series of blog posts](http://blogs.unimelb.edu.au/23researchthings/) on digital tools relevant to research. These posts cover data management, referencing, literature searches, statistical software, and more. Worth a look.
- The university has several cloud computing options available (for free) to staff and students. [Details here](https://docs.cloud.unimelb.edu.au). The "Getting Started" and "Guides" tabs have good information on the different services available and how to access them.
  - One guide that is probably relevant to many of us is the [intro to RStudio Server.](https://docs.cloud.unimelb.edu.au/guides/application_rstudio/)


<a name="usingr"/>

## Using R
- [Basic introduction to R](http://www.datacarpentry.org/R-ecology-lesson/) prepared by [Data Carpentry](http://www.datacarpentry.org/).
- [R for cats](https://rforcats.net/) is a light-hearted introduction to R.
- [R for Data Science](http://r4ds.had.co.nz/) is a comprehensive introduction to R.
- A [tutorial](https://htmlpreview.github.io/?https://github.com/qaecology/wiki_public/blob/master/coding_club_demos/parallel-r-demo.html) on parallel R.  
- A [tutorial](https://github.com/egouldo/Reproducible-Toy/blob/master/vignettes/dplyr_demo_ecol_data.md) on using dplyr and tidyr.  
- [Tidyverse documentation](https://www.tidyverse.org/), comprehensive documentation and worked examples for pretty much all of the Tidyverse/Hadley Wickham-verse packages, including:
  - [tidyr](http://tidyr.tidyverse.org/) (formatting data for analyses),
  - [dplyr](http://dplyr.tidyverse.org) (manipulating/transforming/otherwise wrangling data),
  - [ggplot2](http://ggplot2.tidyverse.org/) (pretty pictures),
  - [readr](http://readr.tidyverse.org/) (reading tabular data),
  - [readxl](http://readxl.tidyverse.org) (painless reading excel data), and
  - [purrr](http://purrr.tidyverse.org/) (better function doing to many things).

  *Some of it is hidden, but try "packagename.tidyverse.org" and you might find it.*
- [An introduction and guides](https://zoonproject.github.io/zoontutorials/) to zoon, an R package to build, share, and test species distribution models. If you want to know more about the zoon project, check out [this paper](http://onlinelibrary.wiley.com/doi/10.1111/2041-210X.12858/abstract).
- [A work-in-progress repository for Introductory R resources](https://github.com/AugustHao/Augusts_R_beginner_workshop) maintained at QAEco.
- [YaRrr! The Pirate’s Guide to R](https://bookdown.org/ndphillips/YaRrr/): an online book for introductory R (with a pun for name of course).

<a name="gencode"/>

## General guides to coding
- Why should you bother learning to write code? [This article](http://www.nature.com/nature/journal/v541/n7638/full/nj7638-563a.html) in Nature discusses the benefits of coding for research and has several links to workshops and online courses that assume no prior knowledge of coding.  
- [This](https://peerj.com/collections/50-practicaldatascistats/) PeerJ preprint collection has articles on practical data science. These cover topics such as version control, data sharing, decluttering R workflows, and data management in R.  
- The [Software Carpentry](https://software-carpentry.org/) organisation run workshops on a range of topics, including version control, Unix, Python, and R. They have a list of lessons and material (freely available) on their [website](https://software-carpentry.org/lessons/), and regularly run workshops on campus through [Research Platforms](http://melbourne.resbaz.edu.au/catalogue).

<a name="statsnotes"/>

## General statistics notes
- [Video lectures](https://www.youtube.com/watch?v=WFv2vS8ESkk) by Richard McElreath, author of the book Statistical Rethinking.  
- Information on [design matrices](http://genomicsclass.github.io/book/pages/expressing_design_formula.html) for fixed or random effects parameters here.  
- Click [here](files/reading-equations.pdf "Reading equations") to download a pdf version of a powerpoint presentation on reading and writing regression equations. From the QAEco Coding & Math Club session on Oct 5 2017.
- A short [presentation](https://cdn.rawgit.com/qaecology/wiki_public/master/coding_club_demos/hier-models.html) on hierarchical models from the QAEco Coding & Math Club session on May 31 2018.  

<a name="ml"/>

## Machine learning & modelling
- [Statistical Learning (Self-Paced)](https://lagunita.stanford.edu/courses/HumanitiesSciences/StatLearning/Winter2016/about) - a free online course for supervised learning by Trevor Hastie and Robert Tibshirani
- [An Introduction to Statistical Learning](http://www-bcf.usc.edu/~gareth/ISL/) with Applications in R (book)
- [The Elements of Statistical Learning:](https://web.stanford.edu/~hastie/ElemStatLearn//) Data Mining, Inference, and Prediction (book)
- [Spatial Cross-Validation of Species Distribution Models in R:](https://methodsblog.com/2018/11/29/blockcv-english/) Introducing the blockCV Package

<a name="stanmodels"/>

## Bayesian models in Stan
This section contains links and resources/tips for using Stan. Much of this material assumes familiarity with Bayesian inference.  
- [Sorensen et al. 2016](http://www.ling.uni-potsdam.de/~vasishth/pdfs/SorensenHohensteinVasishth2016.pdf) and [Sorenson & Vasishth 2015](https://arxiv.org/pdf/1506.06201.pdf) are two very helpful papers with detailed instructions and easy to read code (both the R scripts and Stan files) to build up hierarchical models. 
- [Stan documentation](http://mc-stan.org/users/documentation/) and the [Stan manual](http://www.uvm.edu/~bbeckage/Teaching/DataAnalysis/Manuals/stan-reference-2.8.0.pdf) are helpful resources if you're after some details. 
- [Notes](http://andrewgelman.com/2014/05/26/waic-cross-validation-stan/) on selecting/implementing WAIC v. leave-one-out cross-validation.  

**Note** if you are a Mac user and have upgraded to R 3.4.0 or higher, and Stan is spitting out a generic error message, something like 'C++ exception', then you need to try reinstalling rstan from source.

<a name="spatial"/>

## Working with spatial data  
- A [tutorial](https://cdn.rawgit.com/qaecology/wiki_public/cde86b8d/coding_club_demos/RSwithR.html) on remote sensing with R.   
- [Spatial Data Analysis and Modeling with R](http://rspatial.org/index.html) a very good website that provides materials to learn about spatial data analysis and modelling with R run by Robert Hijman
- [Geocomputation with R](https://geocompr.robinlovelace.net/) a GitHub book with the most updated techniques for working with spatial data in R
- [Introduction to GIS with R](https://www.jessesadler.com/post/gis-with-r-intro/): Spatial data with the sp and sf packages
- [r-spatial website](https://www.r-spatial.org/) with news and updates on the developments of spatial data in R and some useful and informative posts
- [An Exploration of Simple Features for R](https://www.jessesadler.com/post/simple-feature-objects/): Building sfg, sfc, and sf objects from the sf package
- A twelve-part [online course](https://data.cdrc.ac.uk/tutorial/an-introduction-to-spatial-data-analysis-and-visualisation-in-r) covering spatial data analysis and visualisation in R.  
- The [spatial@Melbourne initiative](http://spatial.unimelb.edu.au/) is relevant to anyone interested in spatial data analysis
- Useful R spatial cheatsheets:
  * [simple features (sf)](https://github.com/rstudio/cheatsheets/raw/master/sf.pdf) - tools for working with spatial vector data: points, lines, polygons...
  * [cartography](https://github.com/rstudio/cheatsheets/raw/master/cartography.pdf) - thematic maps with spatial objects
  * [leaflet](https://github.com/rstudio/cheatsheets/raw/master/leaflet.pdf) - interactive maps in R with leaflet

     ![](https://www.rstudio.com/wp-content/uploads/2018/08/cartography-200x141@2x.png)

<a name="websites"/>

## Making a website
- For the unadventurous, try [blogdown](https://bookdown.org/yihui/blogdown/) as it ties in with the R/RMarkdown ecosystem
- [Hugo](https://gohugo.io/), which blogdown is built on
  - plenty of pre-prepared [themes](https://themes.gohugo.io/); the [academic theme](https://themes.gohugo.io/academic/) seems to be popular for some reason...
- [netlify](https://www.netlify.com/) for free hosting and CI of a hugo/jekyll/whatever-based website

<a name="usinggit"/>

## Version control with Git
- [This](https://git-scm.com/book/en/v2) is the Git book and is worth reading if you want to use Git properly.
- [Here](https://doi90.github.io/lodestar/version-control-with-rstudio.html) is the guide to version control with RStudio from the Coding Club session on 19/04/2018.
- The university has free gitlab access for students and staff at [https://gitlab.unimelb.edu.au/](https://gitlab.unimelb.edu.au/), which includes private and public accounts. You get 10 projects by default but can request increases.
- you can request a GitHub 'educational discount' and get free private repositories for the duration of your stay as a student or academic, via [this link](https://education.github.com/discount_requests/new). Warning: when this ends your private repositories may become public or inaccessible once your pro account expires.
- [Bitbucket](https://bitbucket.org/product) is the opposite model of github, and you can get free private repos but must pay to make them public.

<a name="reproduce"/>

## Reproducibility
- We encourage everyone to check out the [Open Science Framework](https://osf.io/). The OSF is a place to organise projects and collaborators, and has countless options for access permissions, project wikis, and publishing (e.g. adding a DOI to a time-stamped version of your project). The OSF provides some storage, and links directly to a range of other storage options (e.g. figshare, GitHub, Google Drive). The OSF is supported by the [Center for Open Science](https://cos.io/), who provide heaps of training and workshops on using the OSF (and on reproducibility and openness more broadly).  
-  The [Ocean Health Index project](http://ohi-science.org/) is an example of an entirely reproducible and open research workflow. They've helpfully collated some information on the tools they use to make their research fully open and reproducible. You can find this information [here](http://ohi-science.org/news/importance-of-open-data-science-tools). A particularly useful link on this page is a [list of PeerJ preprints](https://peerj.com/collections/50-practicaldatascistats/) on practical skills for data scientists. This covers topics such as version control, sharing data, and efficient R workflows, among others.  
- [This](https://osf.io/zbwr4/wiki/home/) is a link to a modular syllabus for teaching undergrads about open science and reproducibility. It's not 100% finished yet but it's up on the open science framework for all to use and share. Despite the psychology focus, it's very relevant to ecology and could easily be adapted to ecological settings.  
- [A brief comment](http://www.nature.com/news/why-14-ecology-labs-teamed-up-to-watch-grass-grow-1.22457) on how reproducibility ideas might be (and are) applied to ecology.
- [This](https://github.com/ropenscilabs/remake-tutorial) is a tutorial on the [remake](https://github.com/richfitz/remake) package, and [here](https://github.com/jscamac/remake_baad_example) is an example of using remake with docker to reproduce a workflow on any computer.

<a name="sdmaking"/>

## Introduction to structured decision making
- [Here](http://www.uvm.edu/rsenr/vtcfwru/spreadsheets/?Page=sdm/sdm.htm) is a link to an online course in structured decision making, hosted by The University of Vermont. This course is free and has plenty of practical advice on implementing structured decision making.
- [This](http://au.wiley.com/WileyCDA/WileyTitle/productCd-1444333410.html) book and [this](http://onlinelibrary.wiley.com/doi/10.1111/cobi.12165/abstract) paper by Robin Gregory and colleagues are recommended by several QAEco members as useful resources if you're interested in structured decision making.

<a name="unmarked"/>

## Introduction to *unmarked*
- [Here](https://doi90.github.io/lodestar/fitting-occupancy-models-with-unmarked.html) is a guide to fitting occupancy models with imperfect detection with the *unmarked* R package.

<a name="species_distribution_modelling"/>

## Species Distribution Modelling In R
- [Intro guide to the whole SDM process in R by Hijmans & Elith](https://cran.r-project.org/web/packages/dismo/vignettes/sdm.pdf)
- [Boosted regression tree tutorial by Elith & Leathwick](https://cran.r-project.org/web/packages/dismo/vignettes/brt.pdf)
