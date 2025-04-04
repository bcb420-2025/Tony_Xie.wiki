**Estimated Time:** 1 hour

**Actual Time:**  2 hours (including updates after completing Assignments 2 and 3)

## Questions

### 1) What sort of data is it? What sort of information does it offer us?

The Molecular Signatures Database (MSigDB) is a database of annotated gene sets that is commonly used for gene set enrichment analysis. The database contains annotated gene set information for both mice and humans. Note that MSigDB aggregates annotation data from a variety of sources, in addition to providing its own (for cancer, immune cell databases). MSigDB has eight human collections labelled C1-C8, which group (and annotate) genes by:
* their location in the human genome (C1)
* canonical pathways and experimental signatures curated from publications -- some from Reactome (C2)
* genes sharing cis-regulatory motifs up (most often transcription factor binding sites) (C3)
* expression in cancer as detected via RNA-seq (generated through computational data sets) (C4)
* gene ontology (GO) (C5)
* oncogenic signatures from microarray gene expression data (C6) 
* prevalence in various immune cell states and perturbations in the immune system (C7)
* cluster markers as determined by single-cell sequencing (C8)

MSigDB also aggregates many gene sets in the above categories to create so-called "hallmark gene sets" for extremely well-defined data. These definitions are directly available on their website ([here](https://www.gsea-msigdb.org/gsea/msigdb)), and their 2015 issue cited here: 

Liberzon, A. et al. 2016. The Molecular Signatures Database (MSigDB) hallmark gene set collection. _Cell Syst._ 1(6):417-425. doi: https://doi.org/10.1016/j.cels.2015.12.004.

**Additional notes on MSigDB** -- a new perspective after completing Assignments 2 and 3:

MSigDB was designed for Gene Set Enrichment Analysis, and is extremely popular for this reason. Combining gene sets from a wide variety of different annotation sources while also providing unique, specialized ones, MSigDB offers researchers the flexibility to determine both determine broad biological trends in expression data as well as more specific ones in the context of disease, etc.

### 2) When and where was it published? Was it published?

MSigDB was initially published in conjunction with the Gene Set Enrichment Analysis (GSEA) method in 2005 in Proc. Natl. Acad. Sci. MSigDB and GSEA come hand in hand, with the former providing the definitions of the gene sets on which the latter determines enrichment. The third version of MSigDB was published in 2011 in _Bioinformatics_, with increased numbers of gene sets, curation of the canonical pathways database, and improvements to the website. MSigDB was also published as a protocol in 2014 in _Methods in Molecular Biology_, vol 1150. In 2015, a publication was also made with the release of MSigDB's hallmark gene set collection as noted in my answer to question 1. Most recently, a publication detailing extended support for mouse gene sets was made available in 2023 in _Nat Methods_. The citations to each source are below:

Subramanian, Aravind, et al. "Gene set enrichment analysis: a knowledge-based approach for interpreting genome-wide expression profiles." Proceedings of the National Academy of Sciences 102.43 (2005): 15545-15550.

Liberzon, A. et al. 2011. Molecular signatures database (MSigDB) 3.0. Bioinformatics 27(12):1732-1740. https://doi.org/10.1093/bioinformatics/btr260
 
Liberzon, A. 2014. A description of the molecular signatures database (MSigDB) web site. In: Kidder, B. (eds) Stem Cell Trancriptional Networks. _Methods in Molecular Biology_ 1150, Humana Press, New York, NY. https://doi.org/10.1007/978-1-4939-0512-6_9

Castanza, A.S. et al. Extending support for mouse data in the Molecular Signatures Database (MSigDB). _Nat Methods_ 20:1619-1620 (2023).

### 3) Is this annotation set updated regularly or is it a static source?

Yes, the annotation set is updated, with new releases every 4 months - 2 years. As far as I can tell, there is no exact schedule. The most recent release was in August 2024; [here](https://docs.gsea-msigdb.org/#MSigDB/Release_Notes/MSigDB_2024.1.Hs/) is the documentation of the changes made. Since many of MSigDB's gene set collections depend on external annotation sources (KEGG, GO, Reactome, WikiPathways etc.), frequent updates need to be made. Sometimes though, MSigDB lags behind.

**Additional thought:** For this reason, Prof. Isserlin has recommended the use of the Bader Lab EM datasets instead, given their consistent, one month update schedule.  

### 4) Where can I find this data?

Any of the major collections (C1-C8) can be found and downloaded [here](https://www.gsea-msigdb.org/gsea/msigdb/human/collections.jsp#C2) on the MSigDB website. 

### 5) How is the data formatted and released? Does it exist in some sort of standard file format?

Because MSigDB is tied to GSEA, its dataset collections are formatted most prominently as GMT files with gene identifiers available as HGNC symbols or NCBI (Entrez) Gene IDs. Aside from this, the data can be downloaded in the form of JSON bundles. 

Individual geneset annotations can be downloaded as GRP, GMT, XML, JSON or TSV files. As an example, [here's the page](https://www.gsea-msigdb.org/gsea/msigdb/human/geneset/KEGG_MEDICUS_REFERENCE_SEROTONIN_METABOLISM.html) to the KEGG Medicus Serotonin Metabolism gene set stored in MSigDB.

### 6) What identifiers are associated with these annotations?

Aside from HGNC, the annotations are associated with UniProt, RefSeq, Phalanx, NCBI, Illumina, Ensembl, Codelink, Clariom, Agilent, and AFFY (the vast majority of major identifiers). 