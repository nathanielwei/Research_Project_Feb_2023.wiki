Welcome to the Research_Project_Feb_2023 wiki!

The research log is as the following:

# Time series imputations
## Preliminaries
1. A time series data sample x_0
2. Imputation targets: a binary mask: 0's denote values to be imputed, 1's are conditioned values
3. missing values in the input, one additional mask to distinguish values are present in the input data (1) from those are not (0)

## Different missingness scenarios
1. Random Missing (RM): the zero-entries of an imputation mask are sampled randomly according to a uniform distribution across all channels of the whole input sample
2. Missing Not at Random (MNR): a missing random subset of x_i in a x_0 at the L dimension at a single K for each K.
3. Blackout missing (BM): a missing subset of x_i in a x_0 at the L dimension for all K