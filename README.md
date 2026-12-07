# project_repository
Bioinformatics Final Project Repository

## About:
### Research Question:
When comparing ASTRAL and ML Concatenation Species Trees in a limited dataset, are the areas that the two disagree in the same areas that disagree with the OrthoMAM Reference Tree?

### Approach:
To test this question, we utilized an analysis pipeline that took an input of 10 orthologous loci, each with sequences from 10 species, from the OrthoMAM database.  These sequences were then identified, aligned, had gene trees inferred and then had species trees inferred.  Finally, these trees were plotted and compared with the OrthoMAM reference tree.  

### Alternative approaches:
One large area of investigation that was not fully pursued was the use of alternative tree creation algorithms.  Specifically, Bayesian algorithms were briefly looked into, especially as their increased computational requirements were partially offset by the relatively small dataset.  However, the tools that were researched (e.g., BPP, MrBayes, StarBEAST3) would have been difficult to implement.  Major concerns included: 
- the workflow for these packages was substantially different from the one that we had used for IQTREE and ASTRAL analysis and would have required the creation of a new pipeline
- Bayesian techniques are especially susceptible to incorrect prior parameters, which would be difficult to infer or require additional computations to find


### Challenges:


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
