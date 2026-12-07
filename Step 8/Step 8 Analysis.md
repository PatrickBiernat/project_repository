# Step 8: Comparing Trees:
Tools used: gotree, awk, cat, scp, paste, wc

Goal: Compare the trees and discuss. Compare the two rooted trees and identify any nodes where they differ, for example by calculating the Robinson–Foulds (RF) distance. Discuss possible causes of any differences, such as incomplete lineage sorting, gene tree estimation error, limited phylogenetic signal in individual loci, or model choice. If the trees agree, discuss why that might be the case.

## Tutorial:
After completing step 7 and generating the trees, they can now be compared.
### Step 1:
We first copy the ten ML locus trees to the tree_comparison directory, which allows us to use them as a source of comparison
`cp ~/phylogenomic_analysis/astral_analysis/10_ml_trees.nwk ~/phylogenomic_analysis/tree_comparison/`

### Step 2:
Then, we use gotree to compute the RF and normalized RF values between the each locus' tree and the concatenation or astral trees
- `n=$(gotree labels -i concatenated_partitioned_og_root.tree | wc -l)
max=$((2 * (n - 3)))`
  This gotree command lists the labels of all tree tips, and then pipes it into wc -l, which counts how many lines there are.  In effect, this stores how many species there are in the `n` variable.  It then computes how many possible phylogenies exist using and stores it into the `max` variable.
- `printf "tree\tRF_concatenation\tnRF_concatenation\tRF_astral\tnRF_astral\n" > locus_tree_rf.tsv`
  This line prints the definition line for locus_tree_rf.tsv and saves it
- `paste <(gotree compare trees --rf -i concatenated_partitioned_og_root.tree -c 10_ml_trees.nwk) \
      <(gotree compare trees --rf -i astral_tree_og_root.nwk -c 10_ml_trees.nwk) |
awk -v m=$max '{printf "%d\t%d\t%.3f\t%d\t%.3f\n", NR, $1, $1/m, $2, $2/m}' >> locus_tree_rf.tsv`
  This series of commands uses paste to join together a series of lines.  It uses gotree's compare feature to compare either the concatenated or ASTRAL trees to the ten ML trees, while outputting the RF distance.  Additionally, the -i flag indicates that we will supply a file path for the referenced tree, since by default it assumes you will simply pipe a tree into it using STDIN.

### Step 3:
We then concatenate the lines of locus_tree_rf.tsv with
`cat locus_tree_rf.tsv`,
resulting in our output of:
`tree	RF_concatenation	nRF_concatenation	RF_astral	nRF_astral
1	6	0.429	4	0.286
2	2	0.143	4	0.286
3	4	0.286	2	0.143
4	0	0.000	2	0.143
5	6	0.429	4	0.286
6	4	0.286	6	0.429
7	2	0.143	0	0.000
8	4	0.286	2	0.143
9	2	0.143	2	0.143
10	4	0.286	2	0.143`

### Step 4:
The conda environment is then deactivated with `conda deactivate`, and the server is exited using `exit`.  Next, we use the secure copy protocol to recursively copy the ~/phylogenomic_analysis folder to our personal machine with `scp -r username@erdos.dsm.fordham.edu:~/phylogenomic_analysis ~/`, substituting `~/` with `"$HOME"` if using a Windows machine.


Challenge: A bug where a file extension was accidentally changed to .tree instead of .nwk made initial RF calculations incorrect, debugged via AI.

Reference:
Lemoine F, Gascuel O. Gotree/Goalign: toolkit and Go API to facilitate the development of phylogenetic workflows. NAR Genom Bioinform. 2021 Aug 11;3(3):lqab075. doi: 10.1093/nargab/lqab075. PMID: 34396097; PMCID: PMC8356961.
