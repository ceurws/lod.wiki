# Queries for [[Task 2|SemPub15_Task2]] of the [[Semantic Publishing Challenge|SemPub2015]]

More details and explanations will be gradually added to this page. Participants are invited to use the mailing list (https://groups.google.com/forum/#!forum/sempub2015) to comment, to ask questions, and to get in touch with chairs and other participants.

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

# Queries

## Query Q2.1: Affiliations in a paper
**Query:** _Identify the affiliations of the authors of the paper X_

The correct identification of the affiliations is tricky and would require to model complex organizations, sub-organizations and units. A simplified approach is adopted for this task: participants are required to extract one single string for each affiliation _as it appears in the header of the paper_ excluding data about the location (address, city, state).

Participants are also asked to extract the fullname of each author, without any further processing: author names must be extracted as they appear in the header. 

During the evaluation process, these values will be normalized in lowercase and spaces and punctuations will be stripped.

**Expected output format (CSV):**
<pre>
resource-iri, affiliation-fullname, author-iri, author-fullname
&lt;IRI&gt;,rdfs:Literal,&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal,&lt;IRI&gt;,rdfs:Literal
[...]
</pre>



### Example in TD


**Query:** _Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1215/paper-01.pdf_

_CSV output:_
<pre>
resource-iri, affiliation-fullname, author-iri, author-fullname
&lt;http://ceur-ws.org/affiliation/hasso-plattner-institute&gt;,"Hasso Plattner Institute, University of Potsdam",&lt;http://ceur-ws.org/people/magnus-knuth&gt;,"Magnus Knuth"
&lt;http://ceur-ws.org/affiliation/aksw-university-leipzig;,"AKSW, University of Leipzig",&lt;http://ceur-ws.org/people/dimitris-kontokostas&gt;,"Dimitris Kontokostas"
&lt;http://ceur-ws.org/affiliation/hasso-plattner-institute&gt;,"Hasso Plattner Institute, University of Potsdam",&lt;http://ceur-ws.org/people/harald-sack&gt;,"Harald Sack"
</pre>


In case of multiple affiliations for the same author, the query must return one line for each affiliation.

**Query:** _Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1302/invited.pdf_

_CSV output:_
<pre>
resource-iri, affiliation-fullname, author-iri, author-fullname
&lt;http://ceur-ws.org/affiliation/semantic-technology-laboratory&gt;,"Semantic Technology Laboratory of the National Research Council (CNR)",&lt;http://ceur-ws.org/people/valentina-presutti&gt;,"Valentina Presutti"
&lt;http://ceur-ws.org/affiliation/university-paris-13&gt;,"University Paris 13 - CNRS",&lt;http://ceur-ws.org/people/valentina-presutti&gt;,"Valentina Presutti"
</pre>



In case of multiple authors with the same affiliation, the query must return one line for each author.

**Query:** _Identify the affiliations of the authors of the paper http://ceur-ws.org/Vol-1302/paper2.pdf_

_CSV output:_
<pre>
resource-iri, affiliation-fullname, author-iri, author-fullname
&lt;http://ceur-ws.org/affiliation/irisa-umr6074-universite&gt;,"Université de Bretagne-Sud",&lt;http://ceur-ws.org/people/sami-ghadfi&gt;,"Sami Ghadfi"
&lt;http://ceur-ws.org/affiliation/irisa-umr6074-universite&gt;,"Université de Bretagne-Sud",&lt;http://ceur-ws.org/people/nicolas-bechet&gt;,"Nicolas Béchet"
&lt;http://ceur-ws.org/affiliation/irisa-umr6074-universite&gt;,"Université de Bretagne-Sud",&lt;http://ceur-ws.org/people/giuseppe-berio&gt;,"Giuseppe Berio"
</pre>



## Query Q2.2: Papers from a country
**Query:** _Identify the papers presented at the workshop X and written by researchers affiliated to an organization located in the country Y_

Participants are required to extract data about affiliations and to identify the country where each research institution is located.

The analysis is restricted to countries explicitly mentioned in the affiliation. During the evaluation process, queries that do not meet this requirement will not be used.


**Expected output format (CSV):**
<pre>
paper-iri, title
&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal
[...]
</pre>


### Example in TD

**Query:** _Identify the papers presented at the workshop http://ceur-ws.org/Vol-315/ and written by researchers affiliated to an organization located in Germany_

_CSV output:_
<pre>
paper-iri, title
&lt;http://ceur-ws.org/Vol-315/#paper8&gt;,"Knowledge Representation for the Distributed, Social Semantic Web Named Graphs, Graph Roles and Views in NRL"
&lt;http://ceur-ws.org/Vol-315/#paper5&gt;,"Modules in Transition Conservativity Composition, and Colimits"
</pre>




## Query Q2.3: Cited Works
**Query:** _Identify all works cited by the paper X_

Participants are required to extract the title and, if available, the DOI of each work cited by the input paper. 

For the sake of simplicity, participants are not required to distinguish papers, technical reports, recommendations, standards, books, websites, etc. All bibliographic references must be extracted. 


**Expected output format (CSV):**
<pre>
resource-iri, doi, title
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal
[...]
</pre>

### Example in TD

**Query:** _Identify all works cited by the paper http://ceur-ws.org/Vol-1302/paper7.pdf_

_CSV output:_
<pre>
resource-iri, doi, title
&lt;http://ceur-ws.org/cited-work/need-for-an-embodied&gt;,,"Need for an embodied energy measurement protocol for buildings: A review paper."
&lt;http://ceur-ws.org/cited-work/identification-of-parameters-for&gt;,,"Identification of parameters for embodied energy measurement: A literature review."
&lt;http://ceur-ws.org/cited-work/a-geo-ontology-design-pattern&gt;,,"A geo-ontology design pattern for semantic trajectories."
&lt;http://ceur-ws.org/cited-work/thoughts-on-the-complex-relation&gt;,,"Thoughts on the complex relation between linked data, semantic annotations, and ontologies."
&lt;http://ceur-ws.org/cited-work/cheap-boolean-role&gt;,,"Cheap boolean role constructors for description logics."
</pre>



## Query Q2.4: Recent Cited Works
**Query:** _Identify all works cited by the paper X and published after the year Y._

**Expected output format (CSV):**
<pre>
resource-iri, doi, title, publication-year
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal,rdfs:Literal
[...]
</pre>


### Example in TD

**Query:** _Identify all papers cited by the paper http://ceur-ws.org/Vol-1302/paper7.pdf and published after the year 2012_

_CSV output:_
<pre>
resource-iri, doi, title, publication-year
&lt;http://ceur-ws.org/cited-work/a-geo-ontology-design-pattern&gt;,,"A geo-ontology design pattern for semantic trajectories.","2013"^^xsd:integer
&lt;http://ceur-ws.org/cited-work/thoughts-on-the-complex-relation&gt;,,"Thoughts on the complex relation between linked data, semantic annotations, and ontologies.","2013"^^xsd:integer
</pre>

Note that the papers published in the year 2012 (given as input) are not included.



## Query Q2.5: Cited Journal Papers 
**Query:** _Identify all journal papers cited by the paper X_

Participants are required to extract the title and, if available, the DOI of each journal paper cited by the input one. The title of the journal is required as well. 

**Expected output format (CSV):**
<pre>
resource-iri, doi, paper-title, journal-title
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal,rdfs:Literal
[...]
</pre>


### Example in TD

**Query:** _Identify all journal papers cited by the paper http://ceur-ws.org/Vol-1302/paper7.pdf_

_CSV output:_
<pre>
resource-iri, doi, paper-title, journal-title
&lt;http://ceur-ws.org/cited-work/need-for-an-embodied&gt;,,"Need for an embodied energy measurement protocol for buildings: A review paper.","Renewable and Sustainable Energy Reviews"
&lt;http://ceur-ws.org/cited-work/identification-of-parameters-for&gt;,,"Identification of parameters for embodied energy measurement: A literature review.","Energy and Buildings"
&lt;http://ceur-ws.org/cited-work/a-geo-ontology-design-pattern&gt;,,"A geo-ontology design pattern for semantic trajectories.","Spatial Information Theory"
</pre>


## Query Q2.6: Research grants

**Query:** _Identify the grants that supported the research presented in the paper X (or part of it)._

The analysis is restricted to grants whose number or identifier is explicitly mentioned in the paper. During the evaluation process, queries that do not meet this requirement will not be used.

Grants must be represented as resources in the produced dataset identified by the <tt>resource-iri</tt> value.

The identifier and, if available, the name of the grant must be copied directly from the paper, without looking for other information in external data sources. Punctuation, spaces, prepositions and articles in these values will be normalized during the evaluation process.
 

**Expected output format (CSV):**
<pre>
resource-iri, grant-identifier, grant-name 
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal,rdfs:Literal
[...] 
</pre>


### Example in TD

**Query:** _Identify the grants that supported the research presented in the paper http://ceur-ws.org/Vol-315/paper1.pdf (or part of it)_

_CSV output:_
<pre>
resource-iri, grant-identifier, grant-name
&lt;http://ceur-ws.org/grant/N00014-7-1-0150&gt;,"N00014-7-1-0150",
</pre>


**Query:** _Identify the grants that supported the research presented in the paper http://ceur-ws.org/Vol-1302/paper5.pdf (or part of it)_

_CSV output:_
<pre>
resource-iri, grant-identifier, grant-name
&lt;http://ceur-ws.org/grant/1017225&gt;,"1017225","III: Small: TROn - Tractable Reasoning with Ontologies."
</pre>





## Query Q2.7: Funding agencies

**Query:** _Identify the funding agencies that funded the research presented in the paper X (or part of it)._

The analysis is restricted to agencies explicitly mentioned in the paper. During the evaluation process, queries that do not meet this requirement will not be used.

Funding agencies must be represented as resources in the produced dataset identified by the <tt>resource-iri</tt> value.

The name of the agency must be copied directly from the paper, without looking for other information in external data sources. Punctuation, spaces, prepositions and articles in these values will be normalized during the evaluation process.

Note: in case of papers whose research is supported by a EU project, it is not required to include the EU Commission among the funding agencies. That is covered by query Q2.8.


**Expected output format (CSV):**
<pre>
funding-agency-iri, funding-agency-name 
&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal
[...] 
</pre>


### Examples in TD

**Query:** _Identify the funding agencies that funded the research presented in the paper http://ceur-ws.org/Vol-1123/paper5.pdf (or part of it)._

_CSV output:_
<pre>
funding-agency-iri, funding-agency-name 
&lt;http://ceur-ws.org/agency/royal-netherlands-academy-of-arts&gt;,"Royal Netherlands Academy of Arts and Sciences"
</pre>


**Query:** _Identify the funding agencies that funded the research presented in the paper http://ceur-ws.org/Vol-1155/paper-04.pdf (or part of it)._

_CSV output:_
<pre>
funding-agency-iri, funding-agency-name 
&lt;http://ceur-ws.org/agency/royal-netherlands-academy-of-arts&gt;,"Federal Ministry of Education and Research, Germany (BMBF)"
</pre>

The following output would be considered correct as well:
_CSV output:_
<pre>
funding-agency-iri, funding-agency-name 
&lt;http://ceur-ws.org/agency/federal-ministry-of-education-and-research&gt;,"Federal Ministry of Education and Research"
</pre>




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


### Examples in TD

**Query:** _Identify the EU project(s) that supported the research presented in the paper http://ceur-ws.org/Vol-1123/paper4.pdf (or part of it)._

_CSV output:_
<pre>
project-iri, project-name 
&lt;http://ceur-ws.org/project/smartagrifood&gt;,"SmartAgriFood"
&lt;http://ceur-ws.org/project/fispace&gt;,"FISpace"
</pre>



**Query:** _Identify the EU projects that supported the research presented in the paper http://ceur-ws.org/Vol-1123/paper5.pdf (or part of it)._

_CSV output:_
<pre>
project-iri, project-name 
&lt;http://ceur-ws.org/project/newsreader&gt;,"NewsReader"
</pre>

The following output would will be considered correct as well:

_CSV output:_
<pre>
project-iri, project-name 
&lt;http://ceur-ws.org/project/newsreader&gt;,"NewsReader (316404)"
</pre>




## Query Q2.9: Related ontologies

**Query:** _Identify the ontologies mentioned in the abstract of the paper X._

The analysis is restricted to ontologies explicitly mentioned in the abstract of the paper. During the evaluation process, queries that do not meet this requirement will not be used.

Ontologies must be represented as resources in the produced dataset identified by the <tt>resource-iri</tt> value.

The name of the ontology must be copied directly from the abstract, without looking for other information in external data sources. Punctuation, spaces, prepositions and articles in these values will be normalized during the evaluation process.

**Expected output format (CSV):**
<pre>
ontology-iri, ontology-name 
&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal
[...] 
</pre>


### Examples in TD

**Query:** _Identify the ontologies mentioned in the abstract of the paper http://ceur-ws.org/Vol-571/paper4.pdf_

_CSV output:_
<pre>
resource-iri, ontology-name
&lt;http://ceur-ws.org/ontology/hydrontology&gt;,"hydrOntology"
</pre>



**Query:** _Identify the ontologies mentioned in the abstract of the paper http://ceur-ws.org/Vol-315/paper6.pdf_

_CSV output:_
<pre>
resource-iri, ontology-name
&lt;http://ceur-ws.org/ontology/snomed-ct&gt;,"SNOMED-CT"
&lt;http://ceur-ws.org/ontology/nci&gt;,"NCI"
&lt;http://ceur-ws.org/ontology/sweet-jpl&gt;,"SWEET-JPL"
&lt;http://ceur-ws.org/ontology/galen &gt;,"GALEN"
</pre>

Note also that finding the URIs of the ontologies (for instance, http://purl.bioontology.org/ontology/SNOMEDCT) is not required for this task. Interlinking and alignment issues are covered by Task 3.




## Query Q2.10: New ontologies

**Query:** _Identify the ontologies introduced in the paper X (according to the abstract)_

The analysis is restricted to the abstract of the paper. During the evaluation process, queries that do not meet this requirement will not be used.

The queries must not return those ontologies that are mentioned in the abstract but not presented in the paper. 

Ontologies must be represented as resources in the produced dataset identified by the <tt>resource-iri</tt> value.

The name of the ontology must be copied directly from the abstract, without looking for other information in external data sources. Punctuation, spaces, prepositions and articles in these values will be normalized during the evaluation process.

**Expected output format (CSV):**
<pre>
ontology-iri, ontology-name 
&lt;IRI&gt;,rdfs:Literal
&lt;IRI&gt;,rdfs:Literal
[...] 
</pre>


### Examples in TD

**Query:** _Identify the ontologies introduced in the paper http://ceur-ws.org/Vol-1302/paper1.pdf (according to the abstract)_

_CSV output:_
<pre>
resource-iri, ontology-name
&lt;http://ceur-ws.org/ontology/pwo&gt;,"Publishing Workflow Ontology"
</pre>

The following output would will be considered correct as well:

_CSV output:_
<pre>
resource-iri, ontology-name
&lt;http://ceur-ws.org/ontology/two&gt;,"Publishing Workflow Ontology (PWO)"
</pre>


**Query:** _Identify the ontologies introduced in the paper http://ceur-ws.org/Vol-315/paper6.pdf_

In this case the query must return an empty list, since the abstract mentions some existing ontologies only.
 
_CSV output:_
<pre>
resource-iri, ontology-name
</pre>

The same output is expected for the following query, since in the abstract no new ontology is claimed to be presented (but a library of ontologies).

**Query:** _Identify the ontologies introduced in the paper http://ceur-ws.org/Vol-523/Noy.pdf (according to the abstract)_