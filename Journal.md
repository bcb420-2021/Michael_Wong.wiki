## 1.1 Course and repo set up
This is my journal entry for week 1's task to set up my account.

### Time
* Estimated: 1 hour
* Time taken: 1 hour

### Objective

* Set up my account for github, create course wiki and install Docker

### Procedure

* Read through the links provided and note down key concepts
* Install Docker and run the following `risserlin/bcb420-base-image:winter2021` image from docker hub

### Results
* Completed setup of my repo for the course and gained an overview of course content
* Reviewed expectations and plagiarism
* Reviewed concepts on Docker
* Set up Docker image

### Conclusion and Outlook
* Content builds upon previous BCB and BCH courses. Looking forward to working with new technologies like Docker and working on more advanced projects

### References
* https://bcb420-2021.github.io/General_course_prep/
* https://bcb420-2021.github.io/R_basics/
* https://bcb420-2021.github.io/Bioinfo_Basics/
* https://www.docker.com/products/docker-desktop

## 2.1 Assignment Choosing a Dataset
This is my journal regarding assignment 1.

### Time
* Estimated: 12 hours
* Actual: 10 hours
### Objective
* Pick a GEO data set of interest to process to clean, normalize and interpret

### Procedure
* I picked the data set GSE144736 which contains the data from an experiment to investigate microdeletions and microduplications of the 16p11.2 chromosomal locus and the effects on neurodevelopmental disorders and reciprocal physiological conditions. After reading the paper and importing the data set, I found out that data set contained data that was already cleaned and normalized. Seeing that I wasn't able to practice data cleaning and normalization, I decided to use a different data set.
* Instead, I decided to pick a data set from an experiment that uses RNA-sequencing to study stem cell derived cortical excitatory (cExN) and cortical inhibitory (cIN) neurons from three individuals with varying affectation of autism syndrome disorder (ASD).
* Read through the article and understand what the experiment is and how was the data set calculated
* Explore the data by checking the rows and columns
* See how many genes is in the data by getting the dimension of the data set
* Remove data with NA or incorrect values such as dates for gene name
* Check the format of the gene ids and map them to HUGO symbols
* Remove the outliers in the data set by using the edgeR package
* Normalize the data using the TMM edgeR method shown in class
* Prepare the data for graphing pre-normalization and post-normalization boxplots and density graphs
* Interpret and analyze the data set

### Results
* I learned how to clean, normalize and interpret an expression data set
* I learned specific packages such as edgeR and HGNChelper for analyzing my data set
* I learned about the process of RNA sequencing
* I got an overview of an experiment involving pluripotent stem cells

### Conclusion and outlook
* I'm looking forward to doing further analysis on this data set and better understanding the data

### References
* Lewis, E.M.A., Meganathan, K., Baldridge, D. et al. Cellular and molecular characterization of multiplex autism in human induced pluripotent stem cell-derived neurons. Molecular Autism 10, 51 (2019). https://doi.org/10.1186/s13229-019-0306-0
* Robinson, M.D., Oshlack, A. A scaling normalization method for differential expression analysis of RNA-seq data. Genome Biol 11, R25 (2010). https://doi.org/10.1186/gb-2010-11-3-r25

## 3.1 Annotation Resources
### Time
* Estimated: 30 min
* Time taken: 45 min
### Objective
* Find a R package used for accessing annotation resources or databases
### Procedure
* Look up R packages used for accessing annotation resources or databases on Google
### Results
* CellBaseR is a R package found here https://www.bioconductor.org/packages/release/bioc/vignettes/cellbaseR/inst/doc/cellbaseR.html#introduction-to-cellbaser
* It makes use of the RESTful API for the CellBase database and allows you to query for biological information
* The database can be found here http://docs.opencb.org/display/cellbase/CellBase+Home
* The database sources include the 1000 genomes project, Ensembl, Ensembl Motif features, DGidb, Uniprot, etc... for categories like protein, variation, regulatory, etc... The full list can be found here: http://docs.opencb.org/display/cellbase/Data+sources+and+species
* CellbaseR was published in 2020. The package was last updated in 2019. It can be found here (github): https://github.com/melsiddieg/cellbaseR and here (bioconductor): https://bioconductor.org/packages/release/bioc/html/cellbaseR.html
* The data is provided through a RESTful API. You can follow the format for the RESTful API here https://github.com/opencb/cellbase/wiki/RESTful-web-services
* For annotations you can find more details here http://docs.opencb.org/display/cellbase/Variant+Annotation
* The format for the annotations file is VCF (text file) and more details can be found here https://bioconductor.org/packages/release/bioc/html/cellbaseR.html 

### Conclusion
* The CellBaseR package provides a convenient way to access data through RESTful APIs. It contains data sources and annotations from a wide variety of sources and for over 40 species.

### References
* Marta Bleda, Joaquin Tarraga, Alejandro de Maria, Francisco Salavert, Luz Garcia-Alonso, Matilde Celma, Ainoha Martin, Joaquin Dopazo, Ignacio Medina, CellBase, a comprehensive collection of RESTful web services for retrieving relevant biological information from heterogeneous sources, Nucleic Acids Research, Volume 40, Issue W1, 1 July 2012, Pages W609–W614, https://doi.org/10.1093/nar/gks575
* Abdallah MO (2020). cellbaseR: Querying annotation data from the high performance Cellbase web. R package version 1.14.0, https://github.com/melsiddieg/cellbaseR.

## 4.1 G:Profiler
### Time
* Estimated: 30 min
* Actual: 30min
### Objective
* Use the g:Profiler tool and find out what it does.
### Procedure
* Copy paste the data provided into the blank box
* Select parameters
** Data sources : Reactome, Go biologoical process, and Wiki pathways
** Multiple hypothesis testing - Benjamini hochberg
* Inspect results
### Results
1 The top term returned by GO was Immune Response. The top term returned by REAC was Immune System. The top term returned by WP was Allograft Rejection
2 2326 genes are associated with Immune Response, 2116 genes are associated with Immune System and 89 associated with Allograft Rejection.
3 From our query, 283 genes for Immune Response, 222 genes for Immune System and 33 genes for Allograft Rejection.
4 Yes it changes the results returned.
5 I think it is epithelial ovarian cancer due to its effects on the immune system (Gavalas 2011)
6 It is not found for our query when size is set to 5-200. It is associated with response to stimulus, response to stress and cellular response to stimulus.
### Conclusion
* Learned a little about g:Profiler tool and Ovarian cancer.
### References
* Gavalas, Nikos G et al. “Immune response in ovarian cancer: how is the immune system involved in prognosis and therapy: potential for treatment utilization.” Clinical & developmental immunology vol. 2010 (2010): 791603. doi:10.1155/2010/791603
* g:Profiler. (2020, December 15). GProfiler g:GOSt. Retrieved March 9, 2021, from https://biit.cs.ut.ee/gprofiler/gost

## 5.1 Assignment 2: Differential Gene expression and Preliminary ORA
### Time
* Estimated: 1 day
* Actual: 2 days
### Objective
* Continue work from Assignment 1 by calculating differential gene expression and performing over-representational analysis.
### Procedure
* Graph out normalized data using heat maps and use MA plots to understand log2 fold change
* Design a model and fit the data to the model using Limma
* Use multiple hypothesis correction on the data
* Calculate p-values
* Compare models with different hypothesis
* Get the upregulated and downregulated genes
* Go on g:Profiler to perform ORA analysis
* Interpret the results returned
### Results
* There were more geneset hits for downregulated genes than upregulated genes
* The downregulated genes were related to mitotic processes and cell growth
* This is consistent with ASD studies
### Conclusion
* The assignment showed me how to use several statistical methods to calculate differential gene expression and perform ORA anlaysis
### References
* For full list of references see [a2.rmd](https://github.com/bcb420-2021/Michael_Wong/blob/main/a2.rmd)

## 6.1 Assignment 3: Data set Pathway and Network Analysis
### Time
* Estimated: 1 day
* Actual: 2 days
### Objective
* Continue work from Assignment 2 and do non-thresholded gene set enrichment analysis. Compare results with ORA.
### Procedure
* Install the GSEA program and run GSEAPreranked process using ranked file produced with A2 results
* Summarize the enrichment results and compare with the results from A2
* Install Cytoscape and EnrichmentMap plug in
* Generate an enrichment map and analyze it
* Annotate the map and make a publication ready figure
* Collapse the network and examine themes
* Interpret results based on papers and other experiments
### Results
* The enrichment results highlighted themes and gene sets related to those mentioned in the paper
### Conclusion
* The assignment showed me how to use GSEA, Cytoscape and EnrichmentMap
### References
* For full list of references see [a3.rmd](https://github.com/bcb420-2021/Michael_Wong/blob/main/a3.rmd)
