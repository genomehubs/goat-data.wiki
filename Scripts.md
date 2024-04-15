[goat-data/scripts](https://github.com/genomehubs/goat-data/tree/main/scripts) contains a collection of scripts used in the daily import processes. 

# parse_ncbi_datasets.py

## Overview

parse_ncbi_datasets.py is a Python script used to parse data from NCBI datasets. It processes assembly reports and sequence reports, extracts relevant information, and writes the parsed data to a TSV file.

## Usage
The script is run from the command line with the following syntax:

```
python parse_ncbi_datasets.py [options]
```

## Options
The script accepts the following command-line options:

- `--file`: Specifies the JSONL file to parse.
- `--features`: Specifies the features to process.

## Examples
Here are some examples of how to use the script:

### Parse an NCBI datasets JSONL file
To parse a JSONL file named data.jsonl, use the following command:

```
python parse_ncbi_datasets.py --file data.jsonl
```

This will parse the data in data.jsonl and write the parsed data to a TSV file.

### Parse a JSONL file with features
To parse a JSONL file named data.jsonl and process the features, use the following command:

```
python parse_ncbi_datasets.py --file data.jsonl --features
```

This will parse the data in data.jsonl, process the features, and write the parsed data to a TSV file.