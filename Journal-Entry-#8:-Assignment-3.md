## Table of Contents
* [Assignment 3](#Assignment3)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## Assignment 3
Time estimated: 76h - Time taken: 48h - Date started: 2020-03-24 - Date completed: 2020-04-10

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
    * Found cluster annotations of interest, and grouped them together and removed excess edges to clusters that I did not want to highlight
        * For the future: Is there another way of deleting nodes and edges from the generated network without clicking each individual one?? Aside from manual selection from the control panel...I'll look into this later
    * Saved the networks as pngs and used ppt to add a legend...I'm sure there is a better way to do this, but the Cytoscape Legend App wasn't what I was looking for
* Went back to my adjusted A2 results and exported up and down regulated gene lists to use with g:profiler
* Compared the g:profiler results with GSEA and Cytoscape
    * This was interesting because I had to touch up on biology/biochem knowledge that I haven't used in a while
    * Read a lot of different articles and web pages about pathways that I noticed but wasn't convinced I knew well, which helped a lot to compare the pathways determined by the different analysis methods - pathways had different names, but ultimately were involved in a very similar, or the same, larger function
    * 
* Docker to check everything is good to go
    * Actually started with this so I could see why my other assignments didn't compile appropriately
        * For now, what I THINK I should change is referencing the library with the <library>::<function> format each time I use a function that does not exist within the image. - This worked!
* I forgot to finish up this journal, but, dark matter analysis was done, it was tricky to remember how to create a heatmap matrix again, so I went back to my A2 and realized that I needed to recreate the normalized_counts file to change the column names (based on the column sorted I intended to do in the matrix) 

### Conclusion and Outlook
* Final assignment done!
* Handed in past the extension given (I think? Wasn't sure if this was intended for the end of the day or the same time as the due date on April 3rd) but I did learn a lot and wanted to make sure I had a full grasp of all the concepts :) 
* I'm constantly learning, and though sometimes I feel that I've learned so much in my undergrad, theres concepts and knowledge that I need to continuously apply and practice!
    * A huge insight: read more papers, apply your knowledge to make sense of the details, and try to learn more beyond what exactly interests you or what you feel comfortable with.

P.S. Thank you for the very interesting and extremely educational/useful content Professor Isserlin and Owen! I'll be using a lot of the knowledge and skills I learned in this course for the future.
