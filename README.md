# project_repository
Bioinformatics Final Project Repository

## Research Question:
*Are the areas that show differences between the ASTRAL and concatenation trees the same ones that differ between our ASTRAL tree and the reference tree.*


1. **Download the data.** Download the dataset for your group from the class GitHub repository (for example, with `git clone` or by downloading the files directly from GitHub). Describe the files you obtained and their format.
2. **Identify the loci.** Use BLAST to identify each of the ten loci (for example, BLAST against the NCBI nucleotide database). Summarize the results in a locus table listing, for each locus, the gene name and a brief description of its function.
3. **Align the sequences.** Build a multiple sequence alignment (MSA) for each locus (for example, MAFFT). Add the alignment length (number of sites) for each locus to the locus table from step 2.
4. **Infer ML gene trees.** For each MSA, select the best-fitting substitution model and infer a maximum likelihood (ML) tree with branch support values (for example, IQ-TREE with ModelFinder and ultrafast bootstrap). Add the best-fitting model and the log-likelihood of the ML tree for each locus to the locus table.
5. **Infer a concatenation ML tree.** Infer an ML tree from the ten alignments combined, using a partitioned analysis with the best-fitting model for each locus (for example, IQ-TREE with `-p` and a folder containing the ten alignments). Report the log-likelihood of the concatenation ML tree, and compare it with the sum of the log-likelihoods of the ten gene trees from step 4. Note that the two values should be similar, but the sum slightly higher, because the concatenation constrains all loci to share a single tree.
6. **Infer a species tree under the multispecies coalescent.** Use the ten ML gene trees from step 4 to estimate a species tree (for example, ASTRAL).
7. **Plot the trees.** Plot the concatenation ML tree and the ASTRAL tree, rooted with the outgroup *Ornithorhynchus anatinus* and showing branch support values (for example, FigTree, or plotting libraries in R or Python).
8. **Compare the trees and discuss.** Compare the two rooted trees and identify any nodes where they differ, for example by calculating the Robinson–Foulds (RF) distance. Discuss possible causes of any differences, such as incomplete lineage sorting, gene tree estimation error, limited phylogenetic signal in individual loci, or model choice. If the trees agree, discuss why that might be the case.

About section. State the research goal, explain why you chose the approach presented, and describe alternative approaches that could be considered. If you tested and rejected any alternatives, explain why.
Step-by-step documentation. Document every step of the analysis, including simple text and data manipulations. For each step, provide:

    A description of the tool used
    The relevant options available
    Any caveats to using the tool
    The command used

Challenges. Describe any challenges you encountered, whether minor or significant, and how you resolved them.
Bibliography. Provide a brief list of citations for the computational tools used.
Use of AI tools. Explicitly report any use of AI tools in the project. State which tools were used, for which tasks (such as writing or debugging code), and how you verified their output. If no AI tools were used, state this.
