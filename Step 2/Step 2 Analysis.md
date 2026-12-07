For step 2, we used BLAST to identify the loci.

## Description of BLAST:
BLAST (Basic Local Alignment Search Tool) is a tool on the NIH website that finds regions of similarity in biological data. It compares an input (such as a nucleotide sequence) and searches for similar sequences in a large database. It can be used for many reasons, including sequence identification, homology and evolutionary patterns, and statistical significance.

Note: There is a way of doing this in command-line, however it is a more user friendly/clearer interface to use the BLAST database directly. Additionally, BLAST has connected information about the genes found, which is helpful for the analysis.

## Steps for BLAST analysis (manual method):
- Download the FASTA files. Go to GitHub for your group under the project repository and download all of the FASTA files (10 in total).
- Go to BLAST and click on blastn. Using blastn is necessary because our FASTA files contain nucleotide sequences, which are used for a nucleotide query against the blastn nucleotide database.
- At the top of the page, under Enter Query Sequence, there is a text box and a button to choose a file. Click on the choose a file button and upload the first of your files.
- Keep the standard settings. Click on the BLAST button.
- The output will generate lots of information. The first link under description shows the closest match in the database. Report the species name, gene name, and gene symbol, which are all located in that link. Report the E-value (the number of hits expected to occur by chance) and the percent identity (the percentage of identical aligned positions between your query sequence and the database sequences).
- Over the related information header on the right side of the page, there is a link for gene - associated gene details. Click on that and scroll down to find the gene functions.
- Build a table in a document with all the information above. Repeat for each species and FASTA file.

## Limitations: 
Doing the BLAST analysis manually for each file can be time-consuming, as you have to wait for the website to load and reupload a new file. However, the wait time is not very long and takes a similar amount of time as doing it through the command line.
