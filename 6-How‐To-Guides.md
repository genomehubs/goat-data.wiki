## Search using taxon
**tax_name**:

Will return metadata for the exact match and synonyms of the taxon name used in the query.
***
_Example of a single result using tax_name_
<img width="677" height="242" alt="Screenshot 2025-07-31 at 01 05 57" src="https://github.com/user-attachments/assets/90474173-ebbc-4a30-815a-28758dcea52e" />

***
_Example of multiple results using tax_name_
<img width="677" height="242" alt="Screenshot 2025-07-31 at 01 12 17" src="https://github.com/user-attachments/assets/7c5e93f5-ec04-4f8e-b392-f62975366021" />

***
_Example of enforcing a single match result using tax_name and specifying the scientific name_
&nbsp;

<img width="677" height="242" alt="Screenshot 2026-02-13 at 14 55 38" src="https://github.com/user-attachments/assets/202cf281-862c-455f-b333-67d6ed3ad4a6" />
&nbsp;

***

**tax_tree**:

Will return all descendants of entered taxon.
***
<img width="678" height="519" alt="Screenshot 2025-07-31 at 01 06 18" src="https://github.com/user-attachments/assets/474c09cc-ecf5-4c33-b180-77b840c7e726" />

***

**tax_lineage**:

Will return all taxon ranks above entered taxon.
<img width="688" height="536" alt="Screenshot 2025-07-31 at 01 05 28" src="https://github.com/user-attachments/assets/436283a5-705c-4be0-b001-d2ce58d3efde" />


## Get assembly metadata
- record page
- search result tables
- api

## Get samples metadata


## Get reports

- Arc
- Histogram
- Map
- Scatterplot
- Sources
- Table
- Tree

## Query for absence of data

**Is there a way of interrogating GoaT to show the phyla that have no assembly data (i.e. the genome sequencing gaps)?**

There are many ways to go about this. For example:
 
- Querying for `assembly_level=null` to retrieve list of taxa with missing data (within INSDC) as a proxy for assembly gaps 
[goat_link](https://goat.genomehubs.org/search?query=tax_tree%282759%5BEukaryota%5D%29%20AND%20tax_rank%28phylum%29%20AND%20assembly_level%3Dnull&result=taxon&includeEstimates=true&taxonomy=ncbi&size=100&offset=0&fields=genome_size%2Cassembly_level%2Cassembly_span%2Csequencing_status%2Clong_list&names=&ranks=#tax_tree(2759%5BEukaryota%5D)%20AND%20tax_rank(phylum)%20AND%20assembly_level%3Dnull);
 
- Using the toggle on the actual columns as a filter to remove any taxon (and their descendants) with direct values for a field (note that the colour squares for direct and descendants under the column of `assembly_level` are no longer checked) 
[goat_link](https://goat.genomehubs.org/search?query=tax_tree%282759%5BEukaryota%5D%29%20AND%20tax_rank%28phylum%29&result=taxon&includeEstimates=true&taxonomy=ncbi&size=100&offset=0&fields=genome_size%2Cassembly_level%2Cassembly_span%2Csequencing_status%2Clong_list&excludeDirect%5B0%5D=assembly_level&excludeDescendant%5B0%5D=assembly_level&emptyColumns=true#tax_tree(2759%5BEukaryota%5D)%20AND%20tax_rank(phylum)).

To change the level of the query, edit the `tax_tree()` and `tax_rank()` with the desired group and level (i.e. `metazoa` and `genus`). Note that the result contains only eukaryotic taxa registered in the [NCBI taxonomy](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=2759) and synonyms.  
