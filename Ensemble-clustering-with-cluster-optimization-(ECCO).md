# What does ECCO do?
One of the challenges of ECCO is learning to interpret the output since the co-occurance plots are quite different compared to other omics outputs. 

In less technical terms, ECCO runs through combinations of linkages, distances, correlations and optimizers to reach a consensus for which features (e.g. metabolites, sample treatments, etc.) should cluster together so that there is less bias on the clustering solution. The resulting feature clusters can be used to identify similarities and differences between groups. The best description of what a cluster represents is that a cluster is a subtype (e.g. you have many kinds of dogs but one cluster might be Great Danes and another might be Poodles, given how the measures collected from all your experimental groups group together). If you input metabolomic data as expected, then the interpretation is that the ouput clusters represent metabolic subtypes where a cluster is a group of metabolites (regardless of actual experimental group) that consistently group together in multiple solutions. 

The file describing the parameter combinations was missing from the original repository, which I have placed in this repository. However, the parameter combos have been coded into the GUI, so the file is no longer required.

# Does ECCO give you the same results as other omics analyses?
From our experience, we do see that statistically significant metabolites identified in ECCO have good agreement with statistical differences identified with MetaboAnalyst methods. However, in some cases, you may see more statistically different pathways with ECCO because it is identifying subtypes first and then differences within each subtype (i.e. what makes that subtype unique). This has been helpful for us in cases where our groups may not be fully separated by MetaboAnalsyst methods (e.g. PCA plot) because our interventions were not extreme enough to pull them apart (e.g. young-adult vs early old age or normal diet vs moderate high-fat diet). 

The main drawback for ECCO is that it currently identifies clusters of metabolites with 100% agreement between all the solutions. If a metabolite groups with others 90% of the time, it will not show in the cluster, thus the number of metabolites per pathway in the clusters is lower than what was actually detected. If you want more metabolites detected, other methods may be better, but for a general pathways analysis, ECCO is a robust, unbiased approach.

# Ways you can use ECCO
## Factor signatures
If you have 2+ experimental groups that share a factor (e.g. aging groups regardless of sex or diet), you can combine their data into one sheet to run through ECCO. The clusters will then represent commonalities in groups with this shared factor. If you look at the statistically different metabolites/features, you will see the differences in the subtypes for that factor. However, if you look at the metabolites/features that are *NOT* statistically different, you can find which metabolites are consistent for that factor. I call this the factor signature. If you repeat for multiple factors, you can start to understand how each factor is contributing to a certain state (e.g. diet vs aging on a tissue vs their metabolic overlap).

## Example of understanding an outlier through the ECCO co-occurrence plot
One of the nice things about ECCO is that it does not care if the mz column is actually sample numbers and the features are where the samples are. You simply need a dummy rtmed column and adjust your interpretation accordingly. This allows you to cluster by samples rather than features to see where a consistent group outlier may compare to the other test samples. 

So, for example, if we have a bunch of mice that we have metabolites for (young and old groups of males and females), we can cluster by sample rather than m/z value. This results in an ECCO plot where a cluster may have mostly old males, old females, young males, and young females. At least this is what you would expect if all the animals have similar metabolic states compared to the rest of the animals in their group. However, maybe there is a young male who has consistently been an outlier in other measures of the study and shows up within the old male or young female cluster. This can provide targets to look into for insight into how that young male is different than the rest of the young male group, which may be biologically significant. 

# ECCO can be used on non-biological "omic" data
If you have a bunch of measures from various experiments on the sample samples, you may want to cluster them to understand how they relate to each other and if there are any sub-types occuring. ECCO is a good method to do that with once all the measures are scaled and normalized.

For example, I have used it with mechanical and material information to understand how these measures changed with aging and diet.
  