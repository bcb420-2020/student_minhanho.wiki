## Table of Contents
* [Assignment 2](#Assignment2)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## Assignment 2
Time estimated: 10h - Time taken: ?? h - Date started: 2020-02-24 - Date completed: 2020-02-??

### Objective
* Rank differential expression of genes from my chosen dataset and highlight themes that can be observed
* Read the article "Toward a gold standard for benchmarking gene set enrichment analysis." and see if any concepts or knowledge can be applied to this assessment
* Use docker to ensure that the notebook will compile
* Hand-in an HTML file of the assignment
* Update my Github with the associated Assignment 2 files

### Progress
* Started the bare bones version of my R Markdown so I can fill in as I go
    * Just outlined things like the required questions to answer as well as placeholders for a brief summary of the dataset and previous findings/procedures from Assignment 1
* Read over the associated publication of my chosen dataset again
    * Had trouble accessing it at first as I didn't realize that on-campus wifi allows you to 
    * A note to self: add  http://myaccess.library.utoronto.ca/login?url= to paper url to have off campus access
* Added a table of contents
    * Easier than I thought, just add `toc: true` in the R Markdown documentation within the `output: html_document:` section
* I realized that since this is a continuation of Assignment 1, we will need the data produced from this assessment, I'll have to figure out the best way to do this...
    * My initial thoughts are to load the processing code (excluding plots) from Assignment 1, without displaying script or results
    * According to the discussion board there is a way to "source your notebook from Assignment #1 in your notebook for Assignment#2 by specifying it as child document" so I'll be looking into that
    * For future reference, this is the code block header(?) that allows you to do this `{r test-main, child = 'knitr-child.Rmd'}`

### Conclusion and Outlook
* 