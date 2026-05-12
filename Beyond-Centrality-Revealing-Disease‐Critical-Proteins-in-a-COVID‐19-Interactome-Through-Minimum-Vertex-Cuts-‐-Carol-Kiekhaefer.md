## Team Member

[Carol Kiekhaefer](https://github.com/SteffenBorgwardt/Final-Projects_Combinatorial-Optimization_Spring-2026_CU-Denver/wiki/Carol-Kiekhaefer)

## Description

From cascade to interactome: a COVID-19 network for minimum vertex cut analysis.

## Abstract

COVID-19 became a leading cause of death within months of its emergence in late 2019, and severe disease continues to kill patients despite widespread vaccination and antiviral therapy. What distinguishes fatal COVID-19 from mild infection is a coordinated failure of host systems — immune regulation, coagulation, protein quality control, and cell-cycle regulation — that drives progression from infection to organ failure. Despite intense investigation, no consensus exists on which proteins occupy the structural bottlenecks through which viral activation signals propagate to clinical pathology. Centrality-based analyses rank proteins by local connectivity, but a ranked list is not a bottleneck.

The protein interactome of SARS-CoV-2 infection is, by definition, a directed capacitated graph: proteins are nodes, interactions are arcs, and differential expression between infected and control patients provides a natural capacity on each node. This project formulates the identification of disease-critical proteins as a minimum vertex cut on this interactome, using a network constructed from 8,062 proteomic features measured in 202 patients (102 COVID-19 positive, 100 controls) at a major academic medical center.

**The network.** A directed interactome of 18,832 nodes and 75,972 edges was built by integrating five curated databases (IntAct, STRING, BioGRID, Reactome, KEGG) with a patient-derived co-expression matrix. Undirected edges were oriented using a signal-propagation algorithm directing flow from low-degree peripheral nodes toward high-degree hubs. The giant connected component contains 12,897 proteins with graph diameter 6.

**Problem formulation.** Sources are proteins mediating viral entry and initial immune activation (ACE2, TMPRSS2, complement initiators); sinks are terminal effectors of clinical pathology (fibrin formation, inflammatory cytokine release). Each internal protein *v* is replaced by *v_in* and *v_out* connected by an internal arc whose capacity is derived from differential expression (Transformation T1, AMO Ch. 8). Maximum flow is computed via Preflow-Push (AMO Ch. 7); by the max-flow/min-cut theorem (AMO Ch. 6), the saturated internal arcs identify the minimum vertex cut. Minimality is certified by Menger's theorem.

**Why this matters.** Prior analysis revealed a paradox: the proteins that best separate patient groups in a classification sense (LUM, PAGR1, CCNB1, CDC6) are low-degree leaf nodes, while the highest-degree hubs (UBC, HSPA8, HSPA5) carry nearly identical values across groups. The best classifiers are structurally peripheral; the structurally central nodes are poor classifiers. The minimum vertex cut identifies a third category — flow-theoretic bottleneck proteins, invisible to both classifier-based and centrality-based analysis — that may warrant further investigation as intervention targets in severe COVID-19.

## Repository Folder

Project files are located in the `COVID_Interactome_Kiekhaefer` subfolder of the main repository. Contents include:

- `Poster_Kiekhaefer.pdf` — final poster (36" × 48")
- `Abstract_Kiekhaefer.pdf` — full project abstract
- Python implementation files using NetworkX and CVXPY
- `README.md` — overview of folder contents

## Bibliography

1. Ahuja, R. K., Magnanti, T. L., & Orlin, J. B. (1993). *Network Flows: Theory, Algorithms, and Applications.* Prentice Hall. [Chapters 6, 7, 8 — referenced as "AMO"]
2. Menger, K. (1927). Zur allgemeinen Kurventheorie. *Fundamenta Mathematicae,* 10, 96–115.
3. Goldberg, A. V., & Tarjan, R. E. (1988). A new approach to the maximum-flow problem. *Journal of the ACM,* 35(4), 921–940.
4. Hagberg, A. A., Schult, D. A., & Swart, P. J. (2008). Exploring network structure, dynamics, and function using NetworkX. *Proceedings of the 7th Python in Science Conference,* 11–15.
5. Diamond, S., & Boyd, S. (2016). CVXPY: A Python-embedded modeling language for convex optimization. *Journal of Machine Learning Research,* 17(83), 1–5.
6. IntAct Molecular Interaction Database. https://www.ebi.ac.uk/intact/
7. STRING: functional protein association networks. https://string-db.org/
8. BioGRID: Biological General Repository for Interaction Datasets. https://thebiogrid.org/
9. Reactome Pathway Knowledgebase. https://reactome.org/
10. KEGG: Kyoto Encyclopedia of Genes and Genomes. https://www.kegg.jp/

