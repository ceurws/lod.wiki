
		
# Queries for [[Task 1|SemPub17_Task1]] of the [[Semantic Publishing Challenge|SemPub2016]]

# Queries

## Query Q1.1: Subjects of a dataset in a paper
**Query:** _For each dataset D of FedBench in paper P, find the number of subjects X_
E.g.  For each dataset D of FedBench ran in paper http://ceur-ws.org/Vol-782/GoerlitzAndStaab_COLD2011.pdf, find the number of triples T.

####NOTE: From the same table different values might be requested to be extracted during the evaluation but the dataset will remain the same.

		
Participants are also asked to extract 
		
**Expected output format (CSV):**
<pre>
paper-iri, dataset, subjects 
&lt;IRI&gt;,rdfs:Literal;,xsd:float
&lt;IRI&gt;,rdfs:Literal;,xsd:float
[...]
</pre>

### Examples in TD

Some examples of output are shown below, others can be found in the training dataset files.
<http://ceur-ws.org/Vol-782/GoerlitzAndStaab_COLD2011.pdf>, "DBpedia subset", "9.5"^^xsd:float.

## Query Q1.2: Results for certain systems
**Query Q1.2:** _Find all the results for LUBM and UOBM in paper X_


**Expected output format (CSV):**
<pre>
dataset-iri, subject 
&lt;IRI&gt;,rdfs:Literal
[...]
</pre>