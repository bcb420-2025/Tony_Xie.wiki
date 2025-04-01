Estimated Time: 10 Hours;
Actual Time: 10 Hours!

# Conducting the Non-thresholded Enrichment Analysis

Following the protocol used for the GSEA homework assignment, I opted to run GSEA from R. Initially, I wanted to use KEGG's PATHWAY database for GSEA analysis, but realized that a paid subscription (and lengthy approval process) was required, as shown here:

<img width="985" alt="KEGG subscription" src="https://github.com/user-attachments/assets/7d4aa2c5-7279-43d0-af03-a5f15860bc86" />

I also tried downloading the KEGG PATHWAYS database from g:Profiler, but it seems like they've gone out of their way to exclude it from their data source download package:

<img width="233" alt="Screenshot 2025-04-01 at 5 25 25 PM" src="https://github.com/user-attachments/assets/d7925067-cf1a-4381-8888-cd9e9033bd00" />

Since I can't access KEGG, I've decided to follow the process from the GSEA assignment and download one of the datasets available on the Bader lab website. I'm not quite interested in GO Biological Pathways; I searched GO for any relevant annotations related to ferroptosis but all of them were not very comprehensive. The largest annotation group, titled "regulation of ferroptosis" (GO:0110075), only contained 23 genes, and did not include TP53, SAT1, or SAT2 (the primary genes for investigation from Assignment 2.  



Thus, I've chosen to download their "Human_AllPathways_noPFOCR" GMT file from their most recent March 1st release.


<img width="1420" alt="GSEA_top10_upregulated_sets" src="https://github.com/user-attachments/assets/63320fff-fd07-4812-9598-206a0de62d8e" />


<img width="1422" alt="GSEA_top10_downregulated_sets" src="https://github.com/user-attachments/assets/16919625-9251-4910-826c-bbf748426b20" />




Settings for Cytoscape Enrichment Mapper:

<img width="912" alt="Screenshot 2025-03-31 at 2 23 41 AM" src="https://github.com/user-attachments/assets/723e9e2d-950e-4b5d-a2b9-ec86d6a046ac" />

Note that I used the results from the non-thresholded overrepresentation analysis. Random walk


Initial

<img width="656" alt="initial_EM_FDR0 01" src="https://github.com/user-attachments/assets/01f514ef-3b32-48bb-b6f2-c0c320c1babd" />

Compound spring embedder

<img width="630" alt="Compound_Spring_Embedder" src="https://github.com/user-attachments/assets/aec5b1f6-f71c-4f7e-9625-f1df8915a419" />

EM publication ready:

<img width="1025" alt="EM_publication_ready" src="https://github.com/user-attachments/assets/e96bd570-0bce-482a-8ee7-e7e6c8599112" />

EM pbulication ready with final:

<img width="1265" alt="EM_publication_ready_with_label" src="https://github.com/user-attachments/assets/a248bdeb-b6c7-4794-968f-be8786e5a710" />

theme network with labels

<img width="981" alt="theme_network_with_labels" src="https://github.com/user-attachments/assets/73ddad81-1baf-4c53-b3b5-c9e4b4ac478a" />


<img width="291" alt="ferroptosis_pathway_left" src="https://github.com/user-attachments/assets/ecfd675a-571b-4366-9b9d-eb929c0303ad" />
