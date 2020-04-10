## Table of Contents
* [Assignment 3](#Assignment3)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## Assignment 3
Time estimated: 76h - Time taken: ?? - Date started: 2020-03-24 - Date completed: 2020-04-10 (?)

### Objective
* Review A2 contents/feedback and adjust for A3 steps
* Begin and finish Assignment 3!
* Perform:
    * "Non-thresholded Gene set Enrichment Analysis"
    * "Visualize your Gene set Enrichment Analysis in Cytoscape"
    * "Interpretation and detailed view of results"
* And answer associated analysis questions

### Progress
* Started with going back to A2 to fix up some mistakes
    * Needed to choose a specific coefficient rather than perform ANOVA for applying models
    * Also changed the method to edgeR as it is almost always more appropriate for RNAseq experiments
    * RANKED the results, which I forgot to include in Assignment 2
    * Saved these rankings to use with GSEA
* GSEA
    * Performed pre-ranked analysis
        * Used the same gene set from the GSEA homework (from Bader lab)
        * I noticed that I didn't include gene names in my ranking but instead used my ENSEMBL ids so went back to the code to fix that and recreate the rankings file
        * For a while the analysis would error, but I just relaunched the GSEA application and - success!
* Cytoscape
    * Using the results from GSEA, I moved onto Cytoscape, and downloaded EnrichmentMap and AutoAnnotate (which took many clicks and attempts to download for some reason) Apps
    * EnrichmentMap created a HUGE network, so I just moved on
    * AutoAnnotate was used, I didn't feel like the cluster annotations were the most accurate
        * Went back and tried a few different models for edgeR differential expression, one with "samples$time+samples$subject" and one with "samples$type" as well as changing the following coefficient for use of the "samples$type" model - I ended up using "samples$typeyoung_post" as the coefficients
        * This gave better annotations and clusterings in the network
* Docker to check everything is good to go
    * Actually started with this so I could see why my other assignments didn't compile appropriately
        * For now, what I THINK I should change is referencing the library with the <library>::<function> format each time I use a function that does not exist within the image.

### Conclusion and Outlook

