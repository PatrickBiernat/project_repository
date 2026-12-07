Step 7: Rooting and Plotting the Species Trees

Description of Tools: (`gotree` and FigTree / Python)

Both IQ-TREE 2 and ASTRAL output unrooted phylogenetic trees by default, the trees must be rooted before comparing and interpreting evolutionary relationships. We used gotree, a command-line toolkit for manipulating phylogenetic trees, to root both the concatenated ML tree and the ASTRAL coalescent species tree on the outgroup Ornithorhynchus anatinus (platypus). We then visualized the rooted trees with branch support values using gotree / Biopython / matplotlib .

Both the concatenation ML tree and the ASTRAL species tree were rooted on *Ornithorhynchus anatinus* and saved for plotting and Step 8 comparison.
