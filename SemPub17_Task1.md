# Task 1

… of the [[Semantic Publishing Challenge 2017|SemPub2017]].

## Motivation

Participants are required to extract information from the tables of the papers (in PDF). Extracting content from tables is a difficult task, which has been tackled by different researchers in the past. Our focus is on tables in scientific papers and solutions for re-publishing structured data as LOD. Tables will be collected from CEUR-WS.org publications and participants will be required to identify their structure and content. The task then will require PDF mining and data processing techniques.

## Data Source



Datasets can be downloaded here:

### Training Dataset TD1
* http://ceur-ws.org/Vol-1760/paper1.pdf 


List of URLs for one-time download:

	http://ceur-ws.org/Vol-1006/paper2.pdf 
	
   
### Expected output on TD1
	
The following ZIP file contains the expected output of all queries on all papers in the training dataset: [sempub17-TD1.zip](http://diiorio.nws.cs.unibo.it/spchallenge/2017/sempub17-TD1.zip)

The archive contains the full list of queries (in `QUERIES-LIST.csv`) and the output of each of them in a separate .csv file.

For each query there is an entry in `QUERIES-LIST.csv` indicating the identifier of the query and the natural language description. The output of that query is contained in the corresponding .csv file, as shown below:

| QueryID | Natural language description                                                                 | CSV output file|
|---------|----------------------------------------------------------------------------------------------|----------|
| Q1.1    | For each dataset D of FedBench in paper P, find the number of subjects X: X=subjects, P=http://ceur-ws.org/Vol-782/GoerlitzAndStaab_COLD2011.pdf| Q1.1.csv |


### Evalation dataset ED1

The final evaluation will be performed by using [SemPubEvaluator](https://github.com/angelobo/SemPubEvaluator) on a set of papers to be disclosed a few days before the deadline.

## Queries

Participants are required to produce a dataset for answering the following queries.

* **Q1.1 (Subjects of a dataset in a paper)**: For each dataset D of FedBench in paper P, find the number of subjects X.


These queries have to be translated in SPARQL according to the [[challenge's general rules|SemPub17_GeneralRules]] and have to produce an output according to the [[detailed rules|SemPub17_QueriesTask1]].