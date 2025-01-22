Extra functionality in the desktop application is available with several plugins. The generally are presented in a sidebar next to the main table. Currently, there are plugins for the following:

* contamination check of reads against known genomes can be performed per sample
* species identification from reads using 16S databases
* M. bovis spoligotype identification from reads 

# Checking for contamination

The program includes a plugin tool called Contamination Check for this purpose. It allows you to check for the presence of possible contaminants by aligning a subset of the reads against arbitrary genomes that you can add. A number of bacterial genomes are provided by default but you will usually want to customise this. There are two ways to add a sequence:

* Find the sequence you want, download it and add from the local file system using the 'Add Sequence' button.
* You can download directly from NCBI using an accession number. To make it easier to find the sequence you want there is a link to the nucleotide search page accessible via the help menu. This will open the page inside the application in a browser tab.

When you add references the top list will be updated, you can deselect if you don't want to include them in the search. By default the output is written to the 'contam' folder in your results folder. Use *Clean Files* to remove the temporary bam files if they are taking too much space or you want to restart. Once you have the references to check against, select the samples in the main table you want to check and click run in the plugin dialog. This aligns a sample of the reads to each reference in turn. 

Results are displayed as a separate table in the plugin dialog. This will show the number of reads mapped to each reference. This gives a **rough idea** of the composition of our sample and whether it contains what we expect. Note that some reads may align to multiple references if they are similar so percentages will reflect this. This is a 'quick and dirty' method but is generally fast to run.

<img src=https://github.com/dmnfarrell/snipgenie/blob/master/img/contam_check.png>

# Genome assembly

This will simply run Spades on your selected rows. It can be a slow process though. You will need Spades installed. 

# Species identification

This plugin uses an NCBI 16S rRNA database to identify species by matching the rRNA gene sequences found in the sample. The reads however have to be assembled first. You can use the assembly plugin to do this. This utilises spades so that has to be installed. Assembly can be quite slow so this method would be appropriate if you know you have low contamination and want an exact identification of the species.

<img src=https://github.com/dmnfarrell/snipgenie/blob/master/img/species_check.png>

# M. bovis spoligotyping

This plugin is for M.bovis samples only. There is no sidebar. You simply select the rows in the table to run and choose from the plugin menu. When complete the identified spoligotype will appear in a column 'SB'.