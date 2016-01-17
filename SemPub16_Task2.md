# Task 2

… of the [[Semantic Publishing Challenge 2016|SemPub2016]].

## Motivation

Several information about papers published in CEUR-WS.org is hidden within PDFs. Our goal is to extract some data and to make them available as LOD.

That information should describe the organization of the content of the paper and should provide a deeper understanding of the context in which it was written. In particular, the extracted information is expected to answer queries about the internal organization of sections, tables, figures and about the authors’ affiliations and research institutions, and fundings source. 

The queries participants are required to answer are shown below.

The task requires techniques for extracting data from PDF, sided by techniques for Named-entity Recognition and Natural Language Processing.

## Data Source

The input datasets consists of a set of PDF papers, taken from some of the workshops analysed in [[Task 1|SemPub15_Task1]].
The papers use different formats and different rules for bibliographic references, headers, affiliations and acknowledgements.

Datasets can be downloaded here:

### Training Dataset TD2

PDF papers available in CEUR-WS.org.  Individual description given here; list of URLs for convenient one-time download below.

-- TODO --

List of URLs for one-time download:

-- TODO --
   
### Expected output on Training Dataset

	
The --TODO-- ZIP file contains the expected output of all queries on all papers in the training dataset. 

The archive contains the full list of queries (in `QUERIES-LIST.csv`) and the output of each of them in a separate .csv file.

For each query there is an entry in `QUERIES-LIST.csv` indicating the identifier of the query and the natural language description. The output of that query is contained in the corresponding .csv file, as shown below:

| QueryID | Natural language description                                                                 | CSV output file|
|---------|----------------------------------------------------------------------------------------------|----------|
| Q1.1    | Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1518/paper1.pdf | Q1.1.csv |


### Evalation dataset ED2

The dataset ED2 will be releases a few days before the deadline.


## Queries

Participants are required to produce a dataset for answering the following queries.

* **Q2.1 (Affiliations in a paper)**: Identify the affiliations of the authors of the paper X.
* **Q2.2 (Countries in affiliations)**: Identify the countries of the affiliations of the authors in the paper X.
* **Q2.3 (Supplementary material)**: Identify the supplementary material(s) for the paper X.
* **Q2.4 (Sections)**: Identify the titles of the first-level sections of the paper X.
* **Q2.5 (Tables)**: Identify the captions of the tables in the paper X
* **Q2.6 (Figures)**: Identify the captions of the figures in the paper X.
* **Q2.7 (Funding agencies)**: Identify the funding agencies that funded the research presented in the paper X (or part of it).
* **Q2.8 (EU projects)**: Identify the EU project(s) that supported the research presented in the paper X (or part of it).

These queries have to be translated in SPARQL according to the [[challenge's general rules|SemPub16_GeneralRules]] and have to produce an output according to the [[detailed rules|SemPub16_QueriesTask2]].