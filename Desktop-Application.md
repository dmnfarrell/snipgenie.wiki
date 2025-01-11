This page describes the GUI layout and functionality.

## Layout

<img src=doc/source/scr1.png width=600px>

## Usage 

An output folder is set and samples are loaded into a table from any folder. Alternatively, a folder from a previous run with the command line tool can be loaded and the sample table automatically populated.
Rows in the table can be selected to align, call or check properties of individual samples. Quality checks similar to fastqc (though more basic) can be performed on any sample. Samples can be removed or added at any time. Simple graphical (bar, scatter or histogram) plots can be made from numerical data in the table e.g. to plot percent coverage across samples. The table of SNPs derived in core.txt can be viewed interactively along with the any vcf file in the results folder. A maximum likelihood tree built from the SNP alignment (with RAxML or fasttree if installed) can be viewed. Finally a table of metadata can be merged with the sample table. This can be used to colour the tree. Advanced users will probably want to create such visualisations themselves but some of these functions will be helpful for beginners.

## Plugins

Extra functionality is available with several plugins. The generally are presented in a sidebar next to the main table. Currently, there are plugins for the following:
    • contamination check of reads against known genomes can be performed per sample
    • species identification from reads using 16S databases
    • M. bovis spoligotype identification from reads 

