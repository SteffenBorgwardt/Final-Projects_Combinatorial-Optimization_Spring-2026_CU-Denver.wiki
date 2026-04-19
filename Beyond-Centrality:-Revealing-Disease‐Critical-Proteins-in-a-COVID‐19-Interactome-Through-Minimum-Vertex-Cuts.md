
# Project Title 
Beyond Centrality: Revealing Disease-Critical Proteins in a COVID-19 Interactome Through Minimum Vertex Cuts
## Team Member
- [[Carol Kiekhaefer]]

## Description
The COVID-19 pandemic exposed a fundamental limitation in molecular medicine: while individual dysregulated proteins can be identified with high statistical confidence, understanding how a virus orchestrates system-wide pathology requires reasoning about *networks* of interacting molecules rather than isolated biomarkers. SARS-CoV-2 does not attack a single pathway. It simultaneously hijacks protein quality control systems (ubiquitin-proteasome pathway), disrupts cytoskeletal dynamics (RHO GTPase signaling), triggers complement-coagulation cross-activation, and arrests the cell cycle at the G2/M checkpoint to favor viral replication over normal cell division [1, 2, 3]. The clinical consequence---a disease that ranges from asymptomatic infection to fatal multi-organ failure---reflects this network-level complexity.
 
Traditional approaches to understanding this complexity fall into two categories. Statistical methods (differential expression, machine learning classifiers) identify individual proteins that distinguish disease from health, but they cannot reveal *why* those proteins matter in the context of the broader molecular network. Network-based methods (centrality analysis, community detection, pathway enrichment) characterize the global architecture of molecular interactions, but their outputs---ranked hub lists, enriched pathways, modular decompositions---lack the provable optimality guarantees that would distinguish a mathematically necessary bottleneck from a merely well-connected protein.
 
This proposal introduces a third approach: applying the minimum vertex cut from combinatorial optimization to a COVID-19-specific protein interaction network. The minimum vertex cut identifies the smallest set of proteins whose removal disconnects disease initiation from clinical pathology. Its optimality is certified by Menger's theorem and the max-flow/min-cut theorem, providing a guarantee that no smaller set of proteins can serve as the structural bottleneck of disease. To my knowledge, no prior work has applied classical network-flow algorithms from operations research to a disease-specific interactome at this scale.

