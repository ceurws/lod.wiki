# Queries for [[Task 3|SemPub16_Task3]] of the [[Semantic Publishing Challenge|SemPub2016]]

More details and explanations will be gradually added to this page. Participants are invited to use the mailing list (https://groups.google.com/forum/#!forum/sempub2015) to comment, ask questions, and get in touch with chairs and other participants.

# General information and rules

* Participants are required to **translate the input queries into SPARQL queries** that can be executed against the produced LOD that contains the links between the different datasets. 
The query result output must conform with the rules described on this page.

* **Queries must produce a CSV output**, according to the rules detailed below.
The evaluation will be performed automatically by comparing this output (on the evaluation dataset) with the expected results.

* **The order of output records does not matter**.

# Queries

## Query Q3.1: Same person - Multiple URIs
**Query:** 
_Identify and interlink same entities 
that represent the same editor and/or author
but appear with different URIs within the CEUR dataset of Task 1_

**Expected output format (CSV):**
<pre>
CEUR-iri
&lt;IRI&gt;
&lt;IRI&gt;
[...]
</pre>

## Query Q3.2: Same conference - Multiple URIs
**Query:** 
_Identify and interlink same entities 
that represent the same conference
but appear with different URIs within the CEUR dataset of Task 1_

**Expected output format (CSV):**
<pre>
CEUR-iri
&lt;IRI&gt;
&lt;IRI&gt;
[...]
</pre>

## Query Q3.3: Same cited paper - Multiple URIs
**Query:** 
_Identify and interlink same entities 
that represent the same cited paper
but appear with different URIs within the CEUR dataset of Task 2_

**Expected output format (CSV):**
<pre>
CEUR-iri
&lt;IRI&gt;
&lt;IRI&gt;
[...]
</pre>

## Query Q3.4: Same people - Different URIs in CEUR-WS subsets
**Query:** 
_Identify and interlink same entities 
that represent the same editor and/or author
but appear with different URIs within the CEUR dataset of Task 1 and Task 2_

**Expected output format (CSV):**
<pre>
CEUR1-iri,CEUR2-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>


## Query Q3.5: Same workshops in the CEUR-WS and Colinda datasets
**Query:** 
_Identify and interlink same entities 
that represent the same workshop
but appear with different URIs within the CEUR dataset of Task 1 and Colinda dataset_

**Expected output format (CSV):**
<pre>
CEUR-iri,COLINDA-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>

## Query Q3.6: Same conferences in the CEUR-WS and Colinda datasets
**Query:** 
_Identify and interlink same entities 
that represent the same conference
but appear with different URIs within the CEUR dataset of Task 1 and Colinda dataset_

**Expected output format (CSV):**
<pre>
CEUR-iri,COLINDA-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>

## Query Q3.7: Same workshops in the CEUR-WS and DBLP datasets
**Query:** 
_Identify and interlink same entities 
that represent the same workshop
but appear with different URIs within the CEUR dataset of Task 1 and DBLP dataset_

**Expected output format (CSV):**
<pre>
CEUR-iri,DBLP-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>

## Query Q3.8: Same people in the CEUR-WS and DBLP datasets
**Query:** 
_Identify and interlink same entities 
that represent the same person
but appear with different URIs within the CEUR dataset of Task 1 and DBLP dataset_

**Expected output format (CSV):**
<pre>
CEUR-iri,DBLP-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>

## Query Q3.9: Same conferences in the CEUR-WS and Springer datasets
**Query:** 
_Identify and interlink same entities 
that represent the same conference
but appear with different URIs within the CEUR dataset of Task 1 and Springer dataset_

**Expected output format (CSV):**
<pre>
CEUR-iri,Springer-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>

## Query Q3.10: Cited papers in CEUR dataset presented at conferences of Springer dataset
**Query:** 
_Identify and interlink same entities 
that represent the same conference
but appear with different URIs within the CEUR dataset of Task 2 and Springer dataset_

**Expected output format (CSV):**
<pre>
CEUR-iri,Springer-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>