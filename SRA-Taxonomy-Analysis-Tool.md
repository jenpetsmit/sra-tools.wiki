# Table of Contents
1. [Intro](#intro)
   - [What is STAT?](#what-is-stat)
   - [What is the NCBI Taxonomy Database?](#what-is-the-ncbi-taxonomy-database)
   - [What is a k-mer?](#what-is-a-k-mer)
   - [How Does the STAT Tool Work?](#how-does-the-stat-tool-work)
   - [Taxonomy Output](#taxonomy-output)
2. [STAT Tool Results](#stat-tool-results)
   - [Results Via NCBI](#results-via-ncbi)
   - [Results Via AWS](#results-via-aws)
   - [Results Via GCP](#results-via-gcp)
3. [Install the STAT Tool with NCBI Database on Your Local Computer](#install-the-stat-tool-with-ncbi-database-on-your-local-computer)
   - [How to Set Up the STAT Tool](#how-to-set-up-the-stat-tool)
   - [.DBSS (Smaller DB File)](#dbss-smaller-db-file)
   - [Querying the .dbs Larger DB File](#querying-the-dbs-larger-db-file)
   - [Taxonomy Rank](#taxonomy-rank)
   - [Reference Sequence Genome References](#reference-sequence-genome-references)
   - [How Can I Cite You?](#how-can-i-cite-you)
   - [Contact SRA](#contact-sra)
4. [Results](#results)
5. [Sample Search](#sample-search)
6. [Set Up STAT Tool on Your Local Computer](#set-up-stat-tool-on-your-local-computer)
   - [How to Use Two Pass Process with COVID Example](#how-to-use-two-pass-process-with-covid-example)
   - [Logging Out](#logging-out)
7. [Construction of k-mer Databases](#construction-of-the-k-mer-databases)
# Intro

## What is STAT?
The NCBI SRA Taxonomy Analysis Tool (STAT) identifies the taxonomic distribution of reads from next-generation sequencing runs. The tool maps individual sequencing reads to the taxonomic hierarchy and reports the taxonomic composition of reads within a sequencing run. When users submit sequence data to NCBI Submission Portal, they include BioSample type metadata that includes taxonomy metadata. The SRA submissions are run against the STAT tool to verify the submitted metadata and add the submission’s taxonomy to the NCBI Taxonomy Database.

## What is the NCBI Taxonomy Database?
The STAT tool uses the publicly available NCBI Taxonomy database containing over 100,000 taxa. The database is built from our entire sequence collection, which is terabytes of input sequences representing millions of unique k-mers.

## What is a k-mer?
A k-mer is a unique sequence of DNA that is 32 base pairs long and has its own taxonomic identification (Tax ID). When users submit sequences to the SRA Archive, each run is compared against the Taxonomy Database. When the submission matches k-mers in the database, the results are added to the submission’s metadata to verify the submission.

## How Does the STAT Tool Work?
The STAT tool maps sequencing reads to a taxonomic hierarchy using a two-step strategy based on exact query read matches to precomputed k-mer dictionary databases. The two-step process reduces computational load.

After a submission is uploaded via the SRA Submission Portal, STAT renders the input sequence into 32 bp k-mers and then matches values against a smaller database identifying taxa for deeper analysis. The Tax IDs identified in step 1 are used to select the densely sampled k-mers derived from those taxa. Then STAT completes a second pass to focus its resources on a densely populated database of potential k-mers, enabling a refined output.

See our paper [STAT: A fast, scalable, MinHash-based k-mer tool to assess Sequence Read Archive next-generation sequence submissions](https://pubmed.ncbi.nlm.nih.gov/34544477/) for the details of how it works, including segment sizes and k-mer selection.

### Taxonomy Output

| Output       | Description                                                        |
|--------------|--------------------------------------------------------------------|
| `tax_id`     | Integer ID of the taxonomy record                                  |
| `rank`       | The taxonomic rank                                                 |
| `name`       | Scientific name of the rank/organism                               |
| `total_count`| The total count of k-mer hits for the record and all its children   |
| `self_count` | The count of k-mer hits for the record itself                      |

# STAT Tool Results

## Results Via NCBI
1. From _NCBI Entrez Search_, click on a **Run**

    a. Optionally, from the _Run Browser_, enter **SRR Accession**.

2. Click the **Analysis** tab. The Taxonomy Analysis result displays.

## Results Via AWS
For information on searching AWS Taxonomy metadata, see Athena.

## Results Via GCP
For information on searching GCP Taxonomy metadata, see BigQuery.

# Install the STAT Tool with NCBI Database on Your Local Computer

## How to Set Up the STAT Tool
### Two Database Options
- **Smaller Database Option** (~101 GB): Requires less storage space and memory.
- **Larger Database Option** (~188 GB): Requires ample memory resources and multiple CPUs.

Follow the steps below for setting up the STAT tool.

### .DBSS (Smaller DB File)
Request a Taxonomy list by emailing [sra@ncbi.gov](mailto:sra@ncbi.gov). Save the Taxonomy list to your SRC directory.

To query the `.dbss` database, collect the following information:
- Path to the database
- Path to sequence data in fasta format
- Name of your output file

Run the `aligns_to` command to perform the query.

### Querying the .dbs Larger DB File
The `.dbs` file can be queried similarly to the `.dbss` database. Follow the same procedure as above for querying.

### Taxonomy Rank
To see the output in Taxonomy rank, run `hits_to_report.sh` from the appropriate directory.

### Reference Sequence Genome References
The NCBI RefSeq genomic database is supplemented with the viral genome set from nt and is used as the source for k-mer creation in both "coarse" and "fine" sets.

### How Can I Cite You?
The publication associated with this tool is available [here](https://pubmed.ncbi.nlm.nih.gov/34544477/).

### Contact SRA
For assistance, contact SRA staff at [sra@ncbi.nlm.nih.gov](mailto:sra@ncbi.nlm.nih.gov).

# Results
Results from the STAT tool are available via the NCBI website and cloud platforms like AWS and GCP.

# Sample Search
For more information on searching STAT results, refer to the BigQuery or Athena tables.

# Set Up STAT Tool on Your Local Computer

## How to Use Two Pass Process with COVID Example
STAT refers to a collection of tools for:
1. Building k-mer databases
2. Querying those databases
3. Reporting results of SRA submission pipelines


STAT refers to a collection of tools for
1.	building k-mer databases, 
2.	querying those databases, and 
3.	reporting results of our SRA submission pipeline using the former. 

## Logging Out
When you're ready to quit, type the command
```exit```

#### Construction of k-mer databases
Construction of k-mer databases is guided by the NCBI Taxonomy Database [[5](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-021-02490-0#ref-CR5)], specifically the four root Super Kingdoms: 

- Archaea (722 species, 1330 total nodes), 
- Bacteria (20,259 species, 29,835 total nodes), 
- Eukaryota (455,421 species, 638,336 total nodes), and 
- Viruses (4656 species, 7583 total nodes) [

From each (Super Kingdom) root, lineage paths traverse nodes where terminal nodes are those containing only child leaves. 

Input sequences (see below) have an assigned NCBI Taxonomy Id (TaxId) and represent leaves on these trees. These lineage relationships are represented in a two-column file: “parents”:

- (first column)  -  each node’s TaxId
- (second column) - reports its parent node TaxId

All sequences (see “Database input sequences”) attached to a particular TaxId are input to k-mer database generation using segment (“window”) sizes as described. 

For each input set of sequences assigned a TaxId, the output is a dictionary that contains the set of unique 32 bp k-mers derived as described (we designate this “db” file extension). 

Each dictionary is further transformed into a binary file that encodes every 32 bp k-mer as an 8-byte (64-bit) integer using 2 bits per base, followed by its TaxId represented in a 4-byte (32-bit) integer. Thus, each k-mer record is stored as one 12-byte pair (k-mer, TaxId) in a database file designated with “dbs” file extension, sorted by k-mer for binary search optimization.

Next, using the taxonomic node relationships (found in the “parents” file), starting from the leaves we recursively merge each binary (“dbs”) file representing a unique set of k-mers derived from a single TaxId to sibling(s), then parent nodes. Each sibling leaf is merged such that k-mers specific to a leaf remain as diagnostic of that TaxId, while those found in neighboring (sibling species) leaves are moved up (“merged”) to the common parent node TaxId (see Fig. [2](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-021-02490-0#Fig2)). 

This process results in a single merged database file (“tree_filter.dbs”) representing all k-mers assigned a TaxId.
While it is difficult to generalize, we note that when the process of merging is complete, approximately 20% of the Homo sapiens 32 bp k-mers remain as unique to human; that is, 80% were not diagnostic for the species and instead merged up the eukaryotic tree.

Database generation can be accomplished using any of the build_index* tools (see github), and each takes parameters for window size and k-mer size. The process of merging is accomplished using merge_db.
