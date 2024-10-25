Study content can be broadly classified into the following two categories: 

* **data category**: it is the scientific data (or the "proper" data) of the study, which is often stored inside of spreadsheets, data bases, and in data centers 
* **metadata category**: it is any piece of knowledge about the study and its data. The metadata can be any collection of data that is data about the data, and can also see a documentation such as a scientific publication about the study as published in academic journals and proceedings. 

The final goal of ingesting the content of a study is to get the data of the study properly annotated with the metadata, and to have the annotated data added into the HASCO/Repo's knowledge graph. 

### Data Stream 

Study data can be fed into HASCO/Repo either through a collection of data files (DA files), a collection of message streams, or a combination of **datafiles streams** and **message streams**. A datafile stream can have any number of datafiles including zero or one. Thus, using the HASCO/Repo terminology, even a single datafile is considered a datafile stream. 

### Metadata Template

HASCO/Repo captures scientific knowledge through the use of metadata templates (MTs). MTs provide a framework for domain experts to identify and define the semantics of the study elements, including study metadata, study object collections (e.g., cohorts), roles that object collections play in studies (e.g., subjects, samples), object properties, and relationships among object collections. MTs encode knowledge at both the study and dataset levels.

HADatAc's MTs are encoded as tabular data (CSV and XLSX) and each type of MT has a specific set of required tables and content (columns and rows). When interpreted by HASCO/Repo, each row in a MT table will be translated to RDF resources in the scientific knowledge graph, according to the purpose of the MT and the values in such row. Within each MT table, the column _hasUri_ is used to inform the URI a row will be mapped to in the knowledge graph. A column _type_ or _subClassOf_ is usually present to characterize a row. If the column is _type_, HASCO/Repo's assumes the row is a class instance, and the value of the column identifies the type of the row. If the column is _subClassOf_, then the row is of type _rdf:Class_, and is a subclass of the column's value. Below we further describe each type of MT currently used to capture project and study knowledge.

[Back](https://github.com/HADatAc/hascorepo/wiki/Building-Your-First-Scientific-Knowledge-Graph)