## Table of Contents
* [CTD](#CTD)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## Comparative Toxicogenomics Database (CTD)
Time estimated: 2h - Time taken: 1.5 h - Date started: 2020-02-08 - Date completed: 2020-02-10

### Objective
* Explore the Comparative Toxicogenomics Database (CTD) and the outline the information available

### Progress
* I originally intended to use theSEED database but it was temporarily unavailable so I decided to switch

**What sort of data is it? What sort of information does it offer us?**

The Comparative Toxicogenomics Database (CTD) curates data describing relationships between:
* Chemical-gene interactions
* Chemical-disease associations
* Gene-disease associations
* Chemical-phenotype associations

["The major data types in CTD are:"](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1586110/)
1. Nucleotide and protein sequences
2. Reference publications
3. Curated genes
4. Gene Sets (sets of curated genes)
5. A hierarchical vocabulary of chemicals
6. Gene Ontology terms (hierarchical vocabulary of biological processes, cellular components, and molecular functions)
7. Organism taxonomy

**When and where was it published? Was it published?**

The CTD was first published in [2004](https://www.ncbi.nlm.nih.gov/pubmed/14735110/) on http://ctdbase.org/

`Mattingly C.J., Colby G.T., Rosenstein M.C., Forrest J.N., Boyer J.L. Promoting comparative molecular studies in environmental health research: an overview of the Comparative Toxicogenomics Database (CTD) Pharmacogenomics J. (2004;4:5–8. [PubMed] [Google Scholar]`

**Is this annotation set updated regularly or is it a static source?**

Data in this annotation set is curated and updated at the [beginning of each month](http://ctdbase.org/help/faq/?p=6422623).

**Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**

The webpage for the CTD can be found [here](http://ctdbase.org/). The data for each annotation type can be downloaded [here](http://ctdbase.org/downloads/).

**How is the data formatted and released? Does it exist in some sort of standard file format?**

The data is formatted in .csv, .tsv and .xml files for download. 

**What identifiers are associated with these annotations?**

Depending on the desired annotation, there are different identifiers available. For Gene-Disease annotations, the identifiers include NCBI Gene identifier (Gene ID), MeSH or OMIM identifier (Disease ID), PubMed IDs. The other identifiers associated with the annotation types can be overviewed [here](http://ctdbase.org/downloads/).

### Conclusion and Outlook
* Homework complete!
* This is a different type of database/dataset than I'm used to
    * There is a lot of associations/relationships information provided
    * I can definitely see this dataset being useful in disease related analysis, so I'll remember this for future reference