# What is GoaT for?
Genomes on a Tree (GoaT) is a system that collates useful information pertaining to genome sequencing of Eukaryota in a phylogenetic context, and estimating missing values for unstudied/analysed species by phylogenetic interpolation.

# GoaT Mission Statement
To provide a centralised source of genome metadata and help the overall coordination, definition, and tracking of sequencing projects.

# How does GoaT Work?
GoaT delivers data via an Application Programming Interface [API](https://goat.genomehubs.org/api) which feeds a Web User Interface (UI) and a Command Line Interface [goat-cli](https://github.com/genomehubs/goat-cli). The GoaT [web page](goat.genomehubs.org) provides a visual interface for the API queries, allowing data exploration and also retrieval of query results via download.

## WebUI Search:
> * The GoaT UI is hosted on goat.genomehubs.org
> * - Search box receives the query terms
> * - Generates a link interchangeable with the API request link
> * - Retrieves information from API
> * - Displays summary estimate as table
> * - A summary value is one value that represents one or multiple observations
> * - An estimate is one value computed via phylogenetic extrapolation using a defined summary method (e.g. median, mode, max, min, etc.)

For more details on attributes and colour-coded summary values visit our [GoaT help](https://goat.genomehubs.org/help) page or our screen recordings on [GoaT YouTube channel](https://www.youtube.com/watch?v=YzT4GDccdh8&list=PLiPQcLZjjaAVAqz4FXvunFnWRkaJeqe3d&index=2).

