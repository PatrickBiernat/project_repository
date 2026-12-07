Description of IQ-TREE:
IQ-TREE is an open-source software package for inferring phylogenetic likelihood.

A for loop was used to iterate over all aligned FASTA files and infer a gene tree for each locus. We used ModelFinder to test substitution models and pick the best fit before tree inference. We used Ultrafast Bootstrap to quickly test candidate trees across 1,000 resampled alignments. We then ran a partitioned concatenated ML tree, treating each aligned file as its own partition with its own best-fit model and rate.

Afterward, we inspected the results: We extacted each gene's "Best fit" substitution model and the best model for each locus in the concatenation. We took the log likelihood of each tree and summed the log likelihoods of each of the 10 gene trees.

Challenges: 
The analysis was a bit time-consuming when running it on a single laptop. 
