Welcome to the sra-tools wiki!






# NCBI SRA Taxonomy Analysis Tool (STAT)

## Table of Contents
1. [Introduction](#introduction)
   - [What is STAT?](#what-is-stat)
   - [What is the NCBI Taxonomy Database?](#what-is-the-ncbi-taxonomy-database)
   - [What is a k-mer?](#what-is-a-k-mer)
   - [How Does the STAT Tool Work?](#how-does-the-stat-tool-work)
2. [STAT Tool Results](#stat-tool-results)
   - [Results Via NCBI](#results-via-ncbi)
   - [Results Via AWS](#results-via-aws)
   - [Results Via GCP](#results-via-gcp)
3. [Install the STAT Tool](#install-the-stat-tool)
   - [Setup Requirements](#setup-requirements)
   - [Database Options](#database-options)
   - [Installation Steps](#installation-steps)
4. [Using the STAT Tool](#using-the-stat-tool)
   - [Querying the Smaller Database (.dbss)](#querying-the-smaller-database)
   - [Querying the Larger Database (.dbs)](#querying-the-larger-database)
   - [Viewing Taxonomy Rank](#viewing-taxonomy-rank)
5. [Database Details](#database-details)
   - [Database Structure](#database-structure)
   - [K-mer Generation](#k-mer-generation)
   - [Database Merging Process](#database-merging-process)
6. [Technical Reference](#technical-reference)
   - [Super Kingdoms](#super-kingdoms)
   - [Reference Sequence Genome References](#reference-sequence-genome-references)
7. [Additional Resources](#additional-resources)
   - [Citation](#citation)
   - [Contact Information](#contact-information)

[Previous content remains the same through Installation Steps...]

# NCBI SRA Taxonomy Analysis Tool (STAT)

## Table of Contents
1. [Introduction](#introduction)
   - [What is STAT?](#what-is-stat)
   - [What is the NCBI Taxonomy Database?](#what-is-the-ncbi-taxonomy-database)
   - [What is a k-mer?](#what-is-a-k-mer)
   - [How Does the STAT Tool Work?](#how-does-the-stat-tool-work)
2. [STAT Tool Results](#stat-tool-results)
   - [Results Via NCBI](#results-via-ncbi)
   - [Results Via AWS](#results-via-aws)
   - [Results Via GCP](#results-via-gcp)
3. [Install the STAT Tool](#install-the-stat-tool)
   - [Setup Requirements](#setup-requirements)
   - [Database Options](#database-options)
   - [Installation Steps](#installation-steps)
4. [Using the STAT Tool](#using-the-stat-tool)
   - [Querying the Smaller Database (.dbss)](#querying-the-smaller-database)
   - [Querying the Larger Database (.dbs)](#querying-the-larger-database)
   - [Viewing Taxonomy Rank](#viewing-taxonomy-rank)
5. [Technical Details](#technical-details)
   - [Reference Sequence Genome References](#reference-sequence-genome-references)
   - [Citation](#citation)
   - [Contact Information](#contact-information)

## Introduction

### What is STAT?
The NCBI SRA Taxonomy Analysis Tool (STAT) identifies the taxonomic distribution of reads from next generation sequencing runs. The tool maps individual sequencing reads to the taxonomic hierarchy and reports the taxonomic composition of reads within a sequencing run.

When users submit sequence data to NCBI Submission Portal, they include BioSample type metadata that includes taxonomy metadata. The SRA submissions are run against the STAT tool to verify the submitted metadata as well as to add the submission's taxonomy to the NCBI Taxonomy Database.

### What is the NCBI Taxonomy Database?
The STAT tool uses the publicly-available NCBI Taxonomy database containing over 100,000 taxa. The database is built from our entire sequence collection, which is terabytes of input sequences representing millions of unique k-mer.

### What is a k-mer?
A k-mer is a unique sequence of DNA that is 32 base-pairs long and has its own taxonomic identification (Tax ID).

When users submit sequences to the SRA Archive, each run is compared against the Taxonomy Database. When the submission matches k-mers in the database, the results are added to the submission's metadata to verify the submission.

#### Taxonomy Output Format

| Output | Description |
|--------|-------------|
| tax_id | Integer ID of the taxonomy record |
| rank | The taxonomic rank |
| name | Scientific name of the rank/organism |
| total_count | The total count is the number of k-mer hits for the records and all its children |
| self_count | The count of k-mer hits for the record itself |

### How Does the STAT Tool Work?
STAT tool maps sequencing reads to a taxonomic hierarchy using a two-step strategy based on exact query read matches to precomputed k-mer dictionary databases. The two-step process reduces computational load.

The process works as follows:
1. After submission upload via the SRA Submission Portal, STAT renders the input sequence into 32 bp k-mers
2. Matches values against a smaller database identifying taxa for deeper analysis
3. Uses Tax IDs identified in step 1 to select densely sampled k-mers
4. Completes a second pass focusing on a densely populated database of potential k-mers

## STAT Tool Results

### Results Via NCBI
1. From Entrez, click on a Run
   - Optionally from the Run Browser, enter SRR Accession
2. Click the Analysis tab to view Taxonomy Analysis results

### Results Via AWS
For information on searching AWS Taxonomy metadata, see Athena.

### Results Via GCP
For information on searching GCP Taxonomy metadata, see BigQuery.

## Install the STAT Tool

### Setup Requirements
- GitHub account to clone repositories
- Linux machine with Python 3
- Storage space for database:
  - Smaller Database Option: ~101 GB
  - Larger Database Option: ~188 GB

### Database Options
#### Smaller Database Option (~101 GB)
- Uses two-step process
- Requires taxonomy list file
- Coronaviridae taxonomy list available
- Other taxonomy lists available by request

#### Larger Database Option (~188 GB)
- Uses one-step process
- Requires significant computing resources
- No taxonomy list needed

### Installation Steps

1. Create ANT_HOME directory and install Apache Ant:
```bash
export PATH=${PATH}:${ANT_HOME}/bin
```

2. Install prerequisites:
- cmake (from https://cmake.org/download/)
- Current Java version
- Set JAVA_HOME:
```bash
export JAVA_HOME=<location of java>
```

3. Create and enter SRC directory:
```bash
mkdir SRC
cd SRC
```

4. Clone required repositories:
```bash
git clone https://github.com/ncbi/ncbi-vdb.git
git clone https://github.com/ncbi/sra-tools.git
git clone https://github.com/ncbi/ngs-tools.git
```

5. Configure each repository:
```bash
cd ncbi-vdb
./configure
make

cd ../ngs-tools
./configure
make

cd ../sra-tools
./configure
make
```

[Continued in next section due to length...]

## Using the STAT Tool

### Querying the Smaller Database
1. Download required files:
   - tree_filter.dbss (~101 GB): https://sra-download.ncbi.nlm.nih.gov/traces/sra_references/tax_analysis/tree_filter.dbss
   - Annotation file: https://sra-download.ncbi.nlm.nih.gov/traces/sra_references/tax_analysis/tree_filter.dbss.annotation
   - Taxonomy list file (for your specific taxonomy)

2. Run the aligns_to command:
```bash
aligns_to -dbss {path_to_downloaded tree_filter.dbss} \
         -tax_list {path to tax_list} \
         -out {output_filename} \
         {path to sequence data}
```

Example:
```bash
aligns_to -dbss /netmnt/vast01/sra/sra01/tax_analysis/tree_filter.dbss \
         -tax_list ./example_data/coronaviridae.tax_list \
         -out sars2_example.dbss.hits \
         ./example_data/sars2_example.fasta
```

### Querying the Larger Database
1. Download the tree_filter.dbs file (~188 GB):
   - https://sra-download.ncbi.nlm.nih.gov/traces/sra_references/tax_analysis/tree_filter.dbs

2. Run the aligns_to command:
```bash
aligns_to -dbss {path_to_downloaded tree_filter.dbs} \
         -out {output_filename} \
         {path to sequence data}
```

Example:
```bash
aligns_to -dbss /path/to/tree_filter.dbs \
         -out output.dbs.hits \
         ./example_data/SRR1553418.fasta
```

### Viewing Taxonomy Rank
To view results in Taxonomy rank format:
```bash
/path/to/SRC/ngs-tools/tools/tax/bin/hits_to_report.sh ./output.dbs.hits
```

## Database Details

### Database Structure
- Each k-mer record is stored as a 12-byte pair (k-mer, TaxId)
- K-mer: 8-byte (64-bit) integer using 2 bits per base
- TaxId: 4-byte (32-bit) integer
- Files are sorted by k-mer for binary search optimization

### K-mer Generation
- Uses 32 bp segments
- Generated from input sequences with assigned NCBI Taxonomy Id (TaxId)
- Creates dictionary of unique k-mers for each TaxId

### Database Merging Process
1. Starts from leaf nodes
2. Recursively merges binary files
3. K-mers specific to a leaf remain diagnostic
4. Common k-mers move up to parent nodes
5. Results in single merged database file (tree_filter.dbs)

Note: Approximately 20% of Homo sapiens 32 bp k-mers remain unique to human, with 80% merged up the eukaryotic tree.

## Technical Reference

### Super Kingdoms
The NCBI Taxonomy Database includes four root Super Kingdoms:
1. Archaea
   - 722 species
   - 1,330 total nodes
2. Bacteria
   - 20,259 species
   - 29,835 total nodes
3. Eukaryota
   - 455,421 species
   - 638,336 total nodes
4. Viruses
   - 4,656 species
   - 7,583 total nodes

### Reference Sequence Genome References
- Based on NCBI RefSeq genomic database
- Supplemented with viral genome set from nt
- Used as source for k-mer creation in both "coarse" and "fine" sets
- Mapped to taxonomy hierarchy using NCBI Taxonomy database
- Database contained 2,383,364 taxonomy nodes (as of March 2020)

## Additional Resources

### Citation
The publication associated with this tool is available here: https://pubmed.ncbi.nlm.nih.gov/34544477/

### Contact Information
For assistance, contact SRA staff at: sra@ncbi.nlm.nih.gov