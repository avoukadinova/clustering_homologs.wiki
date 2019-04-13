# CLUST_HORO CLUSTERING HOMOLOGS ALGORITHM

## Overview of clust_horo

When given a plethora of gene sequences (to be exact, over 100,000) from various organisms, the mere idea of determining which sequences are most similar can make one’s head (and computer) crash. Comparative biology and the ability to recognize homologous (similar in position, structure, and evolutionary origin but not necessarily in function) genes (i.e., homologs) is crucial to genome annotation, protein structure, and phylogenetics. This large set of next-generation sequencing data requires high-speed, efficient, and convenient bioinformatics algorithms to accurately execute clustering sequences. 

The current standard to clustering homologs is USEARCH due to its impecable run time. Although faster, USEARCH often fails to cluster sequences that are actually homologous due to the nature of the algorithm. Our solution to USEARCH is an executable algorithm called clust_horo that retains the desired “fast” speed of USEARCH, but also removes the bias by iteratively performing clustering on the UCLUST output to produce a more accurate homolog clustering of the data. This removes any unnecessary clusters. Effectively, clust_horo is still able to handle large data sets of 80,000 to 200,000 gene sequences (in fasta format) while maintaining a relatively low run time.

## Running clust_horo

### FLAGS

-i/ --input

Input flag is required for the clust_horo algorithm to work. The input file MUST be in FASTA format!

-o/ --output 

Output file name given to which the results are written to. This does not need an extension (i.e., output.txt) as our algorithm automatically makes the output a text file.

-t/ --threshold

Minimum similarity threshold given for when clustering the sequences. A threshold of 0.45 means cluster sequences that are 45% similar or more. The default is 0.50.

-m/ --minseqlen

Minimum sequence length throws out any input sequences that are below this number (i.e., -m 30 means all sequences less than 30 nucleotides in length are removed from the input data). The default is 0.

-s/ --sort

The sort flag is recommended for sorting your input sequences in descending length, abundance, or both. The default is no sorting at all.
Select 0 to not sort the input
Select 1 to sort the input file in decreasing sequence length
Select 2 to sort the input file in decreasing sequence abundance
Select 3 to sort the input file in decreasing sequence length and abundance

-p/ --processors

The processors flag is used for threading. Select the number of threads you want to use. The default is 1.

An example of running clust_horo is shown below.

```{r eval=FALSE,echo=TRUE}
./clust_horo -i sampleinput1.fasta -o ecoligenome -m 50 -t 0.80 -s 3
```