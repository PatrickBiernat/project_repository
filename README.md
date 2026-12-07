# Bioinformatics Final Project Repository

## About:
### Research Question:
When comparing ASTRAL and ML Concatenation Species Trees in a limited dataset, are the areas that the two disagree in the same areas that disagree with the OrthoMAM Reference Tree?

### Approach:
To test this question, we utilized an analysis pipeline that took an input of 10 orthologous loci, each with sequences from 10 species, from the OrthoMAM database.  These sequences were then identified, aligned, had gene trees inferred and then had species trees inferred.  Finally, these trees were plotted and compared with the OrthoMAM reference tree.  For the creation of these trees, we utilized an analysis pipeline primarily based off of the phylogeny analysis tutorial presented in class 25.

### Alternative approaches:
One large area of investigation that was not fully pursued was the use of alternative tree creation algorithms.  Specifically, Bayesian algorithms were briefly looked into, especially as their increased computational requirements were partially offset by the relatively small dataset.  However, the tools that were researched (e.g., BPP, MrBayes, StarBEAST3) would have been difficult to implement.  Major concerns included: 
- the workflow for these packages was substantially different from the one that we had used for IQTREE and ASTRAL analysis and would have required the creation of a new pipeline
- Bayesian techniques are especially susceptible to incorrect prior parameters, which would be difficult to infer or require additional computations to find

## Tutorial Text:
Commands used are located in the Commands.sh file.

### Step 1: Data download:
The files were downloaded through GitHub by clicking on our group and downloading 10 individual FASTA files. Each file had 10 sequences for 10 different species.
FASTA files are a type of plain-text format for nucleotide or amino acid sequences. They contain a header (>), information about the sequence, and then a line break followed by the sequence.

### Step 2: Locus identification via BLAST
#### Description of BLAST:
BLAST (Basic Local Alignment Search Tool) is a tool on the NIH website that finds regions of similarity in biological data. It compares an input (such as a nucleotide sequence) and searches for similar sequences in a large database. It can be used for many reasons, including sequence identification, homology and evolutionary patterns, and statistical significance.

Note: There is a way of doing this in command-line, however it is a more user friendly/clearer interface to use the BLAST database directly. Additionally, BLAST has connected information about the genes found, which is helpful for the analysis.

#### Steps for BLAST analysis (manual method):
- Download the FASTA files. Go to GitHub for your group under the project repository and download all of the FASTA files (10 in total).
- Go to BLAST and click on blastn. Using blastn is necessary because our FASTA files contain nucleotide sequences, which are used for a nucleotide query against the blastn nucleotide database.
- At the top of the page, under Enter Query Sequence, there is a text box and a button to choose a file. Click on the choose a file button and upload the first of your files.
- Keep the standard settings. Click on the BLAST button.
- The output will generate lots of information. The first link under description shows the closest match in the database. Report the species name, gene name, and gene symbol, which are all located in that link. Report the E-value (the number of hits expected to occur by chance) and the percent identity (the percentage of identical aligned positions between your query sequence and the database sequences).
- Over the related information header on the right side of the page, there is a link for gene - associated gene details. Click on that and scroll down to find the gene functions.
- Build a table (/DataTable.csv) in a document with all the information above. Repeat for each species and FASTA file.

#### Limitations: 
Doing the BLAST analysis manually for each file can be time-consuming, as you have to wait for the website to load and reupload a new file. However, the wait time is not very long and takes a similar amount of time as doing it through the command line.

### Step 3: Multisequence alignment via MAFFT
MAFFT/maftt is a command-line or tool (also an online server through web interface) that aligns nucleotide or amino acid sequences 

MAFFT was used to align the FASTA sequences using the command line. 

A for loop was used to cycle through every FASTA file. Then the alignment length of each locus was printed into a table (/DataTable.csv). Lastly, the alingments were copied into iqtree for the next step.

### Step 4: Creation of gene trees
IQ-TREE is an open-source software package for inferring phylogenetic likelihood.

A for loop was used to iterate over all aligned FASTA files and infer a gene tree for each locus. We used ModelFinder to test substitution models and pick the best fit before tree inference. We used Ultrafast Bootstrap to quickly test candidate trees across 1,000 resampled alignments. We then ran a partitioned concatenated ML tree, treating each aligned file as its own partition with its own best-fit model and rate.

Afterward, we inspected the results: We extacted each gene's "Best fit" substitution model and the best model for each locus in the concatenation. We took the log likelihood of each tree and summed the log likelihoods of each of the 10 gene trees.

Challenges: 
The analysis was a bit time-consuming when running it on a single laptop. 

### Step 5: Creation of species tree (partitioned concatenation)

IQ-TREE 2 is a command-line phylogenomic inference tool used to reconstruct maximum likelihood (ML) trees from sequence alignments. For Step 5, we ran a partitioned concatenation analysis across all 10 aligned loci simultaneously (totaling 54,420 nucleotide sites across 10 partitions). Rather than treating the concatenated supermatrix as one uniform sequence, partitioning allows each locus to retain its own best-fitting substitution model while keeping all 10 loci in a single tree.

Log-Likelihood Comparison:
Concatenation ML Tree Log-Likelihood: **-244,198.9021**

Sum of the 10 Individual Gene Tree Log-Likelihoods: **-243,607.9722**

Difference: **590.9299** log-likelihood units higher for the summed gene trees.
- The sum of the individual gene tree log-likelihoods is slightly higher than the partitioned concatenation log-likelihood.

### Step 6: Creation of ASTRAL Species Tree
ASTRAL (Accurate Species Tree Algorithm) is a command-line phylogenomic tool that estimates a species tree under the multispecies coalescent (MSC) model. Instead of concatenating sequence alignments into a single supermatrix, ASTRAL takes a set of unrooted maximum likelihood gene trees as input, packages them into quartets, and searches for the species tree that maximizes the number of shared quartets across all the input loci. Branch support is calculated as local posterior probabilities (LPP).

All 10 individual ML gene trees generated in Step 4 were combined into a single file inside the `astral_analysis` directory.

### Step 7: Rooting and Plotting the Species Trees

Description of Tools: (`gotree` and FigTree / Python)

Both IQ-TREE 2 and ASTRAL output unrooted phylogenetic trees by default, the trees must be rooted before comparing and interpreting evolutionary relationships. We used gotree, a command-line toolkit for manipulating phylogenetic trees, to root both the concatenated ML tree and the ASTRAL coalescent species tree on the outgroup Ornithorhynchus anatinus (platypus). We then visualized the rooted trees with branch support values using gotree / Biopython / matplotlib .

Both the concatenation ML tree and the ASTRAL species tree were rooted on *Ornithorhynchus anatinus* and saved for plotting and Step 8 comparison.

Comparing Trees:
Tools used: gotree, awk, cat, scp, paste, wc

#### Tutorial:
After completing step 7 and generating the trees, they can now be compared.
#### Step 1:
We first copy the ten ML locus trees to the tree_comparison directory, which allows us to use them as a source of comparison
`cp ~/phylogenomic_analysis/astral_analysis/10_ml_trees.nwk ~/phylogenomic_analysis/tree_comparison/`

#### Step 2:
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

#### Step 3:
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

#### Step 4:
The conda environment is then deactivated with `conda deactivate`, and the server is exited using `exit`.  Next, we use the secure copy protocol to recursively copy the ~/phylogenomic_analysis folder to our personal machine with `scp -r username@erdos.dsm.fordham.edu:~/phylogenomic_analysis ~/`, substituting `~/` with `"$HOME"` if using a Windows machine.

#### Analysis of trees:

#### Comparison of trees:
Our ML Concatenation and ASTRAL trees differ in one key area:  Our ML Concatenation tree places Dasypus novemcinctus (nine-banded armadillo) and Loxodonta africana (African savanna elephant) as being more closely related than the ASTRAL tree, which has Dasypus novemcinctus as one common ancestor removed from Loxodonta africana.  

Calculating the average nRF values for the **ML concatenation tree**: (.429+.143+.286+.000+.429+.286+.143+.286+.143+.286)/10 = **.2431**

Calculating the average nRF values for the **ASTRAL tree**: (.286+.286+.143+.143+.286+.429+.000+.143+.143+.143)/10 = **.2002**

This shows that on average, the ASTRAL tree was closer on average to the concatenated gene trees.  Interestingly, both had one locus with an RF of 0, indicating that both had a species tree that exactly matched the inferred gene tree.  The differences in these trees are likely due to factors such as incomplete lineage sorting.  Specifically, the most related species do not always get the most closely related gene variants.  If a species carries an ancestral variant that other species do not, phylogenomic analysis may incorrectly place the species at an earlier node.  As we only have 10 loci per species, our sequences in one of these two species may have more ancestral variants, or a number of quick branches may lead to errors, leading to incorrect species trees being inferred.  As we see in our comparison with the OrthoMaM tree, this is consistent with our findings.  

**ML and ASTRAL trees**
![alt text](https://github.com/PatrickBiernat/project_repository/blob/main/phylogenomic_analysis./tree_comparison/tree_comparison.png)

#### Comparison with the OrthoMaM v11a (Allio et al., 2022) reference tree:
Comparing to the reference tree, both the ML concatenation tree and ASTRAL tree generally match.  However, in this case, the ML Concatenation tree is actually more accurate than the ASTRAL tree, going back to the difference with Dasypus novemcinctus and Loxodonta africana.  In the reference tree, those two are a separate group and more closely related than the ASTRAL tree would suggest.  This also points to ILS being a cause of error, as the split between those two groups occur much closer than other species in our analysis.  
Additionally, both the ML and ASTRAL trees did not correctly group Myotis brandtii (vesper bat), Tursiops truncatus (common bottlenose dolphin), and Canis familiaris (dog).  The reference tree shows Myotis brandtii as being an outgroup, where our analysis shows Canis familiaris as the outgroup.  
Note that Tupaia belangeri (northern treeshrew) was not shown on the reference tree, so Tupaia chinensis was used due to it being in the same genus.

**OrthoMaM reference tree with species used in analysis**
![alt text](https://github.com/PatrickBiernat/project_repository/blob/main/phylogenomic_analysis./Orthomam_tree_annotated.jpg)


Challenges: 
- A bug where a file extension was accidentally changed to .tree instead of .nwk made initial RF calculations incorrect.
- The OrthoMaM website was not available during the period in which we conducted our analysis, necessitating using the reference tree figure from the class repository and conducting analysis by hand.

### Bibliography:
-Allio R, Delsuc F, Belkhir K, Douzery EJP, Ranwez V, Scornavacca C. 2024. OrthoMaM v12: a database of curated single-copy ortholog alignments and trees to study mammalian evolutionary genomics. Nucleic Acids Research 52(D1): D529–D535. https://doi.org/10.1093/nar/gkad834

-Camacho, C., Coulouris, G., Avagyan, V., Ma, N., Papadopoulos, J., Bealer, K., and Madden, T.L. 2009. BLAST+: architecture and applications. BMC Bioinformatics, 10, 421.

-Cock, P. J., Antao, T., Chang, J. T., Chapman, B. A., Cox, C. J., Dalke, A., ... & De Hoon, M. J. (2009). Biopython: freely available Python tools for computational molecular biology and bioinformatics. Bioinformatics, 25(11), 1422.

-Conda Contributors. conda: A system-level, binary package and environment manager running on all major operating systems and platforms. https://docs.conda.io/projects/conda/
  
-Hunter, J.D. "Matplotlib: A 2D Graphics Environment," in Computing in Science & Engineering, vol. 9, no. 3, pp. 90-95, May-June 2007, doi: 10.1109/MCSE.2007.55.

-Katoh K, Standley DM. MAFFT multiple sequence alignment software version 7: improvements in performance and usability. Mol Biol Evol. 2013 Apr;30(4):772-80. doi: 10.1093/molbev/mst010. Epub 2013 Jan 16. PMID: 23329690; PMCID: PMC3603318.

-Lemoine F, Gascuel O. Gotree/Goalign: toolkit and Go API to facilitate the development of phylogenetic workflows. NAR Genom Bioinform. 2021 Aug 11;3(3):lqab075. doi: 10.1093/nargab/lqab075. PMID: 34396097; PMCID: PMC8356961.

-Thomas KF Wong, Nhan Ly-Trong, Huaiyan Ren, Piyumal Demotte, Hector Banos, Andrew J Roger, Edward Susko, Chris Bielow, Nicola De Maio, Nick Goldman, Matthew W Hahn, Mario dos Reis, Le Sy Vinh, Gavin Huttley, Robert Lanfear, Bui Quang Minh (2026) IQ-TREE 3: Phylogenomic Inference Software using Complex Evolutionary Models. Mol. Biol. Eviol.. https://doi.org/10.1093/molbev/msag117

### Use of AI Tools:
Patrick - Claude was used for debugging code, investigating new software packages, and confirming conceptual understanding.

Meghan - Gemini was used for debugging code, in addition to streamlining and editing code to be more efficient and most applicable to our data. Gemini also used to confirm/explain concepts when explaining and organizing steps of analysis.

Rowan - Gemini was used to explain concepts and confirm understanding of code steps.
