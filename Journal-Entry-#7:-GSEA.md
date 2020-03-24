## Table of Contents
* [GSEA](#GSEA)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## GSEA
Time estimated: 2h - Time taken: 3.5 h - Date started: 2020-02-25 - Date completed: 2020-03-08

### Objective
* Download required files (i.e. bader geneset collection and rank list)
* Download GSEA
* Perform GSEA pre-ranked analysis using above files and [specified parameters](https://github.com/bcb420-2020/Student_Wiki/wiki#Homework_assignment__Due_March_102020)

### Progress
* I downloaded the newest release of the GSEA software
* Downloaded the required files (see above)
* Began running GSEA
    * Clicked the "Load data" feature, loaded in the gene list and rank file
    * Clicked the "Run GSEAPreranked" feature
        * Set the Gene sets database to the bader lab file
        * Set the Rank list parameter to the rank file
        * Set the max and min sizes (200 and 15 accordingly)
        * I had trouble running the analysis from here as it specified the need for a "chip file", but I realized that by setting the "Collapse/Remap to gene symbols" to No_Collapse, allowed the analysis to run
        * All other parameters left and default, included the "Number of permutations" at 1000
    * The report finished with a "Success" status and clicking it redirected to a page outlining the results...

**1.Explain the reasons for using each of the above parameters.**

According to the [GSEA Preranked Guide](https://www.genepattern.org/modules/docs/GSEAPreranked/1) and also my own assumptions:

* Number of Permutations: I used the default of 1000 here, this value is used as the number of permutations in assessing the statistical significant; therefore likely the larger number of permutations results in better statistical accuracy
* Collapse dataset: "No_Collapse" was used here as recommended based on the guide; otherwise you need to specify a chip file
* Max/Min Gene Set size: We used a size of 15-200 here; similarly to the g:profiler analysis, refining the size allows us to have more feature specific results

**2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype?**

The Mesenchymal enrichment results are under the first "Enrichment in phenotype:..." header, and the Immunoreactive results are under the second. The top gene sets are assumed to be the first listed gene set in the "Detailed enrichment results in html format"

* Mesenchymal sub type: "HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION..."
* Immunoreactive subtype: "HALLMARK_INTERFERON_ALPHA_RESPONSE..."

**i. What is its pvalue, ES, NES and FDR associated with it.**

"HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION...":
* P-value:0.000
* ES: 0.86
* NES: 2.62
* FDR:0.000

"HALLMARK_INTERFERON_ALPHA_RESPONSE...":
* P-value:0.000
* ES:-0.86
* NES:-2.97
* FDR:0.000

**ii. How many genes in its leading edge?**

I based my estimates on information provided in the ["Interpreting GSEA Results"](https://www.gsea-msigdb.org/gsea/doc/GSEAUserGuideFrame.html?_Interpreting_GSEA_Results) guide. The report for each subtype provides a "Leading Edge" attribute with tags, list and signal sub attributes. According to the guide mentioned, tags are "an indication of the percentage of genes contributing to the enrichment score", therefore, I took the given "size", which specifies total number of genes, and calculated the amount of these genes according to percentage provided in the "tags" attribute.

"HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION...": 
* 193 x (0.57) = 110.01, therefore ~110 genes in the leading edge

"HALLMARK_INTERFERON_ALPHA_RESPONSE...": 
* 94 x (0.7) = 65.8, therefore ~66 genes in the leading edge

**iii. What is the top gene associated with this geneset**
To get the top genes, after navigating to the "Detailed enrichment results in html format" pages, the "Details..." link of the top gene set are selected. The first gene listed under the "Probe" attribute is assumed to be the top gene.

"HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION...": FBN1

"HALLMARK_INTERFERON_ALPHA_RESPONSE...": PROCR

### Conclusion and Outlook
* Homework done!
* GSEA is a bit slow...perhaps running the software from the command line is easier as the GUI is quite laggy
    * I'll try this soon! 