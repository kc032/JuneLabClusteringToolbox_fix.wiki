# Optimization metric
The purpose of the section is to determine the optimal number of clusters for your data. Ideally, the methods agree on the number of clusters needed to describe your data. If they do not, we use the number of clusters that 2/3 agree on.

## Silhouette
The Silhouette index reflects the separation distance between clusters of data. It ranges from -1 to +1, with +1 indicating well-separated clusters, 0 indicating very close clusters, and negative values indicating overlapping clusters. Overlapping clusters also indicate that samples may be assigned to the wrong cluster. 

On the plots, look for the number of clusters with the **highest** value.

## Davies-Bouldin (DBI)
DBI calculates the average similarity of each cluster. Lower values indicate lower similarity and better separation between clusters.

On the plots, look for the number of clusters with the **lowest** value.

## Calinski-Harabasz (CH) or Variance Ratio Criterion
CH essentially describes a ratio of cluster separation:cohesion. So, the higher CH index is, the better the clusters are separated, and each cluster is denser.

On the plots, look for the number of clusters with the **highest** value.