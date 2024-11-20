# 4.1. Study Content

Study content can be broadly classified into the following two categories: 

* **data category**: it is the scientific data (or the "proper" data) of the study, which is often stored inside of spreadsheets, data bases, and in data centers 
* **metadata category**: it is any piece of knowledge about the study and its data. The metadata can be any collection of data that is data about the data, and can also see a documentation such as a scientific publication about the study as published in academic journals and proceedings. 

The final goal of ingesting the content of a study is to get the data of the study properly annotated with the metadata, and to have the annotated data added into the HASCO/Repo's knowledge graph. 

### Data Streams 

Study data is fed into HASCO/Repo either through **data file streams** and/or **message streams**. A datafile stream can have any number of data files including zero data file, one data files or multiple data files. Thus, in a HASCO/Repo context, even a single data file is considered a data file stream. 

### Metadata Templates

HASCO/Repo uses metadata templates (MTs) to captures scientific knowledge that is not available through data streams. MTs provide a framework for domain experts to identify and define the semantics of the study elements, including study metadata, study object collections (e.g., cohorts), roles that object collections play in studies (e.g., subjects, samples), object properties, and relationships among object collections. MTs encode knowledge at both the study and dataset levels.

HASCO/Repo's MTs are encoded as tabular data (CSV and XLSX) and each type of MT has a specific set of required tables and content (columns and rows). When interpreted by HASCO/Repo, each row in a MT table will be translated to RDF resources in the scientific knowledge graph, according to the purpose of the MT and the values in such row. Within each MT table, the column _hasUri_ is used to inform the URI a row will be mapped to in the knowledge graph. A column _type_ or _subClassOf_ is usually present to characterize a row. If the column is _type_, HASCO/Repo's assumes the row is a class instance, and the value of the column identifies the type of the row. If the column is _subClassOf_, then the row is of type _rdf:Class_, and is a subclass of the column's value. Below we further describe each type of MT currently used to capture project and study knowledge.

[ [Previous](Building-Your-First-Scientific-Knowledge-Graph) | [Next](Loading-Content-into-the-Repository) ]

[Back](https://github.com/HADatAc/hascorepo/wiki/Building-Your-First-Scientific-Knowledge-Graph)