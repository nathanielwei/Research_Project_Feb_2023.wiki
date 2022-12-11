Welcome to the Research_Project_Feb_2023 wiki!

The research log is as the following:

# Time series imputations
## Preliminaries
1. A time series data sample $x_0 \in \mathcal{R}^{L \times R}$, where $L$ represents the number of time steps, and $K$ represents the number of features or channels.
2. Imputation targets: a binary mask $m_{imp} \in {[0,1]}^{L \times R}$: 0's denote values to be imputed, 1's are conditioned values
3. missing values in the input, one additional mask $m_{mvi} \in {[0,1]}^{L \times R}$ to distinguish values are present in the input data (1) from those are not (0)

## Different missingness scenarios
1. Random Missing (RM): the zero-entries of an imputation mask are sampled randomly according to a uniform distribution across all channels of the whole input sample
2. Missing Not at Random (MNR): a missing random subset of $x_i$ in a $x_0$ at the $L$ dimension at a single $K$ for each $K$.
3. Blackout missing (BM): a missing subset of $x_i$ in a $x_0$ at the $L$ dimension for all $K$

## SSSD
1. Two backbones: 
  * DiffWave, a kind of diffusion models 
  * CSDI