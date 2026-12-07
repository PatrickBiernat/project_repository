Description of IQ-TREE:
IQ-TREE is an open-source software package for inferring phylogenetic likelihood.

A for loop was used to iterate over all aligned FASTA files and infer a gene tree for each locus. We used ModelFinder to test substitution models and pick the best fit before tree inference. We used Ultrafast Bootstrap to quickly test candidate trees across 1,000 resampled alignments. 
