Gene Score Resampling assesses the significance of gene scores annotated to a specific GO category relative to a null model in which scores are assigned to genes at random.
This method for gene category enrichment is implemented in the function `SingleEnrichment`.

__INPUTS__:
* `geneScores`, a numGenes-long column vector of values that quantifies something about each gene.
* `geneEntrezIDs`, numGenes-long column vector labeling the entrez ID for each gene in geneScores.
Extra options set as fields in the parameter structure, `enrichmentSettings`.

__EXAMPLE USAGE__:
```matlab
enrichmentSettings = GiveMeDefaultEnrichmentParams();
GOTable = SingleEnrichment(geneScores,geneEntrezIDs,enrichmentSettings);
```

The output `GOTable` sorts GO categories by their estimated _p_-value.
Note that _p_-values are estimated according to two different methods:
1. `pValPerm`: _p_-value from a permutation test.
2. `pValZ`: _p_-value estimated from a Gaussian fit to the null distribution.

Both _p_-value estimates are corrected using the method of false discovery rate (Benjamini and Hochberg), in the corresponding columns `pValPermCorr` and `pValZCorr`.
