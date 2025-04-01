Estimated Time: 10 Hours;
Actual Time: 10 Hours!

# Conducting the Non-thresholded Enrichment Analysis

Following the protocol used for the GSEA homework assignment, I opted to run GSEA from R. Initially, I wanted to use KEGG's PATHWAY database for GSEA analysis, but realized that a paid subscription (and lengthy approval process) was required, as shown here:

<img width="985" alt="KEGG subscription" src="https://github.com/user-attachments/assets/7d4aa2c5-7279-43d0-af03-a5f15860bc86" />

I also tried downloading the KEGG PATHWAYS database from g:Profiler, but it seems like they've gone out of their way to exclude it from their data source download package:

<img width="233" alt="Screenshot 2025-04-01 at 5 25 25 PM" src="https://github.com/user-attachments/assets/d7925067-cf1a-4381-8888-cd9e9033bd00" />

Since I can't access KEGG, I've decided to follow the process from the GSEA assignment and download one of the datasets available on the Bader lab website. I'm not quite interested in GO Biological Pathways; I searched GO for any relevant annotations related to ferroptosis but all of them were not very comprehensive. The largest annotation group, titled "regulation of ferroptosis" (GO:0110075), only contained 23 genes, and did not include TP53, SAT1, or SAT2 (the primary genes for investigation from Assignment 2. Thus, I've chosen to download their "Human_AllPathways_noPFOCR" GMT file from their most recent March 1st release.

I then calculated and organized a pre-ranked gene list in the context of differential gene expression analysis between the PSEN1 DeltaE9 mutants and their isogenic controls. The formula I used for rank was multiplying the negative logarithm of the p-value against the sign of the fold change, as shown in the BCB420 slides here: 

<img width="494" alt="Screenshot 2025-04-01 at 5 47 03 PM" src="https://github.com/user-attachments/assets/16214f9f-e00c-4fb8-9fa9-0da1102ae73f" />

I then ran GSEA with a minimum gene set size of 15 (as small gene sets may become enriched even with the inclusion of only a couple genes) and maximum gene set size of 200 (as large gene sets often contain multiple biological processes and aren't as informative). There were a lot of files in my GSEA results folder: the relevant ones begin with "gsea_report_for_na_pos/neg..."

For the enriched, up-regulated gene sets, I obtained the following:

<img width="1420" alt="GSEA_top10_upregulated_sets" src="https://github.com/user-attachments/assets/63320fff-fd07-4812-9598-206a0de62d8e" />

Contrasting the overrepresented gene sets from KEGG that I obtained through my thresholded analysis with g:Profiler, it was strange to such a high degree of overlap betewen gene sets. All of them have to do with protein synthesis and mRNA translation. I didn't see these gene sets at all previously for Assignment 2. I presume this is because WikiPathways, Reactome, etc. define similar gene sets for the same phenomena. Based on this observation, I've realized the importance of Enrichment Map to at least filter out redundancy in gene set annotation databases. 

For the enriched, down-regulated gene sets, I obtained the following:

<img width="1422" alt="GSEA_top10_downregulated_sets" src="https://github.com/user-attachments/assets/16919625-9251-4910-826c-bbf748426b20" />

Luckily, these appear much more similar to the results I obtained in Assignment 2. Most of them correspond to synaptic or neurotransmitter activity at some level. 

# Using Cytoscape

I previously used Cytoscape for my BCB330 project. I wasn't a stranger to the program, and this part was quite easy. 

I downloaded EnrichmentMap from the Cytoscape app store. I then created a new EnrichmentMap, and inputted in the following settings:

<img width="912" alt="Screenshot 2025-03-31 at 2 23 41 AM" src="https://github.com/user-attachments/assets/723e9e2d-950e-4b5d-a2b9-ec86d6a046ac" />

Note the FDR value here: 0.05. Initially, I actually started off with an FDR value of 0.1, creating this initial enrichment map:

<img width="490" alt="Screenshot 2025-04-01 at 6 00 59 PM" src="https://github.com/user-attachments/assets/04d977f4-ac6b-4297-8e01-434db7e05ca9" />

So many results popped up, though, and it was a little overwhelming to decipher the noise from relevant results given the number of singletons. Lots of themes were present in the theme network annotated by AutoAnnotate (here, I did not yet adjust any of the labels):

<img width="518" alt="Screenshot 2025-04-01 at 6 03 59 PM" src="https://github.com/user-attachments/assets/37da8521-edaa-415d-a37e-e7829176a9d8" />

Given the overwhelming number of themes, I decided to cut back the FDR value to 0.01, to focus only on the most enriched subsets. Without any styling, I obtained the following graph:

<img width="656" alt="initial_EM_FDR0 01" src="https://github.com/user-attachments/assets/01f514ef-3b32-48bb-b6f2-c0c320c1babd" />

The sizes of each gene set weren't very apparent, and I decided to exaggerate them a little more by changing the continuous mapping function. Furthermore, I changed the edge width mapping to overlap rather than similarity coefficient (so that it would correspond better with the absolute magnitude of overlap and be easily comparable with the node size). Here, I experimented with the Compound spring embedder layout given the stylistic changes I mentioned:

<img width="630" alt="Compound_Spring_Embedder" src="https://github.com/user-attachments/assets/aec5b1f6-f71c-4f7e-9625-f1df8915a419" />

For the publication ready figure, I've chosen to use a circular layout so that the gene description labels don't overlap so much. I was also partially inspired by the examples that Dr. Isserlin showed in class. Here's my initial attempt:

<img width="1025" alt="EM_publication_ready" src="https://github.com/user-attachments/assets/e96bd570-0bce-482a-8ee7-e7e6c8599112" />

But the blue colouring of the edges now appears a little strange. I organized the graph so that down-regulated gene sets were to the right and bottom, but that isn't at all clear given the large, blue masses everywhere. Instead, I've decided to grey for the edge colour, and also added a legend (inspired by the figure in the tutorial here: https://baderlab.github.io/EnrichmentMap_Protocol/annotate.html) Here's my final publication-ready enrichment map clearly displaying all the gene descriptions (although the font size may be a tad bit small):

<img width="1265" alt="EM_publication_ready_with_label" src="https://github.com/user-attachments/assets/a248bdeb-b6c7-4794-968f-be8786e5a710" />

Generating a theme network with AutoAnnotate was suprisingly easy, and I was impressed by the WordCloud feature. After moving around some of the labels manually so that they don't overlap, I've gotten the following:

<img width="981" alt="theme_network_with_labels" src="https://github.com/user-attachments/assets/73ddad81-1baf-4c53-b3b5-c9e4b4ac478a" />

The theme network actually looks quite a bit more aesthetic than the publication-ready figure. (perhaps another advantage of EnrichmentMap)

I ended up pulling the ferroptosis pathway from WikiPathways, and annotated it based on rank, shown here:

![Ferroptosis - Homo sapiens_revised_coloured](https://github.com/user-attachments/assets/6ab7ce55-836c-49fc-8244-a50fcb781473)

Most of the pathway was not quite decipherable in terms of trends, but it was nice to see iron transport and metabolism levels on the left side here:

<img width="291" alt="ferroptosis_pathway_left" src="https://github.com/user-attachments/assets/ecfd675a-571b-4366-9b9d-eb929c0303ad" />
