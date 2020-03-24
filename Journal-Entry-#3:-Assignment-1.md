## Table of Contents
* [Assignment 1](#assignment)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## Assignment 1
Time estimated: 10h - Time taken: ~20h - Date started: 2020-01-31 - Date completed: 2020-02-07
* This doesn't account for breaks between

### Objective
* Find GEO dataset
* Read paper
* Load GEO data
* Load raw count data
* Complete Assignment 1

### Progress
* Searched GEO datasets using "Homo sapiens"[porgn] AND ("Expression profiling by high throughput sequencing"[Filter] AND ("2010/01/01"[PDAT] : "2020/12/31"[PDAT]) as advanced search parameters as per the requirements of the dataset outlined in the assignment
    * Looked through different datasets to pick one that interested me
    * A lot of the datasets didn't have enough samples, or had too many, ended up refining the search to: "Homo sapiens"[porgn] AND ("Expression profiling by high throughput sequencing"[Filter] AND ("40"[n_samples] : "60"[n_samples]))
    * Decided to choose a dataset that does not have intervals of time but rather a control and result - this is a bit easier to deal with
    * Chose [GSE113165](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE113165), as study on the result of 5 days of bed rest to examine skeletal muscle
    * Used this dataset to complete my A1 submission, which can be viewed [here](https://htmlpreview.github.io/?https://github.com/bcb420-2020/student_minhanho/blob/master/a1.html) or the source code is [here](https://github.com/bcb420-2020/student_minhanho/blob/master/a1.html)
    * Took longer than expected as I fiddled with the data, specifically the information about the subjects (GEO)

### Conclusion and Outlook
* The way in which I decided to process the data may not actually reflect what is needed in the next assignments, so I may have to adjust for that
* Cleaning up data that is not your own takes a bit of grunt work and a lot of reading
    * You need to fully analyze the contents of what is provided in order to properly address it and extract what is needed!