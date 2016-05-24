# Final results submission

Participants are required to run their tool on the Evaluation Dataset (for Task 2: https://github.com/ceurws/lod/wiki/SemPub16_Task2#evalation-dataset-ed2) and to produce a LOD and a set of .CSV files, as output of the queries.

The deadline for submitting the final results is:

***May 25, 2016*** Hawaii Time

## How to submit

Participants are asked to share a folder on Dropbox, Google Drive or any other space and to make it available to the challenge chairs. Please send an email to all chairs to notify the final submission.

The folder must contain:

- The Linked Dataset produced by their tool on the evaluation dataset, in Turtle or RDF/XML)
- A set of SPARQL queries that work on that LOD and correspond to the natural language queries provided as input
- The output of these SPARQL queries on the evaluation dataset (in CSV format). **IMPORTANT**: these files will be used for the final evaluation; please follow the rules described in the Evaluation Dataset page.


We will use the following list of queries for the:

https://github.com/angelobo/SemPubEvaluator/blob/master/data/SemPub2016/queries/Task2_queries_ED.csv

This configuration file is available in the GitHub repository of the evaluation tool.

**IMPORTANT**: Please follow the same numbering scheme for the submitted .CSV files, as used in the list of queries.

For instance:

| QueryID | Natural language description                                                                 | Name of the submitted CSV file|
|---------|----------------------------------------------------------------------------------------------|----------|
| Q1.1    | Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1006/paper2.pdf | Q1.1.csv |

For your convenience, the same data are provided in a format that can be used to generate automatically the expected .csv output for each query:

https://github.com/angelobo/SemPubEvaluator/blob/master/data/SemPub2016/queries/Task2_queries_ED_parameters.csv

This file can be downloaded from the GitHub repository of the evaluation tool as well.
