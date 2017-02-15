Welcome to the ProliferativeIndex wiki!  Please note this is the 'minimum viable product'.  Additional functionality will be added soon. 

The ProliferativeIndex R package^[Ramaker and Lasseigne, et al. bioRxiv https://doi.org/10.1101/063057] provides users with R functions for calculating and analyzing the proliferative index (PI) from an RNA-seq dataset.  

The PI was adapted from Venet, et al.^[Venet, et al. PLoS Computational Biology, 2011 and Ge, et al. Genomics, 2005.]:

> "The proliferating cell nuclear antigen, PCNA, is a ring-shaped protein that encircles DNA and regulates several processes leading to DNA replication.  As suggested by its name, this is one of the most widely used antigen target for immunohistochemical measures of the fraction of proliferating cells in tissues.  Ge et al. profiled with microarrays 36 tissues from normal, healthy individuals encompassing 27 organs.  We call 'meta-PCNA' the signature composed of the 1% genes the most positively correlated with PCNA expression across these 36 tissues.  In plain language, meta-PCNA genes are consistently expressed when PCNA is expressed in normal tissues and consistently repressed when PCNA is repressed.  We define the meta-PCNA index as the median expressin of meta-PCNA genes."

IMPORTANT:
Proliferative Indices are only interpretable relative to other PIs.  For example, higher/lower PI in tumors compared to normal tissues or in post-mitotic tissues compared to in tissues with high rates of cell turnover.  Additionally, PI is measuring proliferation associated with expression (as described above) and not necessarily proliferation itself.


ProliferativeIndex contains the following functions:

- `readDataForPI` : Read in user data for use with package functions
- `calculatePI` :  Calculate PI for user data
- `comparePI` : Compare PI across user data set
- `compareModeltoPI` : Compare PI to model PCs