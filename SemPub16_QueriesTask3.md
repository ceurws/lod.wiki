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

### Example

Find all URIs assigned to _Ruben Verborgh_ within CEUR-WS dataset of Task 1

<pre>
CEUR-iri
&lt;http://ceur-ws.org/Vol-1488/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1486/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1481/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1472/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1359/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1435/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1362/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1361/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1282/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1280/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1279/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1272/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1268/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1184/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1165/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1056/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1045/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1035/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-1034/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-997/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-996/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-914/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-904/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-779/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-700/#RubeniVerborgh&gt;
&lt;http://ceur-ws.org/Vol-667/#RubeniVerborgh&gt;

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

### Example
Find all URIs assigned to the paper _Linked Data - The Story So Far_ when being cited by other papers.

<pre>
&lt;http://ceur-ws.org/citation/Vol-665-NikolovEtAl_COLD2010_0&gt;
&lt;http://ceur-ws.org/citation/Vol-665-BizerEtAl_COLD2010_1&gt;
&lt;http://ceur-ws.org/citation/Vol-665-IseleEtAl_COLD2010_2&gt;
&lt;http://ceur-ws.org/citation/Vol-665-UmbrichEtAl_COLD2010_7&gt;
&lt;http://ceur-ws.org/citation/Vol-778-pospaper3_0&gt;
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper01_1&gt;
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper05_2&gt;
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper07_2&gt;
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper09_2&gt;
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper11_4&gt;
&lt;http://ceur-ws.org/citation/Vol-903-paper-03_3&gt;
&lt;http://ceur-ws.org/citation/Vol-1116-paper7_1&gt;
&lt;http://ceur-ws.org/citation/Vol-1184-ldow2014_paper_02_1&gt;
&lt;http://ceur-ws.org/citation/Vol-1184-ldow2014_paper_04_1&gt;
&lt;http://ceur-ws.org/citation/Vol-1184-ldow2014_paper_11_3&gt;
&lt;http://ceur-ws.org/citation/Vol-1184-ldow2014_paper_12_1&gt;
&lt;http://ceur-ws.org/citation/Vol-1215-paper-06_1&gt;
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

### Example
Interlink URIs assigned for Olaf Hartig at CEUR Task 1 dataset with the URIs assigned to the same person at CEUR Task 2 dataset

<pre>
&lt;http://ceur-ws.org/Vol-401/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-449/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-526/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-538/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-576/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-665/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-782/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-813/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-905/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-937/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-1034/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-1259/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-1264/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-1272/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-1378/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
&lt;http://ceur-ws.org/Vol-1426/#OlafiHartig&gt;,&lt;http://ceur-ws.org/author/Olaf-Hartig&gt;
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

### Example
Interlink Workshop on Consuming Linked Data 2010 URI with the one from Colinda dataset

<pre>
&lt;http://ceur-ws.org/Vol-665/&gt;,&lt;http://colinda.org/resource/conference/COLD/2010&gt;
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

### Example
Interlink Workshop on Consuming Linked Data 2010 URI with the one from DbLP dataset

<pre>
&lt;http://ceur-ws.org/Vol-665/&gt;,&lt;http://dblp.l3s.de/d2r/resource/publications/conf/semweb/2010cold&gt;
</pre>

## Query Q3.8: Same people in the CEUR-WS and DBLP datasets
**Query:** 
_Identify and interlink same entities 
that represent the same person
but appear with different URIs within the CEUR dataset of Task 1 and DBLP dataset_

### Example
Interlink all URIs assigned to _Anastasia Dimou_ in CEUR dataset of Task 1 with the URI for the same entity in DBLP dataset.

<pre>
&lt;http://ceur-ws.org/Vol-717/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-840/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1035/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1184/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1254/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1262/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1279/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1280/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1435/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1472/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
&lt;http://ceur-ws.org/Vol-1486/#AnastasiaiDimou&gt;,&lt;http://dblp.l3s.de/d2r/resource/authors/Anastasia_Dimou&gt;
</pre>

**Expected output format (CSV):**
<pre>
CEUR-iri,DBLP-iri
&lt;IRI&gt;,&lt;IRI&gt;
&lt;IRI&gt;,&lt;IRI&gt;
[...]
</pre>

## Query Q3.9: Cited papers in CEUR dataset presented at conferences of Springer dataset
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

### Example
Interlink papers cited by _http://ceur-ws.org/Vol-813/#ldow2011-paper05_ and the URI of the conference it was published and whose proceedings are published by Springer.

<pre>
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper05_3&gt;,&lt;http://lod.springer.com/data/conference/edbt1994&gt;
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper05_11&gt;,&lt;http://lod.springer.com/data/conference/semweb2009&gt;
&lt;http://ceur-ws.org/citation/Vol-813-ldow2011-paper05_15&gt;,&lt;http://lod.springer.com/data/conference/semweb2010&gt;
</pre>