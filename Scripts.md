[goat-data/scripts](https://github.com/genomehubs/goat-data/tree/main/scripts) contains a collection of scripts used in the daily import processes. 

# `parse_ncbi_datasets.py`

## Overview

`parse_ncbi_datasets.py` is a Python script used to parse data from NCBI datasets. It processes assembly reports and sequence reports, extracts relevant information, and writes the parsed data to a TSV file.

## Usage
The script is run from the command line with the following syntax:

```
python parse_ncbi_datasets.py [options]
```

## Options
The script accepts the following command-line options:

- `-f`/`--file`: The path to the JSONL input file to parse,
    e.g.: `/path/to/ncbi_dataset/data/assembly_data_report.jsonl`.

- `-c`/`--config`: The path to the configuration file specifying which fields
    to output, e.g.: `/path/to/output/ncbi_datasets_eukaryota.types.yaml`.

- `--features`: A file path to output processed features. If not provided, the script
    will not process features.


## Examples

### Parse an NCBI datasets JSONL file
To parse a JSONL file named `assembly_data_report.jsonl`, using configuration options defined in `ncbi_datasets_eukaryota.types.yaml` use the following command:

```
./parse_ncbi_datasets.py -f assembly_data_report.jsonl -c ncbi_datasets_eukaryota.types.yaml
```

This will parse the data in `assembly_data_report.jsonl` and write the parsed data to a TSV file using the file name specified in `ncbi_datasets_eukaryota.types.yaml`.

### Parse a JSONL file with features
To parse the same JSONL file and process the features, use the following command:

```
./parse_ncbi_datasets.py -f assembly_data_report.jsonl -c ncbi_datasets_eukaryota.types.yaml --features `ncbi_datasets.chromosomes.tsv`
```

This will parse the data as above. For each accession the script will fetch a sequence report using NCBI datasets, and write the parsed data to a TSV file named `ncbi_datasets.chromosomes.tsv`.

# `parse_refseq_organelles.py`

## Overview

`parse_refseq_organelles.py` is a Python script used to parse data from NCBI RefSeq organelle collections. It processes GenBank Flat Files, extracts relevant information, and writes the parsed data to a TSV file. If a previous TSV file exists at the location specified in the config file, it will only be updated if the flat files available are newer than the source date in the config file or if the headers have changed.

## Usage
The script is run from the command line with the following syntax:

```
python parse_refseq_organelles.py [options]
```

## Options
The script accepts the following command-line options:

- `-o`, `--organelle`: One or both of "mitochondrion" and "plastid".
            Required.
- `-c`, `--config`: Path to the YAML configuration file. Required.
- `-i`, `--log-interval`: Interval for logging progress. Default is 1.
- `-r`, `--root-taxon`: Root taxon to filter by. Optional.

## Examples
### Fetch all organelle data:
```
./parse_refseq_organelles.py -o mitochondrion -o plastid -c refseq_organelles.types.yaml
```

### Fetch mitochondrial data for molluscs
```
./parse_refseq_organelles.py -o mitochondrion -r Mollusca -c refseq_mitochondria.types.yaml
```
