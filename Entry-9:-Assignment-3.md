**Estimated Time:** 10 Hours

**Actual Time:** 13 Hours (a little bit of troubleshooting for AnnotationMap to create theme networks)

## Part 1: Conducting the Non-thresholded Enrichment Analysis

### Selecting a gene set annotation DB

Following the protocol used for the GSEA homework assignment [here](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html), I opted to run GSEA from R. Initially, I wanted to use KEGG's PATHWAY database for GSEA analysis [1], but realized that a paid subscription (and lengthy approval process) was required, as shown here:

<img width="985" alt="KEGG subscription" src="https://github.com/user-attachments/assets/7d4aa2c5-7279-43d0-af03-a5f15860bc86" />

I also tried downloading the KEGG PATHWAYS database from g:Profiler [2], but it seems like they've gone out of their way to exclude it from their data source download package, perhaps due to KEGG's strict policies as mentioned above:

<img width="233" alt="Screenshot 2025-04-01 at 5 25 25 PM" src="https://github.com/user-attachments/assets/d7925067-cf1a-4381-8888-cd9e9033bd00" />

Since I can't access KEGG, I've decided to follow the process from the GSEA assignment and download one of the datasets available on the [Bader lab website](https://download.baderlab.org/EM_Genesets/). There are quite a few options to download:
- I'm not quite interested in GO Biological Pathways; I searched GO for any relevant annotations related to ferroptosis but all of them were not very comprehensive. The largest annotation group, titled "regulation of ferroptosis" (GO:0110075), only contained 23 genes, and did not include TP53, SAT1, or SAT2 (the primary genes for investigation from Assignment 2. 
- Reactome [3] and WikiPathways [4] contain large ferroptosis-related gene sets that serve as much better comparisons. Plus, WikiPathways draws out the pathway for its ferroptosis gene set, which I might use later in the assignment
- Some of the PFOCR gene set descriptions are a little unclear in what pathway they represent.

Thus, I've chosen to download their "Human_AllPathways_noPFOCR" GMT file from their most recent March 1st release.

### Ranked list calculation and GSEA results

I then calculated and organized a pre-ranked gene list in the context of differential gene expression analysis between the PSEN1 DeltaE9 mutants and their isogenic controls. The formula I used for rank was multiplying the negative logarithm of the p-value against the sign of the fold change, as shown in the BCB420 slides here: 

<img width="494" alt="Screenshot 2025-04-01 at 5 47 03 PM" src="https://github.com/user-attachments/assets/16214f9f-e00c-4fb8-9fa9-0da1102ae73f" />

I then ran GSEA with a minimum gene set size of 15 (as small gene sets may become enriched even with the inclusion of only a couple genes) and maximum gene set size of 200 (as large gene sets often contain multiple biological processes and aren't as informative). There were a lot of files in my GSEA results folder. I think most of them refer to the statistics of the genes within the individual gene sets. **For future reference, the relevant ones begin with "gsea_report_for_na_pos/neg..."**

For the enriched, up-regulated gene sets, I obtained the following:

<img width="1420" alt="GSEA_top10_upregulated_sets" src="https://github.com/user-attachments/assets/63320fff-fd07-4812-9598-206a0de62d8e" />

Contrasting the overrepresented gene sets from KEGG that I obtained through my thresholded analysis with g:Profiler, it was strange to such a high degree of overlap betewen gene sets. All of them have to do with protein synthesis and mRNA translation. I didn't see these gene sets at all previously for Assignment 2. I presume this is because WikiPathways, Reactome, etc. define similar gene sets for the same phenomena. Based on this observation, I've realized the importance of Enrichment Map to at least filter out redundancy in gene set annotation databases. 

For the enriched, down-regulated gene sets, I obtained the following:

<img width="1422" alt="GSEA_top10_downregulated_sets" src="https://github.com/user-attachments/assets/16919625-9251-4910-826c-bbf748426b20" />

Luckily, these appear much more similar to the results I obtained in Assignment 2. Most of them correspond to synaptic or neurotransmitter activity at some level. 

## Part 2: Using Cytoscape

I previously used Cytoscape for my BCB330 project. I wasn't a stranger to the program, and this part was quite easy. 

I downloaded EnrichmentMap from the Cytoscape app store. I then created a new EnrichmentMap; when prompted, I inputted in the following settings:

<img width="912" alt="Screenshot 2025-03-31 at 2 23 41 AM" src="https://github.com/user-attachments/assets/723e9e2d-950e-4b5d-a2b9-ec86d6a046ac" />

I kept the similarity coefficient of 0.375. I don't want too many edges between too many nodes, which would clutter everything. Initially, I actually started off with an FDR value of **0.1**, then adjusted to **0.05**, then finally to **0.01**, as follows:

### Creating an EM with an FDR of 0.1

I created this initial enrichment map:

<img width="490" alt="Screenshot 2025-04-01 at 6 00 59 PM" src="https://github.com/user-attachments/assets/04d977f4-ac6b-4297-8e01-434db7e05ca9" />

So many results popped up, though, and it was a little overwhelming to decipher the noise from relevant results given:
- the number of singletons all at the bottom, cluttering everything.
- the number of nodes that overlapped, which also made the gene description labels overlap and hard to read

There's an enormous cluster of red nodes that I assume correspond to protein synthesis and mRNA translation. There's also a smaller cluster of blue nodes that relate to neurotransmitter and synaptic activity.

Given the significant amount of time that I would need to the graph legible, I've actually opted to create a theme network first Lots of themes were present in the theme network annotated by AutoAnnotate (here, I did not yet adjust any of the labels):

<img width="518" alt="Screenshot 2025-04-01 at 6 03 59 PM" src="https://github.com/user-attachments/assets/37da8521-edaa-415d-a37e-e7829176a9d8" />

Even with the theme layout, this is a little overwhelming. I'm not exactly sure if the "protein selenocysteine synthesis" theme label at the top right is correct. After manual inspection of the gene sets in the theme, only several correspond to selenocysteine, but the theme makes it seem as if all of them are. 

Although the FDR **0.05** EnrichmentMap is a little bit better, it's still a little too much for my liking.

### Creating an EM with an FDR of 0.01

Given the overwhelming number of nodes, themes, and general problems that emerged for the initial EM, I've decided to cut back the FDR value to 0.01, to focus only on the most enriched subsets. Without any styling, I obtained the following graph:

<img width="656" alt="initial_EM_FDR0 01" src="https://github.com/user-attachments/assets/01f514ef-3b32-48bb-b6f2-c0c320c1babd" />

The sizes of each gene set weren't very apparent, and I decided to exaggerate them a little more by changing the continuous mapping function. Furthermore, I changed the edge width mapping to overlap rather than similarity coefficient (so that it would correspond better with the absolute magnitude of overlap and be easily comparable with the node size). 

Here, I experimented with the Compound spring embedder layout given the stylistic changes I mentioned:

<img width="630" alt="Compound_Spring_Embedder" src="https://github.com/user-attachments/assets/aec5b1f6-f71c-4f7e-9625-f1df8915a419" />

For the publication ready figure, I've chosen to use a circular layout so that the gene description labels don't overlap so much. I was also partially inspired by the examples that Dr. Isserlin showed in class. Here's my initial attempt:

<img width="1025" alt="EM_publication_ready" src="https://github.com/user-attachments/assets/e96bd570-0bce-482a-8ee7-e7e6c8599112" />

But the blue colouring of the edges now appears a little strange. I organized the graph so that down-regulated gene sets were to the right and bottom, but that isn't at all clear given the large, blue masses everywhere. Instead, I've decided to grey for the edge colour, and also added a legend (inspired by the figure in the tutorial here: https://baderlab.github.io/EnrichmentMap_Protocol/annotate.html) Here's my final publication-ready enrichment map clearly displaying all the gene descriptions (although the font size may be a tad bit small):

<img width="1265" alt="EM_publication_ready_with_label" src="https://github.com/user-attachments/assets/a248bdeb-b6c7-4794-968f-be8786e5a710" />

Generating a theme network with AutoAnnotate was surprisingly easy, and I was impressed by the WordCloud feature. After moving around some of the labels manually so that they don't overlap, I've gotten the following:

<img width="981" alt="theme_network_with_labels" src="https://github.com/user-attachments/assets/73ddad81-1baf-4c53-b3b5-c9e4b4ac478a" />

The theme network actually looks quite a bit more aesthetic than the publication-ready figure. (perhaps another advantage of EnrichmentMap). All the general themes here make sense. "synthesis protein translation complex" gene sets being highly up-regulated is interesting considering literature suggesting elevated protein synthesis during early, but not late stages of Alzheimer's disease. [5] I'll mention this in greater detail in my report. 

## Part 3: Examining the Ferroptosis Pathway

I ended up pulling the ferroptosis pathway from WikiPathways [4], and annotated it based on each gene's rank (where red is up-regulated, blue is down-regulated), shown here:

![Ferroptosis - Homo sapiens_revised_coloured](https://github.com/user-attachments/assets/6ab7ce55-836c-49fc-8244-a50fcb781473)

I didn't expect the pathway to appear so complex. Just from briefly scanning it, it appears that there aren't any obvious expression trends. Blues and reds dot the landscape fairly evenly, and there are a lot of grey nodes as well. It makes sense why ferroptosis wasn't a significantly enriched gene set just from this. 

At least it was nice to see iron transport and metabolism levels correspond fairly well on the left side here:

<img width="291" alt="ferroptosis_pathway_left" src="https://github.com/user-attachments/assets/ecfd675a-571b-4366-9b9d-eb929c0303ad" />

I've described each element more in Assignment 3, but one thing I was a little stumped by was why MAP1LC3B, MAP1LC3C, ATG5 and ATG7 (very faintly) were up-regulated, while MAP1LC3A is down regulated. All relate to autophagy, but after seeing that they were expressed differently in different tissues [6], this made a little more sense.

SAT1, SAT2, and TP53 highly expressed together, which is a good sign. Perhaps heightened lipid peroxidation really is sufficient for driving heightened ferroptosis, but it is a little unclear. 

## References

[1] Kanehisa, Minoru, et al. "KEGG: new perspectives on genomes, pathways, diseases and drugs." Nucleic acids research 45.D1 (2017): D353-D361.

[2] Raudvere, Uku, et al. "g: Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update)." Nucleic acids research 47.W1 (2019): W191-W198.

[3] Gillespie, Marc, et al. "The reactome pathway knowledgebase 2022." Nucleic acids research 50.D1 (2022): D687-D692.

[4] Agrawal, Ayushi, et al. "WikiPathways 2024: next generation pathway database." Nucleic acids research 52.D1 (2024): D679-D689.

[5] Ghosh, Anshua, et al. "Alzheimer’s disease-related dysregulation of mRNA translation causes key pathological features with ageing." Translational psychiatry 10.1 (2020): 192.

[6] He, Hua, et al. "Post-translational modifications of three members of the human MAP1LC3 family and detection of a novel type of modification for MAP1LC3B." Journal of Biological Chemistry 278.31 (2003): 29278-29287.