## Objective:  
The main objective is to visualize the relationship between DNA methylation and RNA expression data using hierarchical clustering method.  

## Datasets:
We queried the [GDC portal](https:/portal.gdc.cancer.gov/repository) to retrieve expression quantification and DNA methylation data for the participants diagnosed with primary Hepatocellular carcinoma (HCC) under the LIHC-TCGA project.

This is the query we constructed in the advanced search box:  
`cases.project.project_id in ["TCGA-LIHC"] and cases.samples.sample_type in ["Primary Tumor"] and files.data_type in ["Gene Expression Quantification","Methylation Beta Value"]`  

The data fields retrieved from the query have been exported as `.json` file, which includes the following data: `File UUID`, `File Name`, `Cases` `Project`, `Data Category`, `Data Format`, `Data Type`, `Experimental Strategy`, and `Platform`.  To have more comprehensive understanding of what these data fields are, visit the the [GDC Data Dictionary ](https://docs.gdc.cancer.gov/Data_Dictionary/viewer/)  

After downloading the `.json` file (with the `cases` and `file_id` data fields), I wrote python script to identify the participants that have expression and methylation data files by finding the intersection (i.e. `cases` UUIDs) of the two sets.  This resulted in 371 participants having expression and methylation files that are uniquely identified in the `.json` file by the `file_id` field.

Then I generated two `manifest` files for the expression and methylation files, where each manifest file contains 371 `UUID`s that will be used by the `gdc-client` to download the files.

I created `Ref_caseids.TSV` file to lookup the `cases` `UUID` corresponding to each of the expression and methylation files we downloaded. 

## Analysis methods:  
- the next step would be messaging the methylation and expression dataset... look for similar tumor type/grade ... structure the data into two separate matrix. 