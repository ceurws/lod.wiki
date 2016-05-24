# Final results submission

Participants are asked to run their tool on the Evaluation Dataset and to produce a LOD and a set of .CSV files, as output of the input queries.

The deadline for submitting the results is:

***MAY, 25th, 24.00 Hawaii Time***

## How to submit

The submission can be done by sharing a folder (on Dropbox, Google Drive or any other space) with the chairs. Please send an email to all chairs to notify the final submission.

The folder must contain:

* The Linked Dataset produced by the tool on the evaluation dataset (as a file or as a URL, in Turtle or RDF/XML).
* the et of SPARQL queries that work on that LOD and correspond to the natural language queries provided as input
* the output of these SPARQL queries on the evaluation dataset, in CSV format. **IMPORTANTE**: these files will be used for the final evaluation; please follow the same numbering scheme used in the queries configuration file.

For instance:

| QueryID | Natural language description                                                                 | Name of the submitted CSV file|
|---------|----------------------------------------------------------------------------------------------|----------|
| Q1.1    | Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1006/paper2.pdf | Q1.1.csv |

For your convenience, the same data are provided in a format that can be used to generate automatically the expected .csv output for each query:

https://github.com/angelobo/SemPubEvaluator/blob/master/data/SemPub2016/queries/Task2_queries_ED_parameters.csv

This file can be downloaded from the GitHub repository of the evaluation tool as well.


  