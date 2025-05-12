## What are the meanings of target list status categories?

- `long_list` refers to the full wish-list of a sequencing initiative. It includes all potential target species covered by the scope of an individual project.

- `other_priority` is used as a flag for the species with a higher likelihood of sequencing out of a project's list of targets. They are usually species with collection or funding secured or the subset that marks the current phase of a project. We recommend using this flag for all species that are been actively worked to facilitate retrieval of metadata for this subset and building of progress reports
 
- `family_representative` is used as a flag in taxon-scope projects that chose to divide theirs sequencing goals based on taxon ranks (e.g. DToL, GAGA, B10K). In these projects, this flag is a way to inform priority fitting their goals


## Is the list of a project a claim for sequencing exclusivity?
**No.** The list categories of GoaT are intended to help coordinate and avoid duplication of effort, not to centralise control over which species get sequenced by whom.

* The `long_list` serves as a list of all species that adhere to a project scope. It is intended as a source of information about which species are potentially interesting for each EBP project. 

> Community members should not have to contact sequencing centres to sequence a species listed by them, but could choose to do so to initiate collaborative efforts. 

> Contacting projects is particularly encouraged when the species is already collected. A project main contact is displayed on its [project page](https://goat.genomehubs.org/projects/all_projects).



## Why can't I find the data for a species that GoaT says been sequenced?

This comes from misinterpretation of **sequencing planned _versus_ sequencing done**
  * In most cases there is confusion about what data GoaT stores. In terms of sequencing status, GoaT is collating three different main things:
1. information about the genome resources that **already exist** in INSDC
2. information about the **future intentions** to sequence target species
3. information about the **status of currently ongoing** genome generation projects

## How are EBP standard criteria and dates calculated?

* Assemblies are assessed against the [Report on Assembly Standards](https://www.earthbiogenome.org/report-on-assembly-standards) produced by the EBP’s [Scientific Subcommittee for Sequencing and Assembly](https://www.earthbiogenome.org/sequencing-assembly), using a relaxed interpretation to account for GoaT not having the data available to make a complete assessment against all stated criteria. In practice this means GoaT primarily relies on the proportion of sequence data assigned to chromosomes in combination with N50 values for scaffold and contig length. The function used to assign these values is included in the [goat-data](https://github.com/genomehubs/goat-data) repository [here](https://github.com/genomehubs/goat-data/blob/0d935c03580643732e03188598cbeee5b4389115/pipelines/assembly/assembly_methods.py#L226C1-L265C17), and should be considered the definitive description.

* From the September 2024 revision, the primary metrics required to meet the EBP assembly standard are _"**`6.C.Q40`**, i.e. megabase N50 contig continuity and chromosomal scale N50 scaffolding, with less than 1/10,000 error rate"_. In GoaT, chromosomal scale scaffolding is assigned based on the additional criterion _"> 90% sequence assigned to candidate chromosomal sequences"_ and data for error rate are not available so the highest quality assemblies are assigned **`6.C`**. Reflecting the fact the some genomes are too small to meet this threshold, GoaT assigns a value of **`5.C`** to assemblies with scaffold N50 < 1 Mb provided they have chromosome scale scaffolding and contig N50 > 100 kb.

* As the Report on Assembly Standards is an evolving document, GoaT also assigns a value of **`6.7`** to assemblies that meet an earlier definition based on contig (> 1 Mb) and scaffold (> 10 Mb) N50 contiguity, regardless of the proportion assigned to chromosomes. A corresponding value of **`5.6`** is assigned to assemblies with scaffold N50 between 1 Mb and 10 Mb, contig N50 > 100 kb, but _**only**_ if they have chromosome scale scaffolding. This is distinct from the `5.C` value described above as with scaffold N50 >= 1 Mb, megabase contig N50 could, in principle, be attained.

* All assemblies that are assigned any of the above values for `ebp_standard_criteria` have `ebp_standard_date` set to the release date of the assembly. These values are aggregated at the (sub)species and higher taxonomic levels by selecting the earliest `ebp_standard_date` across all assemblies or descendant taxa and listing all applicable values for `ebp_standard_criteria`. Users requiring a stricter definition, e.g. only including **`6.C`** assemblies should filter `ebp_standard_criteria` accordingly, noting, however, that the `ebp_standard_date` may still reflect an earlier assembly that met one of the alternative sets of criteria.