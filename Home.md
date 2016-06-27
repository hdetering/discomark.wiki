# What is DiscoMark?

DiscoMark is a bioinformatics program designed to make it easy to develop **phylogenetic markers** from **orthologous DNA sequences**. One of the more tedious tasks in phylogenetics is picking the right markers and **design PCR primers** for them to be amplified in the samples of interest. DiscoMark supports researchers in this process and scales it up to the genome level by automating the steps from multiple sequence alignment to PCR primer design.

Read more about how to fine-tune the marker discovery process:
* [Available command line options](https://github.com/hdetering/discomark/wiki/Command-Line-Options)
* [How to configure DiscoMark](https://github.com/hdetering/discomark/wiki/Configuration)

# Input data

Any kind of orthologous **nucleotide sequence data** can be used as input for marker design. DiscoMark expects the input data to be structured as follows:
* 1 folder per taxon (e.g. species)
* 1 file per orthologous group (e.g. gene), with the filename starting with the ortholog id. *Note*: sequences  of all input species will be matched according to their ortholog id (which is the filename up to the first '.')

example for 2 species and 3 genes:
```
├── Baetis
│   ├── 413058.cds.fa
│   ├── 413088.cds.fa
│   └── 413294.cds.fa
└── Cloeon
    ├── 413058.cds.fa
    ├── 413088.cds.fa
    └── 413294.cds.fa
```

So far, DiscoMark is confirmed to work with output from the ortholog prediction program [HaMStR](http://www.deep-phylogeny.org/hamstr/) (Ebersberger et al. 2009) and Orthograph (https://github.com/mptrsen/Orthograph).

*Important*: With default settings, HaMStR will output the CDS (with introns removed) as well as the protein sequence for each gene:
```
ls hamstr_out/species_A
411847.cds.fa
411847.fa
411851.cds.fa
411851.fa
411858.cds.fa
411858.fa
[...]
```
The current version of DiscoMark can take as input directly the output folders from the ortholog prediction.

# Output

The main output of DiscoMark is a set of PCR primer pairs that amplify the genes contained in the input data. The graphical, interactive HTML output, including the primer list as well as an alignment viewer showing the primer locations supports the user in selecting the primer pairs best suited for their research question. 