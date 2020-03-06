## Table of Contents
* [Assignment 2](#Assignment2)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## Assignment 2
Time estimated: 10h - Time taken: 20 h - Date started: 2020-02-24 - Date completed: 2020-03-06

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
    * For future reference, this is the code block header(?) that allows you to do this `{r test-main, child = 'knitr-child.Rmd'}` - this actually displays all of the information from the child markdown file, so you'll have to adjust that as desired.
* When referencing/loading in the child it became apparent that you cannot suppress the text
    * Originally I intended to keep solely the text and the plots, however this changed the format of the output and plots were in-line with text
    * Making the assumption that it is not ideal to update the a1 Markdown file that already exists in the github repo as well as realizing that some of the text relies on code output/results, I decided to keep all of the contents of Assignment 1 in the Assignment 2 markdown
        * This is made distinct from the Assignment 2 contents with appropriate headers and can be quickly skipped using the toc if needed
* Moving onto the bulk of the assignment...
* Noticed I had a chunk of code that I forgot to remove from A1 (sample set creation)
    * So I added the chunk of code to recreate the sample set version I want/need
* I was too reliant on lecture code that I didn't notice that I only used a fraction the columns in my dataframe to make the expressionMatrix - took me a while to realize why the following lines wouldn't run! Rookie mistake
* Made another mistake where I didn't account for where the ENSEMBL ids were stored in my own dataframe compared to the one used in lecture, which resulted in a lack of hgnc symbols in the output hits, but this was fixed
* Retrieving the differentially expressed genes was a bit difficult at first, I had a lot of instances/attempts where the corrections produced no genes
    * I spent a lot of time learning what it meant for the dataset to have very poor adjusted p-values, but knowing that the paper was able to deduce a statistically supported list, I was determined to do so as well...
    * I realized that it was directly a result of how the sample conditions needed to be observed and structured for the model design
    * The paper used a " two-way ANOVA examining the interaction between time (Pre vs. Post) and age (Young vs. Old)" which therefore meant that I needed to adjust the model design and coefficients in the differential expression models; usually one coefficient is used, but a vector of coefficients is needed for ANOVA's
    * Alas I got the result I wanted, but there was a pretty substantial difference between the limma and quai methods, so I chose the limma results as it seemed to align best with the results of the paper and more refined (less genes)
* The volcano plot also took a while to figure out, I'm not convinced I can with 100% confidence interpret the plot
    * I think with better understanding of the concepts I am trying to display the plot could look much better (i.e. colouring, labelling, etc.)
* 

### Conclusion and Outlook
* Assignment 2 done!