
		
# Queries for [[Task 1|SemPub17_Task1]] of the [[Semantic Publishing Challenge|SemPub2016]]

# Queries

## Query Q1.1: Subjects of a dataset in a paper
**Query:** _For each dataset D of FedBench in paper P, find the number of subjects X_

From the same table different values might be requested to be extracted during the evaluation but the dataset will remain the same.

		
Participants are also asked to extract 
		
**Expected output format (CSV):**
<pre>
dataset-iri, subject 
&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal
[...]
</pre>

### Examples in TD

Some examples of output are shown below, others can be found in the training dataset files.
DBpedia subset, 9.5
GeoNames, 7.48

**Query Q1.2:** _ Find all the results for LUBM and UOBM in paper X_


**Expected output format (CSV):**
<pre>
dataset-iri, subject 
&lt;IRI&gt;,rdfs:Literal
[...]
</pre>