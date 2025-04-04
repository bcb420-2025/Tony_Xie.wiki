**Estimated Duration:** 30 min

**Actual Duration:** 30 min (so a pretty good estimation)

# 1. Parameters and Reasons for Them

I downloaded the most recent gene sets from the Bader Lab repository containing GO biological, no IEA (so that we aren't including computational predictions) and pathways. I did so using code from the tutorial for "running GSEA from R" at the following link: https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html

The docker image for BCB420 luckily includes the .jar file to run GSEA (I found this preferable to the user interface, which feels a little clunky). I ran the following system command (again, from the tutorial provided by Dr. Isserlin) as follows:
```
command <- paste("",gsea_jar,  
                   "GSEAPreRanked -gmx", dest_gmt_file, # where the GMT file is located
                   "-rnk" ,file.path(working_dir,rnk_file), # where the pre-calculated rank file is located
                   "-collapse false -nperm 1000", # number of permutations (among others)
                   "-scoring_scheme weighted", 
                   "-rpt_label ",analysis_name, # name of the analysis file
                   "  -plot_top_x 20 -rnd_seed 12345  -set_max 200", # max size gene set (among others)
                   " -set_min 15 -zip_report false ", # min size gene set (among others)
                   " -out" ,output_dir, # output directory
                   " > gsea_output.txt",sep=" ")
system(command)
```

Regarding settings:
- I set the minimum gene set size to 15. Small gene sets are more likely to be overrepresented from chance alone, and so it is a good idea to filter them out to prevent false positive hits. 
- I set the maximum gene set size to 200, which helps filter out very large gene sets that may encompass multiple biological processes and not be as informative. 
- I set the number of gene set permutations to 1000. Random allocation of genes to gene sets help establish a background to which the results can be compared for statistical significance. We prefer gene set permutations over phenotype permutations, as GSEA's enrichment calculation methods are suboptimal.

# 2. Top Gene Sets Returned

## Enriched gene sets in immunoreactive ovarian cancer samples

For negative scores (upregulation in immunoreactive ovarian cancer samples), I got the following table:

_Table 1: Top 10 overrepresented gene sets in immunoreactive ovarian cancer samples compared to mesenchymal samples. Gene Set Enrichment Analysis (non-thresholded) was conducted using GSEA version 4.3.2, using GO biological pathways with no computational annotations. A pre-ranked list was provided, and statistical significance was determined via gene set permutation._

<img width="1371" alt="Screenshot 2025-03-30 at 5 14 09 PM" src="https://github.com/user-attachments/assets/f1297703-784d-4b86-947b-85e30b21a8e3" />

The top gene set returned is "Hallmark Interferon Alpha Response", with p-value 0.000, enrichment score -0.86, normalized enrichment score -2.89 and FDR 0.00. There are 1188 total genes in the leading edge (around 7% of the total number of genes), and the top gene associated with the dataset is PROCR, the Protein C receptor. 

## Enriched gene sets in mesenchymal ovarian cancer samples

For positive scores (upregulation in mesenchymal ovarian cancer samples), I got the following table: 

_Table 2: Top 10 overrepresented gene sets in mesenchymal ovarian cancer samples in comparison to immunoreactive samples. Gene Set Enrichment Analysis (non-thresholded) was conducted using GSEA version 4.3.2, using GO biological pathways with no computational annotations. A pre-ranked list was provided, and statistical significance was determined via gene set permutation._

<img width="1366" alt="Screenshot 2025-03-30 at 5 14 28 PM" src="https://github.com/user-attachments/assets/394c548c-42ca-4441-b189-8dd2809c7da7" />

The top gene returned is "HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION" with p-value 0.000, enrichment score 0.86, NES .255, and FDR 0.00. There are 1024 total genes in the leading edge (around 7% of the total), and the top gene associated with the dataset is Fibrillin 1 (FBN1). 




