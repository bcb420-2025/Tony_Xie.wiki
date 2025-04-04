My assignment 1 notebook is here: [Assignment1.Rmd](https://github.com/bcb420-2025/Tony_Xie/blob/701f39ead6189dd3b2f3c8e95ad35cf62df6704b/Assignment%201/Assignment1.Rmd)

Please note that there are two other files in my Assignment 1 directory required to generate the reference list (a .bib file and a .csl file), and must be in the same working directory as the notebook. The link to the complete directory (containing three files, including the notebook) is [here](https://github.com/bcb420-2025/Tony_Xie/tree/701f39ead6189dd3b2f3c8e95ad35cf62df6704b/Assignment%201)

**Estimated Duration:** 10 hours. 

**Actual Duration:** ~20 hours (much of it related to choosing a relevant dataset).

# Searching for a Dataset

I wanted to analyze a dataset related to Alzheimer's disease, and opted to search through NCBI's GEO database using the filters "Expression profiling by high throughput sequencing" and "Homo sapiens", for study type and organism, respectively. 

At first glance, I thought this dataset was interesting: [GSE211993](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE211993)

It investigated transcriptomic profiles of glutamatergic cortical neurons carrying mutations in PSEN1, a gene heavily implicated in late-stage Alzheimer's. However, after downloading the data (using GEOQuery and the methods outlined in my Assignment 1 report), I realized that many of the row identifiers began with "CAT", instead of the "ENS" characteristic of ensembl gene ids. I couldn't find any gene naming systems that began with "CAT", and opted for a different dataset instead. 

As a second option, I tried this dataset: [GSE280268](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280268)

This dataset contained transcriptomic signatures for various brain tissue across patients with Alzheimer's disease and dementia with Lewy bodies. Reading through the paper, it was mildly unclear what kind of data the supplementary file produced. The "gsm" descriptions suggested that the files contained RSEM data (which should have been good enough for the assignment), so I opted to download the dataset and go through the next stages of analysis. 

# Analysis of GSE280268 and associated failures

I focused on a subset of the supplemental files that contained hippocampus data in Alzheimer's patients and healthy controls. There were five replicates for each condition. I generated this table containing information about the samples:

```
       tag                               header brain_region disease_state
GSM8593623                        BRAIN,AD,HI,1  Hippocampus            AD
GSM8593628                        BRAIN,AD,HI,2  Hippocampus            AD
GSM8593633                        BRAIN,AD,HI,3  Hippocampus            AD
GSM8593638                        BRAIN,AD,HI,4  Hippocampus            AD
GSM8593643                        BRAIN,AD,HI,5  Hippocampus            AD
GSM8593648                        BRAIN,AD,HI,6  Hippocampus            AD
GSM8593683 BRAIN,HealthyControl,HI,1,biol rep 1  Hippocampus   No dementia
GSM8593688 BRAIN,HealthyControl,HI,2,biol rep 1  Hippocampus   No dementia
GSM8593693 BRAIN,HealthyControl,HI,3,biol rep 1  Hippocampus   No dementia
GSM8593698 BRAIN,HealthyControl,HI,1,biol rep 2  Hippocampus   No dementia
GSM8593703 BRAIN,HealthyControl,HI,2,biol rep 2  Hippocampus   No dementia
GSM8593708 BRAIN,HealthyControl,HI,3,biol rep 2  Hippocampus   No dementia
```

I then filtered for genes with over 1 CPM in all samples, and generated a boxplot of the filtered data prior to normalization:

![boxplot 1 revised - GSE280268](https://github.com/user-attachments/assets/c5f47f90-fef2-43c1-b288-5546bb1be14d)

But found it a little strange that the mean counts for each sample were roughly the same. Maybe the data was already normalized? Here's the data after normalization using TMM via the edgeR package:

![boxplot2 - GSE280268](https://github.com/user-attachments/assets/1167d017-c1d5-4319-95aa-178e5e5592ce)

Normalization didn't seem to change any of the distributions relative to each other, suggesting that the data provided in the supplementary files were already normalized. 

The MDS plot somewhat clustered the samples based on condition: 

![mdsplot_GSE280268](https://github.com/user-attachments/assets/26e2ab67-e914-4cda-a9d5-125c65ef39b2)

But the biological coefficient of variation across average counts was a horizontal line; all the values were at approximately 0.01:

![bcvplot_GSE280268](https://github.com/user-attachments/assets/a404aaa8-5542-4ba2-ac23-515f5e1f9843)

All of this suggested that the supplemental data was already processed with steps that the authors did not clearly annotate in their paper. Thus, I opted to select a different dataset.

# Analysis of GSE266358 -- Final Dataset Choice

I ended up selecting this dataset: [GSE266358](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE266358). The dataset is still focused on Alzheimer's. In particular, it examines a specific PSEN1 mutation in brain organoids in relation to their isogenic controls, among a host of other conditions (addition of congenic microglia, BACE-1 inhibition. iPSC usage). I want to focus exclusively on the impact of genotype (PSEN1 Delta-E9 mutation vs isogenic control) on the transcriptional signatures of untreated brain organoids.

There was one minor mishap, being that the supplemental file provided was a .TAR file. Extracting it revealed 32 .txt files, each corresponding to a different sample. I spent some time developing a workflow organizing all of this data into a single data frame for further analysis, and I've put the code in my Assignment 1 writeup. 

## Filtering and Normalization

Prior to filtering, the data looked like this: 
 
![density1_GSE266358](https://github.com/user-attachments/assets/84d0d3f4-7683-47ee-ad73-75836fa6409e)

It didn't quite look like the normal distribution I expected (given that log was applied to the data). There two bumps, suggesting a large number of lowly expressed genes. 

I tried the filter that authors in the initial paper had used, but some of the second bump still remained. Instead, I filtered the data using a more stringent cutoff of 1 cpm for at least 4 samples (given that there were 4 samples per condition, this roughly followed edgeR's guidelines). Using this more stringent filter, the data looked like this: 

![density2_GSE266358](https://github.com/user-attachments/assets/e62d08c8-fbd5-421d-92e7-918e89947c95)

Which seemed much more acceptable. 

After normalization using TMM (same method as outlined before), the density plot looked like this:

![density3_GSE266358](https://github.com/user-attachments/assets/89791c9b-2d82-4c12-bd63-0befd7e4736c)

There isn't very much a change in comparison to the pre-normalization density plot. I suppose there may be little technical variation. 

Generating the MDS plot, I obtain:
![mds_GSE266358](https://github.com/user-attachments/assets/88e56d11-4f96-4487-8e1b-3bf7a36ad205)

Luckily, each condition clusters together, and is extremely distinct from the other conditions. I suppose this is a good omen for the differential gene expression analysis down the line. 

Downstream analysis techniques for differential gene expression assumes that the RNA-seq datset follows the negative binomial distribution. Generating the mean-variance plot:  

![GSE266358_mean_variance](https://github.com/user-attachments/assets/685f3100-3d9b-42f9-a049-28b04dccdc1e)

The data (tagwise, common, raw) all seems to follow the trendline negative binomial distribution (in blue), suggesting that the assumptions will be met.

## Extracting HGNC symbols

After extracting HUGO gene ids using biomaRt, eliminating the rows whose HUGO gene symbols were <NA> was an easy decision -- the ensembl records were retired and no longer existed. Again, the code for this is an Assignment 1, which I've chosen to omit here to prevent making this journal entry any longer. 

However, removing the ENSEMBL ids that mapped to "blank" (empty string) HUGO ids required much more thought. I'm not exactly sure why those ENSEMBL ids had no HUGO ids: it seems long non-coding RNAs and pseudogenes were vastly overrepresented, but more statistical analysis would be required to truly reach a conclusion. Long ncRNAs and pseudogenes not mapping to ENSEMBL ids makes sense, given that they are understudied. 

There was only a single duplicate expression column by HUGO gene symbol; this appeared to be a result of transcript variants, and I resolved it by merging the two rows. 

Overall, the data seems ready for downstream analysis: the two conditions clustered well (separately from each other), and roughly follows the negative bionomial distribution. I opted to use a more stringent filter, which might be relaxed a little more when I actually conduct the differential gene expression analysis. 


