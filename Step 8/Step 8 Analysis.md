# Step 8: Comparing Trees:
Tools used: gotree, awk, cat, scp, paste, wc


## Tutorial:
After completing step 7 and generating the trees, they can now be compared.
### Step 1:
We first copy the ten ML locus trees to the tree_comparison directory, which allows us to use them as a source of comparison
`cp ~/phylogenomic_analysis/astral_analysis/10_ml_trees.nwk ~/phylogenomic_analysis/tree_comparison/`

### Step 2:
Then, we use gotree to compute the RF and normalized RF values between the each locus' tree and the concatenation or astral trees
- `n=$(gotree labels -i concatenated_partitioned_og_root.tree | wc -l)
max=$((2 * (n - 3)))`
  This gotree command lists the labels of all tree tips, and then pipes it into wc -l, which counts how many lines there are.  In effect, this stores how many species there are in the `n` variable.  It then computes the maximum RF distance given the number of species, and stores it into the `max` variable.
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

## Analysis of trees:

### Comparison of trees:
Our ML Concatenation and ASTRAL trees differ in one key area:  Our ML Concatenation tree places Dasypus novemcinctus (nine-banded armadillo) and Loxodonta africana (African savanna elephant) as being more closely related than the ASTRAL tree, which has Dasypus novemcinctus as one common ancestor removed from Loxodonta africana.  

Calculating the average nRF values for the **ML concatenation tree**: (.429+.143+.286+.000+.429+.286+.143+.286+.143+.286)/10 = **.2431**

Calculating the average nRF values for the **ASTRAL tree**: (.286+.286+.143+.143+.286+.429+.000+.143+.143+.143)/10 = **.2002**

This shows that on average, the ASTRAL tree was closer on average to the concatenated gene trees.  Interestingly, both had one locus with an RF of 0, indicating that both had a species tree that exactly matched the inferred gene tree.  The differences in these trees are likely due to factors such as incomplete lineage sorting.  Specifically, the most related species do not always get the most closely related gene variants.  If a species carries an ancestral variant that other species do not, phylogenomic analysis may incorrectly place the species at an earlier node.  As we only have 10 loci per species, our sequences in one of these two species may have more ancestral variants, or a number of quick branches may lead to errors, leading to incorrect species trees being inferred.  As we see in our comparison with the OrthoMaM tree, this is consistent with our findings.  

### Comparison with the OrthoMaM v11a (Allio et al., 2022) reference tree:
Comparing to the reference tree, both the ML concatenation tree and ASTRAL tree generally match.  However, in this case, the ML Concatenation tree is actually more accurate than the ASTRAL tree, going back to the difference with Dasypus novemcinctus and Loxodonta africana.  In the reference tree, those two are a separate group and more closely related than the ASTRAL tree would suggest.  This also points to ILS being a cause of error, as the split between those two groups occur much closer than other species in our analysis.  
Additionally, both the ML and ASTRAL trees did not correctly group Myotis brandtii (vesper bat), Tursiops truncatus (common bottlenose dolphin), and Canis familiaris (dog).  The reference tree shows Myotis brandtii as being an outgroup, where our analysis shows Canis familiaris as the outgroup.  
Note that Tupaia belangeri (northern treeshrew) was not shown on the reference tree, so Tupaia chinensis was used due to it being in the same genus.

Challenges: 
- A bug where a file extension was accidentally changed to .tree instead of .nwk made initial RF calculations incorrect.
- The OrthoMaM website was not available during the period in which we conducted our analysis, necessitating using the reference tree figure from the class repository and conducting analysis by hand.

Reference:
- Lemoine F, Gascuel O. Gotree/Goalign: toolkit and Go API to facilitate the development of phylogenetic workflows. NAR Genom Bioinform. 2021 Aug 11;3(3):lqab075. doi: 10.1093/nargab/lqab075. PMID: 34396097; PMCID: PMC8356961.
- Allio R, Delsuc F, Belkhir K, Douzery EJP, Ranwez V, Scornavacca C. 2024. OrthoMaM v12: a database of curated single-copy ortholog alignments and trees to study mammalian evolutionary genomics. Nucleic Acids Research 52(D1): D529–D535. https://doi.org/10.1093/nar/gkad834
