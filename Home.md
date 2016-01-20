# What is DiscoMark?

DiscoMark is a bioinformatics program designed to make it easy to develop **phylogenetic markers** from **orthologous DNA sequences**. One of the more tedious tasks in phylogenetics is picking the right markers and **design PCR primers** for them to be amplified in the samples of interest. DiscoMark supports researchers in this process and scales it up to the genome level by automating the steps from multiple sequence alignment to PCR primer design.

# Input data

Any kind of orthologous nucleotide sequence data can be used as input for marker design. So far, DiscoMark is confirmed to work with output from the ortholog prediction program [HaMStR](http://www.deep-phylogeny.org/hamstr/).

# Output

The main output of DiscoMark is a set of PCR primer pairs that amplify the genes contained in the input data. The graphical, interactive HTML output, including the primer list as well as an alignment viewer showing the primer locations supports the user in selecting the primer pairs best suited for their research question. 