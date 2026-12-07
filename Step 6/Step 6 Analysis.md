Description of ASTRAL
ASTRAL (Accurate Species Tree Algorithm) is a command-line phylogenomic tool that estimates a species tree under the multispecies coalescent (MSC) model. Instead of concatenating sequence alignments into a single supermatrix, ASTRAL takes a set of unrooted maximum likelihood gene trees as input, packages them into quartets, and searches for the species tree that maximizes the number of shared quartets across all the input loci. Branch support is calculated as local posterior probabilities (LPP).
Commands Used
First, all 10 individual ML gene trees generated in Step 4 were combined into a single file inside the `astral_analysis` directory.
