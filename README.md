# MTB-KG

MTB-KG is a knowledge graph framework for studying *Mycobacterium tuberculosis* (MTB) genes and their biological relationships. The project combines different types of biological data into one unified graph, including protein interactions (STRING), transcriptional regulatory networks (TRN), literature-derived associations, MycoBrowser annotations, GO similarity, MORPH pathway predictions, and Graph Neural Network (GNN) virulence predictions.

The aim of MTB-KG is to help prioritize important MTB genes, explore how genes are connected, and better understand MTB biology using a systems-level approach. The framework also keeps track of evidence sources and distinguishes between regulatory relationships and association-based relationships.

The repository includes tools for knowledge graph construction, literature mining, MORPH and GNN integration, evidence-based gene ranking, and interactive graph exploration.

## Data Sources

The datasets used in this project are publicly available but are **not redistributed** in this repository due to licensing restrictions. Download each dataset directly from the sources below.

### MycoBrowser (H37Rv Genome Annotation)
- **URL**: https://mycobrowser.epfl.ch/
- **Download**: Home → Downloads → Select "H37Rv Genome Annotation" (TSV)
- **License**: CC BY 4.0
- **Citation**: Schnappinger et al. (2003), *Proc Natl Acad Sci USA*

### MTB Modulome Transcriptional Regulatory Network (TRN)
- **URL**: https://networks.systemsbiology.net/mtb/data-center
- **Download**: Data Center → "Transcriptional Regulatory Network (TRN)" (CSV format)
- **Optional**: "Signed TRN" (Excel) for activation/repression labels
- **License**: CC BY 4.0
- **Citation**: Beste et al. (2007), *Proc Natl Acad Sci USA*

### STRING Database (Protein-Protein Interactions)
- **URL**: https://string-db.org/
- **Access**: API (automatically fetched by pipeline)
- **Organism**: *Mycobacterium tuberculosis* H37Rv (NCBI Taxon ID: 83332)
- **License**: CC BY 4.0
- **Citation**: Szklarczyk et al. (2023), *Nucleic Acids Res*, 52:D555-D559

### Gene Ontology
- **URL**: https://geneontology.org/
- **Access**: Integrated into MycoBrowser; separate download not required
- **License**: CC BY 4.0
- **Citation**: Gene Ontology Consortium (2024), *Nucleic Acids Res*, 52:D392-D399

### PubMed (Literature Mining)
- **URL**: https://pubmed.ncbi.nlm.nih.gov/
- **Access**: Via NCBI E-utilities API (automatically fetched)
- **License**: Public Domain (NCBI policy)

### PubMed Central Open Access
- **URL**: https://pmc.ncbi.nlm.nih.gov/
- **Access**: Open access articles via NCBI API
- **License**: Public Domain (NCBI policy)

### OpenAlex (Literature Metadata)
- **URL**: https://openalex.org/
- **License**: CC0 1.0 (Public Domain)
- **Citation**: Priem et al. (2022), *arXiv:2205.01183*

### DeJesus et al. (2017) — Essential Genes
- **URL**: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5597774/
- **Download**: Supplementary Table 3 (mbo002173137st3.xlsx)
- **License**: Open Access (NIH/NLM)
- **Citation**: DeJesus et al. (2017), *mBio*, 8(5):e01583-17 | DOI: 10.1128/mBio.01583-17

---
