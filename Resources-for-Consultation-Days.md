Our consultation days (Tuesday May 5th, Thursday May 7th, and the first half of Friday May 8th) are designed for you to spend your time as you would like with the support of your instructors.

You can review the previous day's instruction materials, work through exercise notebooks we provide, or analyze your own data.

On this page, we've assembled some resources you may find helpful during these sessions. For more information about the structure of consultation days and how to get help, please review [the Consultation days section of the Workshop Structure page](Workshop-Structure#consultation-days).

### Module cheatsheets

The [`modules-cheatsheets` directory](https://github.com/AlexsLemonade/training-modules/tree/1c4bac78c81a772939aa11c8823d5beddbe3b283/module-cheatsheets) of our [GitHub repository of training materials](https://github.com/AlexsLemonade/training-modules) contains Markdown and PDF version of "cheatsheets" that contain tables with short descriptions of functions used throughout training modules and links to documentation.

* Introduction to R/Tidyverse cheatsheet ([View Markdown](https://github.com/AlexsLemonade/training-modules/blob/1c4bac78c81a772939aa11c8823d5beddbe3b283/module-cheatsheets/intro-to-R-tidyverse-cheatsheet.md), [Download PDF](https://github.com/AlexsLemonade/training-modules/raw/1c4bac78c81a772939aa11c8823d5beddbe3b283/module-cheatsheets/intro-to-R-tidyverse-cheatsheet.pdf))
* RNA-seq module cheatsheet ([View Markdown](https://github.com/AlexsLemonade/training-modules/blob/1c4bac78c81a772939aa11c8823d5beddbe3b283/module-cheatsheets/RNA-seq-cheatsheet.md), [Download PDF](https://github.com/AlexsLemonade/training-modules/raw/1c4bac78c81a772939aa11c8823d5beddbe3b283/module-cheatsheets/RNA-seq-cheatsheet.pdf))

You may find these helpful as you review instruction material or work through exercise notebooks.

### Working with your own data on RStudio Server

If you plan on working with your own data during consultations, you may find it helpful to leverage our RStudio Server. 

You can find instructions for working with your own data on RStudio Server [here](https://github.com/AlexsLemonade/training-modules/blob/1c4bac78c81a772939aa11c8823d5beddbe3b283/virtual-setup/working-with-your-own-data.md#working-with-your-own-data). **Please read these instructions carefully.**

We'll reiterate some of the most important points from those instructions below:

* As a rule of thumb, if the data you are working with would be released under controlled access, rather than made publicly available, at the time of publication of a scientific manuscript, it should not be uploaded to our RStudio Server.
* You have 50GB of space available.
If your data is larger than 50GB, please contact an instructor.
* Uploading datasets larger than 1GB may require splitting things up into smaller files. 
If you need help, let us know!

###  Obtaining practice datasets

The Childhood Cancer Data Lab built and maintains [refine.bio](https://www.refine.bio/), resource of uniformly processed transcriptomic data obtained from publicly available sources. 
You can read more about how we process data in refine.bio in [our documentation](http://docs.refine.bio/en/latest/index.html).

If you'd like to practice some of the skills we cover in training or gain some additional ones like making highly customizable heatmaps with the [`ComplexHeatmap`](https://bioconductor.org/packages/release/bioc/html/ComplexHeatmap.html) R package, obtaining processed data from refine.bio is a great starting point.
You may find [our examples for working with data from refine.bio](https://github.com/AlexsLemonade/refinebio-examples) helpful as you look to practice and expand your skills.
In those examples, we use R Notebooks, which you will be familiar with from this workshop!

You can start by searching [refine.bio](https://www.refine.bio/) for keywords relevant to your scientific questions and filtering to the organism and technology (e.g., microarray vs. RNA-seq; refine.bio contains both) you're interested in.


#### Microarray data

In this version of our workshop, we won't work with microarray data, but there are hundreds of thousands of microarray samples available from refine.bio.
The microarray datasets you can download from the refine.bio web interface are quantile normalized and are distributed as TSV files you can read into R using functions we cover in training.
The metadata is included in your download in a TSV file that starts with `metadata_`. 

#### RNA-seq data

The format of the RNA-seq data you can download from the web interface of refine.bio data differs slightly from the pipeline that we cover in training.

If you identify an RNA-seq experiment from refine.bio that you'd like to use with `DESeq2` (specifically with `DESeqDataSetFromTximport`), **please send a Slack message to a CCDL instructor and they will get you access to the appropriate file.**

You can obtain the metadata we have on refine.bio by adding the experiment to your dataset, navigating to the my dataset page, and then hitting download or you can just click the `Download Now` button. 

If you download the experiment [`SRP091988`](https://www.refine.bio/experiments/SRP091988/6-phosphofructo-2-kinase-fructose-2-6-biphosphatase-4-is-essential-for-p53-null-cancer-cells) from refine.bio, you will see two TSV files for that experiment in the zip file: `SRP091988/SRP091988.tsv` and `SRP091988/metadata_SRP091988.tsv`.
The metadata is in `SRP091988/metadata_SRP091988.tsv`.
 `SRP091988/SRP091988.tsv` contains slightly different values than we cover in training and can essentially be replaced by the file supplied by your instructor.