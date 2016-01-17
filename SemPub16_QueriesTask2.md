
		
# Queries for [[Task 2|SemPub16_Task2]] of the [[Semantic Publishing Challenge|SemPub2016]]

More details and explanations will be gradually added to this page. Participants are invited to use the mailing list (https://groups.google.com/forum/#!forum/sempub2016) to comment, to ask questions, and to get in touch with chairs and other participants.

# General information and rules

Participants are required to translate the input queries into SPARQL queries that can be executed against the produced LOD. The dataset can use any vocabulary but the query result output must conform with the rules described on this page.

Some preliminary information and general rules:

* **queries must produce a CSV output, according to the rules detailed below**. The evaluation will be performed automatically by comparing this output (on the evaluation dataset) with the expected results.
* IRIs of workshop volumes and papers must follow the following naming convention:

| type of resource | URI example                         |
|------------------|-------------------------------------|
| workshop volume  | http://ceur-ws.org/Vol-1010/        |
| paper            | http://ceur-ws.org/Vol-1099/#paper3 |

Papers have fragment IDs like <code>paper3</code> in the most recently published workshop proceedings.  When processing older workshop proceedings, please derive such IDs from the filenames of the papers, by removing the PDF extension (e.g. <code>paper3.pdf</code> → <code>paper3</code> or <code>ldow2011-paper12.pdf</code> → <code>ldow2011-paper12</code> ).

* IRIs of other resources (e.g. affilitations, funding agencies) must also be within the http://ceur-ws.org/ namespace, but in a path separate from http://ceur-ws.org/Vol-NNN/ for any number NNN.
* the structure of the IRI used in the examples is not normative and does not provide any indication. **Participants are free to use their own IRI structure and their own organization of classes and instances**
* **All data relevant for the queries and available in the input dataset must be extracted and produced as output.** Though the evaluation mechanisms will be implemented so as to take minor differences into account and to normalize them, participants are asked to extract as much as information as possible. Further details are given below for each query.
* Since most of the queries take as input a paper (usually denoted as X), participants are required to use an unambiguous way of identifying input papers. To avoid errors, papers are identified by the _URL of the PDF file_, as available in http://ceur-ws-org.
* **The order of output records does not matter**.

We do not provide further explanations for queries whose output looks clear. If they are not or there is any other issue, please feel free to ask on the mailing list.

# Expected output on Training Dataset

--TODO--
		
The attached ZIP file contains the expected output of all eight queries on all papers in the training dataset. 

The archive contains the full list of queries (in `QUERIES-LIST.csv`) and the output of each of them in a separate .csv file.

For each query there is an entry in `QUERIES-LIST.csv` indicating the identifier of the query and the natural language description. The output of that query is contained in the corresponding .csv file. 

An example follows:

| QueryID | Natural language description                                                                 | CSV output file|
|---------|----------------------------------------------------------------------------------------------|----------|
| Q1.1    | Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1518/paper1.pdf | Q1.1.csv |


# Queries

## Query Q2.1: Affiliations in a paper
**Query:** _Identify the affiliations of the authors of the paper X_

The correct identification of the affiliations is tricky and would require to model complex organizations, sub-organizations and units. A simplified approach is adopted for this task: participants are required to extract one single string for each affiliation _as it appears in the header of the paper_ excluding data about the location (address, city, state).

		
Participants are also asked to extract the fullname of each author, without any further processing: author names must be extracted as they appear in the header. No normalizion on middlenames and initials is required.

During the evaluation process, these values will be normalized in lowercase and spaces and punctuations will be stripped.

Further notes:
* If the affiliation is composed of multiple parts (for instance, it indicates a Department of a University) all these parts must be included in the same affiliation. 
* If the affiliation is described in multiple lines, all these lines must be included apart from data about the location (according to the general rule above). Multiple lines can be collapsed in a single one, since newlines and punctuations will be stripped during the evaluation.	
* In case of multiple affiliations for the same author, the query must return one line for each affiliation.
* In case of multiple authors with the same affiliation, the query must return one line for each author.
		
**Expected output format (CSV):**
<pre>
affiliation-iri, affiliation-fullname, author-iri, author-fullname
&lt;IRI&gt;,rdfs:Literal,&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal,&lt;IRI&gt;,rdfs:Literal
[...]
</pre>


### Examples in TD

Some examples of output are shown below, others can be found in the training dataset file.


**Query Q1.1:** _Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1518/paper1.pdf_

<pre>
affiliation-iri, affiliation-fullname, author-iri, author-fullname
&lt;http://ceur-ws.org/affiliation/escuela-superior-politecnica-del-litoral&gt;, &quot;Escuela Superior Polit&eacute;cnica del Litoral&quot;, &lt;http://ceur-ws.org/author/xavier-ochoa&gt;, &quot;Xavier Ochoa&quot;
</pre>


## Query Q2.2: Countries in affiliations
**Query:** _Identify the countries of the affiliations of the authors in the paper X_

Participants are required to extract data about affiliations and to identify the country where each research institution is located.

During the evaluation process, the name of the countries will be normalized in lowercase. 
		
Further notes:
* the country names must be in English
* if the country is not explicitely mentioned in the affiliation, it should be derived from external sources
* the article 'the' in the country name is not relevant (for instance, 'The Netherlands' is considered equal to 'Netherlands')
* some acronyms are normalized: for instance 'UK', 'U.K.' and 'United Kingdom' are considered equivalent; 'USA', 'U.S.A.' are equivalent to 'United Stated of America'	

**Expected output format (CSV):**
<pre>
country-iri, country-fullname
&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal
[...]
</pre>


### Examples in TD

Some examples of output are shown below, others can be found in the training dataset file.


**Query Q2.3:** _Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1518/paper3.pdf_

<pre>
country-iri, country-fullname
&lt;http://ceur-ws.org/country/germany&gt;, &quot;Germany&quot;
&lt;http://ceur-ws.org/country/the-netherlands&gt;, &quot;The Netherlands&quot;
</pre>


**Query Q2.17:** _Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1500/paper1.pdf_

<pre>
country-iri, country-fullname
&lt;http://ceur-ws.org/country/canada&gt;, &quot;Canada&quot;
</pre>


**Query Q2.20:** _Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1500/paper4.pdf_

<pre>
country-iri, country-fullname
&lt;http://ceur-ws.org/country/canada&gt;, &quot;Canada&quot;
&lt;http://ceur-ws.org/country/united-kingdom&gt;, &quot;United Kingdom&quot;
</pre>



## Query Q2.3: Supplementary material
**Query:** _Identify the supplementary material(s) for the paper X_

Some scientific papers are equipped with supplementary material, that integrates the content of the paper. This material is linked in the fulltext of the paper (or in footnotes or in appendices) and includes: experimental data, more detailed report on evaluation, experimental datasets, further documentation and prototypes source code.
		
Participants are required to identify these links in the paper and to extract the URL to access the supplementary material.
		
The following data are not required to be extracted and included in the output:
* technical reports and extended versions of the papers
* external datasets which are mentioned in a paper but exist independenly from that paper. Datasets should be only considered if they are explicitly mentioned as supplementary material
* existing software, libraries, APIs and technologies used to develop a system
		
For the sake of simplicify, the web site of the system (or model, ontology, prototype, etc.) presented in a paper is considered as supplementary material for the purposes of this task.
		

**Expected output format (CSV):**
<pre>
material-url
&lt;IRI&gt;
&lt;IRI&gt;
[...]
</pre>

### Examples in TD

Some examples of output are shown below, others can be found in the training dataset file.


**Query 3.14:** _Identify the supplementary material(s) for the paper http://ceur-ws.org/Vol-1521/paper5.pdf_

Warning: file_get_contents(../csv/3.14.csv): failed to open stream: No such file or directory in /Users/Angelo/Documents/Conferences & Workshops/ESWC16 SemPubChallenge/scripts/go-wiki.php on line 14

<pre>
</pre>


**Query 3.15:** _Identify the supplementary material(s) for the paper http://ceur-ws.org/Vol-1521/paper6.pdf_

Warning: file_get_contents(../csv/3.15.csv): failed to open stream: No such file or directory in /Users/Angelo/Documents/Conferences & Workshops/ESWC16 SemPubChallenge/scripts/go-wiki.php on line 14

<pre>
</pre>


**Query 3.26:** _Identify the supplementary material(s) for the paper https://trac.cs.upb.de/mechatronicuml/wiki/PaperModevva2015_

Warning: file_get_contents(../csv/3.26.csv): failed to open stream: No such file or directory in /Users/Angelo/Documents/Conferences & Workshops/ESWC16 SemPubChallenge/scripts/go-wiki.php on line 14

<pre>
</pre>


		
## Query Q2.4: Sections
**Query:** _Identify the titles of the first-level sections of the paper X._

**Expected output format (CSV):**
<pre>
section-iri, section-number, section-title
&lt;IRI&gt;,xsd:integer, rdfs:Literal
&lt;IRI&gt;,xsd:integer,rdfs:Literal
[...]
</pre>


### Example in TD

-- TODO --


## Query Q2.5: Tables
**Query:** _Identify the captions of the tables in the paper X_

-- TODO -- 

**Expected output format (CSV):**
<pre>
table-iri, table-number, table-caption
&lt;IRI&gt;,xsd:integer,rdfs:Literal
&lt;IRI&gt;,xsd:integer,rdfs:Literal
[...]
</pre>

### Example in TD

-- TODO --



## Query Q2.6: Figures
**Query:** _Identify the captions of the figures in the paper X_

-- TODO -- 

**Expected output format (CSV):**
<pre>
figure-iri, figure-number, figure-caption
&lt;IRI&gt;,xsd:integer,rdfs:Literal
&lt;IRI&gt;,xsd:integer,rdfs:Literal
[...]
</pre>

### Example in TD

-- TODO --


## Query Q2.7: Funding agencies

**Query:** _Identify the funding agencies that funded the research presented in the paper X (or part of it)._

The analysis is restricted to agencies explicitly mentioned in the paper. During the evaluation process, queries that do not meet this requirement will not be used.

Funding agencies must be represented as resources in the produced dataset identified by the <tt>resource-iri</tt> value.

The name of the agency must be copied directly from the paper, without looking for other information in external data sources. Punctuation, spaces, prepositions and articles in these values will be normalized during the evaluation process.

Note: in case of papers whose research is supported by a EU project, it is not required to include the EU Commission among the funding agencies. That is covered by query Q2.8.


**Expected output format (CSV):**
<pre>
funding-agency-iri, funding-agency-name, funding-agency-acronym  
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal
[...] 
</pre>


### Examples in TD

-- TODO --




## Query Q2.8: EU projects

**Query:** _Identify the EU project(s) that supported the research presented in the paper X (or part of it)._

The analysis is restricted to projects explicitly mentioned in the paper. During the evaluation process, queries that do not meet this requirement will not be used.

Projects must be represented as resources in the produced dataset identified by the <tt>resource-iri</tt> value.

The name of the projects must be copied directly from the paper, without looking for other information in external data sources. Punctuation, spaces, prepositions and articles in these values will be normalized during the evaluation process.

**Expected output format (CSV):**
<pre>
project-iri, project-name 
&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal
[...] 
</pre>


### Example in TD

-- TODO --
