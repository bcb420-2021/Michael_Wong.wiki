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
* Pick a GEO data set of interest to process to clean, normalize and intepret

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