# Description of IQ-TREE 2 (Partitioned Concatenation)

IQ-TREE 2 is a command-line phylogenomic inference tool used to reconstruct maximum likelihood (ML) trees from sequence alignments. For Step 5, we ran a partitioned concatenation analysis across all 10 aligned loci simultaneously (totaling 54,420 nucleotide sites across 10 partitions). Rather than treating the concatenated supermatrix as one uniform sequence, partitioning allows each locus to retain its own best-fitting substitution model while keeping all 10 loci in a single tree.

Log-Likelihood Comparison:
Concatenation ML Tree Log-Likelihood: -244,198.9021

Sum of the 10 Individual Gene Tree Log-Likelihoods: -243,607.9722

Difference: 590.9299 log-likelihood units higher for the summed gene trees.
- The sum of the individual gene tree log-likelihoods is slightly higher than the partitioned concatenation log-likelihood.
