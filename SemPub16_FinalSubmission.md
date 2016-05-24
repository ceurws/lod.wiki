# Final results submission

Participants are asked to run their tool on the Evaluation Dataset and to produce a LOD and a set of .CSV files, as output of the input queries.

The deadline for submitting the results is:

***MAY, 25th, 24.00 Hawaii Time***


The evaluation dataset for Task 2 is available at:

https://github.com/ceurws/lod/wiki/SemPub16_Task2#evalation-dataset-ed2

## How to submit

The submission can be done by sharing a folder (on Dropbox, Google Drive or any other space) with the chairs. Please send an email to all chairs to notify the final submission.

The folder must contain:

* the Linked Dataset produced by the tool on the evaluation dataset (as a file or as a URL, in Turtle or RDF/XML).
* the set of SPARQL queries that work on that LOD and correspond to the natural language queries provided as input
* a folder with a set of .CSV files corresponding to the output of these SPARQL queries on the evaluation dataset. **IMPORTANT**: the .CSV files will be used for the final evaluation.


We will use the following list of queries for the final evaluation:

https://github.com/angelobo/SemPubEvaluator/blob/master/data/SemPub2016/queries/Task2_queries_ED.csv

This configuration file is available in the GitHub repository of the evaluation tool.

**IMPORTANT**: Please follow the same numbering scheme used in the queries configuration file.

For instance:

| QueryID | Natural language description                                                                 | Name of the submitted CSV file|
|---------|----------------------------------------------------------------------------------------------|----------|
| Q1.1    | Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1006/paper2.pdf | Q1.1.csv |

For your convenience, the same data are provided in a format that can be used to generate automatically the expected .csv output for each query:

https://github.com/angelobo/SemPubEvaluator/blob/master/data/SemPub2016/queries/Task2_queries_ED_parameters.csv

This file can be downloaded from the GitHub repository of the evaluation tool as well.
