### Abstract
This is the next iteration of the successful Semantic Publishing Challenge of ESWC 2014. We continue pursuing the objective of assessing the quality of scientific output, evolving the dataset bootstrapped in 2014 to take into account the wider ecosystem of publications. To achieve that, this year’s challenge focuses on refining and enriching an existing linked open dataset about workshops, their publications and their authors. Aspects of “refining and enriching” include extracting deeper information from the HTML and PDF sources of the workshop proceedings volumes and enriching this information with knowledge from existing datasets. Thus, a combination of broadly investigated technologies in the Semantic Web field, such as Information Extraction (IE), Natural Language Processing (NLP), Named Entity Recognition (NER), link discovery, etc., is required to deal with the challenge’s tasks. Participants will submit a dump of their refined and enriched linked dataset along with SPARQL implementations of queries against the dataset, where the queries have in common that they determine quality indicators about the workshops. We will measure the extent to which the dataset has been refined by determining the precision and recall of these queries.
### Motivation
As in 2014, the goal is to measure the excellence of papers, people and scientific venues by data analysis. Instead of considering publication venues as single and independent units, we focus on their explicit and implicit connections, interlinking and evolution. We focus on papers and their publication venues, in particular computer science workshops. This focus is due to the data source we are using, which is highly relevant for computer science: the CEUR-WS.org workshop proceedings, which have accumulated 1,300 proceedings volumes with over 22,000 papers over 20 years and thus covers the majority of workshops in computer science. We acknowledge that alternative channels for disseminating research results are gaining interest in the community (nanopublications, experimental data). However, existing sources of such data have not yet gained a significance comparable to CEUR-WS.org, and on the other hand CEUR-WS.org is open to incorporating data beyond traditional papers in the near future. Also, the SePublica workshop, with whose organizers we are in close communication, will, if accepted, offer a forum to discuss different publication channels.
In the spirit of altmetrics, we are interested in quality indications that are more detailed than counting the number of citations of a publication. Quality indications may come from a combined analysis of different dimensions of the context of scientific publications – where they are published, what further work the authors have done, which other publications they are related to. We go beyond the tasks of the 2014 challenge in several ways: (1) refining and extending the set of quality-related data to be extracted and (2) linking and exploiting existing Linked Open Data sources about authors, publications, topics, events and communities. 
Concrete quality indicators to be computed include the following:
* A workshop whose organisers have previously published many articles on the subject of the workshop possibly has a high quality.
* A workshop paper whose extensions have been published in a conference and in a journal possibly has interesting ideas.
* If the authors of a workshop paper also published a related paper in the conference the workshop is attached to (in the same or in the next year), could indicate that this workshop is an incubator for high quality papers.
* A workshop that attracts submissions of authors affiliated with an organisation that has many papers in the field could be considered to be of high quality.  

The best data produced in the 2015 challenge will be published at CEUR-WS.org to lay an even broader foundation for further challenges, extending quality assessment to, e.g., the social networks of researchers.

### Dataset
The primary dataset used is the Linked Open Dataset that has been extracted from the CEUR-WS.org workshop proceedings (HTML tables of content and PDF papers) using the winning extraction tool of the 2014 challenge, plus its full original HTML and PDF source documents (for extracting further information). The most recent workshop proceedings metadata have explicitly been released under the CC0 open data license; for the older proceedings CEUR-WS.org has the permission to make that data accessible. In addition to the primary dataset, we use (as linking targets) existing Linked Open Datasets containing related information: DBLP, Semantic Web Dog Food, the Semantic Web Journal data, COLINDA, and further datasets available under open licenses. 

The **evaluation dataset** will comprise a dataset of around 100 workshop proceedings volumes (HTML and LOD) and 100 selected PDF full-text papers from these workshops. The **training dataset** will be a subset of the evaluation dataset, of around 1/3rd the size, as well as the expected results of queries against this subset. The data in the evaluation dataset will be available before the challenge; however, the important point is that the information which subset will be selected from the huge and, with regard to content structure and quality, diverse set of all CEUR-WS.org workshop proceedings volumes will not be known beforehand.
### Tasks
Our challenge invites competition in one or more out of three tasks, which are independent from each other but are conceptually connected by taking into account increasingly more contextual information. Some tasks include sub-tasks but participants will compete in a task as a whole. They are encouraged to address all sub-tasks (even partially) to increase their chance to win.

**Task 1: Extraction and assessment of workshop proceedings information**  
Participants are required to extract information from a set of HTML tables of contents and PDF papers published in CEUR-WS.org workshop proceedings. The extracted information is expected to answer queries about the quality of these workshops, for instance by measuring growth, longevity, etc. The task is an extension of the Task 1 of the 2014 Challenge: we will reuse the most challenging quality indicators from last year’s challenge, others will be defined more precisely, others will be completely new. Last year’s results, with an F-measure of 0.67 for the winning solution, show a lot of room for improving information extraction.
 
**Task 2: Extracting contextual information from the full text of the papers**  
Participants are required to extract information from the textual content of the paper. That information should provide a deeper understanding of the context in which a paper was written. The task will mainly require NLP and Entity Recognition techniques.

**Subtask 2a: Citation network and contexts**  
Participants are required to extract bibliographic references and to identify the papers cited in the input dataset. The produced LOD has to include not only basic information about each citation – bibliographic references, reference lists, number of citations, self-citations, etc. – but also citation contexts – the sentence(s) where each paper is cited. 
The task builds on the experience of Task 2 of the 2014 challenge but we focus only on some aspects of the citations (for instance, we do not require participants to identify the reason why papers are cited, i.e. citation functions, which proved extremely difficult in 2014).  
**Subtask 2b: Research grants and fundings**  
Participants are required to extract information about research grants and funding bodies that supported the work presented in the papers of the input dataset. The task requires NLP and Entity Recognition techniques and builds on the experience of Task 2 of 2014. This year, we will extend this task and define it as a dedicated subtask so that teams can focus on such a text-based analysis.     
**Subtask 2c: Affiliations**  
Participants are required to extract information about the affiliations of the authors of the papers in the input dataset. The produced dataset must contain information about either affiliations as specified in the papers (extracted from PDF sources) or current affiliations (extracted for instance from ORCID). This task was partially explored in the 2014 challenge; this year the affiliations will be required to be disambiguated and interlinked to existing datasets, as described in Task 3.

**Task 3: Interlinking**  
Participants are required to interlink the CEUR-WS.org linked dataset with relevant datasets already existing at the Linked Open Data cloud. Task 3 can be accomplished either as a named entity recognition and disambiguation task (NLP based entity linking), or as an entity interlinking task, or as a combination of methods. Moreover, as triples are generated from different sources and due to different activities (NER, mapping, interlinking) tracking provenance information becomes increasingly important.
The subtasks of Task 3 are as follows:  
**Subtask 3a: Linking persons, events and organizations**  
Persons acting e.g as authors of a publication or editors of a workshop, and their affiliations might already appear on other datasets of LOD, e.g. DBLP, Semantic Web Dog Food, or the new SpringerLink open conference portal dataset extracted from LNCS and other series. Similarly, events, e.g. as conferences and workshops, might also appear on the aforementioned datasets or at COLINDA and their venue at GeoNames or DBpedia datasets. All those entities should be identified, disambiguated and interlinked to their correspondences at other LOD datasets.  
**Subtask 3b: Linking papers/citations and proceedings**    
Subtask 3b involves linking publications, either as papers of CEUR-WS proceedings or as citations, to their correspondences at other LOD datasets such as DBLP.  
**Subtask 3c: Classifying papers and events to ACM CCS**
This task requires publications, either as papers in CEUR-WS proceedings or as citations, and events, such as conferences and workshops, to be classified according to the ACM Computing Classification Scheme (ACM CCS).
### Large Target Audience
A fruitful combination of semantic technologies is required to accomplish different tasks; thus, people with diverse expertise could participate in all tasks, or focus on specific ones. Task 1 addresses an audience with a background in XML→RDF mapping, information extraction, information retrieval and NLP. While it also invites the development of new information extraction tools, it has the specific potential to attract the submission of improved versions of the three tools submitted in 2014 (by the same or by other developers, as the tools have been open-sourced). Task 2 addresses an information extraction and NLP audience and invites the 2014 participants (one team) to refine their tool as well as new teams. Task 3 additionally addresses the wide interlinking audience (alignment, matching), challenging them to configure and possibly extend/optimize their tools for (this) domain-specific task, without excluding in the same time other participants who can take advantage of existing mature link discovery tools, such as Silk or LIMES, to participate in the challenge. In all tasks, participants will have the chance to successfully master a few easy evaluation queries, whereas answering the hardest queries will only be possible with the help of ambitious information extraction or link discovery solutions. While Task 3 can be addressed on a basic level by discovering links from the CEUR-WS.org workshop proceedings dataset resulting from the 2014 challenge to other datasets, fully addressing Task 3 will require different semantic technologies to be used in combination because link discovery will work better the more the linked dataset has been refined and enriched w.r.t. Tasks 1 and 2. Our evaluation procedure for Task 3 makes sure that participants can address just Task 3 without lowering their chances.
### Evaluation Metrics and Procedure
In each task, the participants will be asked to refine and extend the initial CEUR-WS.org Linked Open Dataset, by information extraction or link discovery, i.e. they will produce an RDF graph. As a part of the detailed task descriptions we will, in the interest of reusability of the data, prescribe “core” vocabularies to be used to describe certain situations (e.g., the acceptance rate), but participants will be free to add further triples, possibly modelling observations in a more complex way. To validate the RDF graphs produced, we will specify a number of queries in natural language, and their expected results in CSV format. For example, a query in Task 3 will be “How many journal articles did each of the editors of CEUR-WS.org workshop volume V author, according to DBLP?” For training purposes, we will provide expected results for V being set to one or two volumes in the training dataset, e.g. Vol-1155, whereas for evaluation we will also test with different values. For this example, the expected output would be:  
editor-name-in-ceur,number-of-articles-in-dblp  
"Alexander García Castro","9"^^xsd:integer  
"Christoph Lange","4"^^xsd:integer  
"Phillip Lord","18"^^xsd:integer  
"Robert Stevens","72"^^xsd:integer  
Participants will be asked to submit both their dataset and the translation of the input (natural language queries) to work on that dataset. We will run the participants’ SPARQL queries on the participants’ dataset dump and determine precision, recall and F-measure by comparing each query’s result set with the expected query result from a “gold standard”. We will build this gold standard manually. To prevent errors in the gold standard from adversely affecting the fairness of evaluation, we will re-run the evaluation in case errors should be pointed out.
Participants’ overall performance in a task will be defined as the average F-measure over all queries of the task, with all queries having equal weight. For computing precision and recall we will use an automated tool we have developed for the 2014 challenge; this tool will be publicly available during the training phase.
As we expect the best results in Task 3 only when Task 1 and 2 have produced sufficient context for linking, we will evaluate Task 3 not only in the way explained so far, but also once for each combination of solutions submitted to Task 1 and Task 2 by forming the union of a Task 1 dataset and a Task 2 dataset, re-applying the link discovery machinery submitted by a Task 3 participant (which is expected to make use of the core vocabularies prescribed), finally evaluating the Task 3 dataset resulting from that in the way explained above, and determining the overall average precision, recall and F-measure values.
We reserve the right to disqualify participants whose dataset dumps are different from what their information extraction tools create from the source data, who are not using the core vocabulary, or whose SPARQL queries implement something different from the natural language queries given in the task definitions.

### Feedback and Discussions   
A discussion group is open for participants to ask questions and to receive updates about the challenge (see link at bottom). Participants are invited to subscribe to this group as soon as possible and to communicate their intention to participate. They are also invited to use this channel to discuss problems in the input dataset and to suggest changes.

### Judging and Prizes    
After a first round of review, the Program Committee and the chairs will select a number of submissions conforming to the challenge requirements that will be invited to present their work.  

### How to participate?
Participants are required to submit:
* Abstract: no more than 200 words.  
* Description: It should explain the details of the automated annotation system, including why the system is innovative, how it uses Semantic Web technology, what features or functions the system provides, what design choices were made and what lessons were learned. The description should also summarize how participants have addressed the evaluation tasks. An outlook towards how the data could be consumed is appreciated but not strictly required. Papers must be submitted in PDF format, following the style of the Springer's Lecture Notes in Computer Science (LNCS) series (http://www.springer.com/computer/lncs/lncs+authors), and not exceeding 5 pages in length.  
* The Linked Open Dataset produced by their tool on the evaluation dataset (as a file or as a URL, in Turtle or RDF/XML).   
* A set of SPARQL queries that work on that LOD and correspond to the natural language queries provided as input.

### Important Dates  
* February 2, 2015: Publication of the full description of tasks, rules and queries; publication of the training/testing dataset
* February 16, 2015, 23:59 (Hawaii time): Deadline for making remarks to the training/testing dataset
* February 18, 2015: Publication of the final training/testing dataset
* **March 20, 2015, 23:59 (Hawaii time)**: Paper Submission
* April 9, 2015, 23:59 (Hawaii time): Notification and invitation to submit task results
* April 14, 2015: Publication of the evaluation dataset
* April 17, 2015, 23:59 (Hawaii time): Results submission
* April 24, 2015: Full paper camera-ready
* **May 31 - June 4**, 2015: Challenge days


### Challenge Committee
**Aliaksandr Birukou**, Springer Verlag, Heidelberg, Germany   
**Volha Bryl**, University of Mannheim, Germany    
**Sarven Capadisli**, Bern University of Applied Sciences, Switzerland / University of Bonn, Germany   
**Kai Eckert**, University of Mannheim, Germany     
**Maxim Kolchin**, ITMO University, Saint-Petersburg, Russia   
**Fedor Kozlov**, ITMO University, Saint-Petersburg, Russia    
**Peep Küngas**, University of Tartu, Estonia    
**Philipp Mayr**, GESIS, Germany     
**Jodi Schneider**, INRIA, France   
**Michael Wagner**, Schloss Dagstuhl, Leibniz-Zentrum für Informatik, Germany   
**Jérôme Euzenat**, INRIA, France  
**Jerome David**, INRIA, France    
**Selver Softic**, Graz University of Technology Austria  
  
### Organising Committee
The four organizers complement each other w.r.t. their skills and their responsibilities for organizational and technical aspects of the challenge.  
**Angelo Di Iorio** (assistant professor at the University of Bologna, Italy)   
**Anastasia Dimou** (PhD student at Ghent University, Belgium)   
**Christoph Lange** (senior postdoc at the University of Bonn and Fraunhofer IAIS, Germany)  
**Sahar Vahdati** (PhD student at the University of Bonn, Germany)   

### ESWC Challenge Coordinator
**Milan Stankovic** (Sepage & Universite Paris-Sorbonne, FR)