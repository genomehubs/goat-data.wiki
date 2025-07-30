## How can I cite GoaT in my research?
Please cite the GoaT paper: https://wellcomeopenresearch.org/articles/8-24/v1.  

GoaT encourages also citing source databases for specific queries. Those can be retrieved via [custom report on GoaT Web](https://goat.genomehubs.org/search?query=tax_name%28chiroptera%29&result=taxon&includeEstimates=true&taxonomy=ncbi&report=sources&size=50#tax_name(chiroptera)) and API

![Screenshot 2025-05-08 at 01 05 49](https://github.com/user-attachments/assets/fad3c2cf-1016-426e-a2c9-1034adb5f62c)


## How can I perform a query in GoaT and how can I interpret the output? 
You can find many examples of queries in the [GoaT YouTube channel](https://www.youtube.com/@genomesonatree). Your query results will be a list of taxa or assemblies meeting the combination of conditions specified for the attributes, which include:
- the attribute name; 
- attribute values (ex: project acronyms, integers, `null`, etc.) and; 
- operators (ex: equal to `=`, not equal to `!=`, or `,`, etc.). 

Columns in the result table are independent of one another, so the number of items on the resulting list will be a reflection only of the query parameters.

Keep in mind that:
- tables display a single summary value, not all of the possible values of an attribute for a species;
- result fields (columns) are independently populated. For example, not all sources might provide diploid and haploid chromosome numbers for a taxon, so summary values (in this case, the modal number across all sources) might not have the expected 2:1 relationship when multiple values are available for a species.
- direct values are the summary of real observations, whereas the ancestrally derived estimates are the propagated summaries from all observations from species sharing the closest ancestral node. For example: the modal chromosome number of all species within the same family will be reported for a species when no data is available for congeneric species.

The GoaT team is working on new tutorials and encourage users to [requests tutorials](https://github.com/genomehubs/goat-data/wiki/2-About-GoaT-FAQs#where-can-i-find-tutorials) that can best address their specific needs. The tutorials will include explanations on how to interpret their queries.

## What are the most important attributes in GoaT?
This depends on the user and their needs. Data ranges from species names and synonyms to genome annotation summaries. Please contact us describing your  user-cases and we will be happy to create tutorials with a quick overview on how to best use GoaT for your needs


## What does the ancestral genome size mean and how is it calculated?
GoaT does not compute ancestral values, rather create summary values using the backbone taxonomy to propagate values and fill missing data across the tree.  

For genome size, the median of existing summary values at the species level is used to estimate a summary value for the closest ancestral node (e.g. genus); that summary value is in turn used to fill missing values for congeners without genome size direct measurements on the database. When there is no  available summary for a genus (no species with genome size recorded), GoaT looks for the summary propagated from the closest ancestral node and uses those to fill the gaps. The assumption is that the median estimates will provide an educated guess based on phylogeny rather than blind guess when calculating sequencing effort for taxa with missing data.


## Can I download data from GoaT?
You can and should! Under the results table, there are many options to download the data from your query (see figure). Remember that a direct download will provide you with the summary values (1 value per field), but there are options in the dropdown to retrieve all raw values per source, if you need.


> **Glossary of download formats available from GoaT Web and API:**
- `TSV` _table with tab-separated fields_
- `CSV` _table with comma-separated fields_
- `JSON` _JavaScript Object Notation, standard file format for data exchange between web applications_
- `Tidy Data` _table with 1 summary value per row and each row corresponding to a column (field); information of aggregation source (direct versus estimate) and method (mode, median, primary, etc.) provided_
- `Raw Values` _All direct (raw) data displayed as 1 value per row with an additional column to specify the source. No aggregation or estimates._


<img width="85" height="144" alt="Screenshot 2025-07-30 at 20 12 26" src="https://github.com/user-attachments/assets/b8f31b38-07b9-41ff-a9b2-75462fd7431b" />


