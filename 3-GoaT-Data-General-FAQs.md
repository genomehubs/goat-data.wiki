## What types of data are available in GoaT?

A complete list and description of attributes can be found in the [`help`](https://goat.genomehubs.org/help) tab on GoaT Web. Below are a few examples:
* Taxon names, taxon trees, taxon ranks, taxon lineage
* Genome and organelle assembly accessions and associated metadata
* Summary values, Raw data and Estimates for metadata useful for planning, carrying out and reporting of genome sequencing, such as:
>  * Metadata from done assemblies, general assembly metrics (length, type, level, etc.), assembly analyses (n50, BUSCO completeness, GC content, etc.), most recent transcriptome and annotation summaries (total number of reads, gene count), organelle genome features, karyotype metadata (chromosome counts, ploidy, sex chromosomes), genome size, lists of species planned and in progress, UK legislation, country of occurrence, estimates for missing data and summary values for all taxonomic ranks.

## Where do GoaT data come from?
GoaT provides access to different types of metadata anchored to a tree of the National Center for Biotechnology Information (NCBI) [taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy) for Eukaryota. Metadata comes from various sources, including:
* Public assembly databases, mainly the International Nucleotide Sequence Database Collaboration ([INSDC](https://www.insdc.org/)), but some from the China National GeneBank DataBase ([CNGBdb](https://db.cngb.org/));
* Specialized databases for information on karyotype, ploidy, genome size, country species lists, legislation, etc;
* Phylogenetic trees  from the NCBI taxonomy;
* Reports

## What are the main results on GoaT?
You can have two types of results displayed in GoaT:
* A list of taxa, assemblies or samples (in table format) meeting the criteria used in your search with a selection of fields (columns) with their respective summary values;
* A summary page (with all metadata available) for a taxon, assembly or sample.

## What is a GoaT index?
An index  represents the level at which GoaT will record and present the information. GoaT currently aggregates all its metadata into 3 indexes: ‘taxon’, ‘assembly’ and ‘sample’. 
When using the taxon index, for example (see figure below), all the information for a particular species (name, synonyms, karyotype, assembly level, etc.) will be 'linked’ to it's taxon identifier (currently NCBI Taxon ID). 

Whenever a user looks for that taxon using GoaT, all of the information for it can be retrieved at once, regardless of source. Similarly, all the information for a particular assembly accession can be retrieved by looking for its identifier in the GoaT search box (some information will come directly from the sequence repository, but other information is linked to that assembly if available anywhere else among GoaT sources)

![Screenshot 2025-05-08 at 00 43 31](https://github.com/user-attachments/assets/44a5b8b3-a229-4910-b5d5-7d6010121427)
>The taxon index is the default mode of GoaT Web queries

***

## Can I add data or request to add data to GoaT?
Yes, we encourage you to suggest new sources of genome-relevant data for GoaT. GoaT sources must be publicly available so we can redirect users to it. Please [open an issue](https://github.com/genomehubs/goat-data/issues/new/choose) on GitHub providing the information on what metadata you wish to see on GoaT and where GoaT can retrieve it. For sequencing initiatives that wish to contribute target and status lists, please refer to [How can sequencing projects contribute target and status lists to GoaT?](https://github.com/genomehubs/goat-data/wiki/5-Sequencing-Initiatives-on-GoaT#how-can-sequencing-projects-contribute-target-and-status-lists-to-goat)


