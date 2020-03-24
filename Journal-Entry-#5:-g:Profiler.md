## Table of Contents
* [g:Profiler](#g:Profiler)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## g:Profiler
Time estimated: 2h - Time taken: 2.5 h - Date started: 2020-02-23 - Date completed: 2020-02-23

### Objective
* Query a gene list in g:Profiler and observe and analyze the returned results

### Progress
**What is the top term returned in each data source?**
* Reactome: Immune System
    * ID: REAC:R-HSA-168256
    * p-value: 3.998×10-74
* GO: biological process: immune response
    * ID: GO:0006955
    * p-value: 4.265×10-145
* Wiki Pathways: TYROBP Causal Network
    * ID: WP:WP3945
    * p-value: 3.842×10-20

**How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**
* Immune System: 2146
* immune response: 2286
* TYROBP Causal Network:61

**How many genes from our query are found in the above genesets?**
* Immune System: 217
* immune response: 280
* TYROBP Causal Network: 27 

**Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**

Yes. The top results change to:
* Reactome: Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell
    * ID: REAC:R-HSA-198933
    * p-value: 7.165×10-29
* GO: biological process: response to interferon-gamma
    * ID: GO:0034341
    * p-value: 4.231×10-33
* Wiki Pathways: TYROBP Causal Network
    * ID: WP:WP3945
    * p-value: 3.842×10-20

**Which of the 4 ovarian cancer expression subtypes do you think this list represents?**

According to [(Koshiyama, 2017)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5373021/) "The Cancer Genome Atlas (TCGA) project have revealed that high-grade serous carcinoma can be classified into one of four gene expression subtypes: mesenchymal, immunoreactive, proliferative, and differentiated."

Based on the top terms returned by the specified data sources, it seems like that immunoreactive is the most applicable.

**_Bonus_: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with in g:profiler?**

May come back to this.

### Conclusion and Outlook
* Homework finished!
* g:Profiler is a **very** useful tool that I'll will likely use in the future
    * Super clean and easy interface to navigate