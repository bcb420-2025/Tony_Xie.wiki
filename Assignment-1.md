# Searching for a Dataset

I wanted to analyze a dataset related to Alzheimer's disease, and opted to search through NCBI's GEO database using the filters "Expression profiling by high throughput sequencing" and "Homo sapiens", for study type and organism, respectively. 

At first glance, I thought this dataset was interesting: [GSE211993](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211993)

It investigated transcriptomic profiles of glutamatergic cortical neurons carrying mutations in PSEN1, a gene heavily implicated in late-stage Alzheimer's. However, after downloading the data (using GEOQuery and the methods outlined in my Assignment 1 report), I realized that many of the row identifiers began with "CAT", instead of the "ENS" characteristic of ensembl gene ids. I couldn't find any gene naming systems that began with "CAT", and opted for a different dataset instead. 

As a second option, I tried this dataset: [GSE280268](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280268)

This dataset contained transcriptomic signatures for various brain tissue across patients with Alzheimer's disease and dementia with Lewy bodies. Reading through the paper, it was mildly unclear what kind of data the supplementary file produced. The "gsm" descriptions suggested that the files contained RSEM data (which should have been good enough for the assignment), so I opted to download the dataset and go through the next stages of analysis. 







# Now we get rid of low counts
- filter out if not expressed in all samples for any conditions (so just one being low is enough to remove)
- remember, do it by counts per million (based on library size, I guess reads?)
 

