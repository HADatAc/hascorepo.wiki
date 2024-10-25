In this section we describe the process of organizing the data and metadata files of a study and putting them in the order required for them to be ingested. The actual process of ingesting each individual file is described in [Section 3.2.2](https://github.com/paulopinheiro1234/hadatac/wiki/3.2.-Manage-Data-File-Ingestion#322-manual-submission-of-data-file-for-ingestion). 

The final goal of ingesting the content of a study is to get the data of the study ingested. Study data can be fed into HADatAc either through a collection of data files (DA files), a collection of message streams, or a combination of data files and message streams. 

The blue box in the diagram below shows the categories of metadata files required to ingest the data fed through message streams. The grey box in the diagram below (which includes everything inside of the blue box) shows the categories of metadata files required to ingest the data fed through data files.
 
![](https://raw.githubusercontent.com/paulopinheiro1234/hadatac-screenshots/master/Sec3/StudyMetadataFiles.png)

Each white box in the diagram corresponds to one file category. The arrows connecting the white boxes show how one file category relies on another file category. For example, an SSD file can only be ingested after its corresponding STD file has been ingested, and a DA file can only be ingested when its corresponding STR files have  also been ingested. In that way, we can see, for example, that STD, SDD, and DPL files can be ingested at any time, since they do not depend on other metadata files. We also see that an STR file can only be ingested after its corresponding SSD, SDD, and DPL files have been ingested.

From the diagram, we see that the process of ingesting study content needs to respect a partial order on how files are ingested. The order is said to be partial because it does not matter if, for example, SDDs are loaded before DPLs as long as all that is required for the ingestion of an STR file (e.g., its SSD, SDDs, and DPL files) are ingested before an STR file is submitted for ingestion.

Note that every study must have one STD file and one SSD file.

Note that SDD files and DPL files are not study specific. This means that, for example, one DPL can support multiple studies. The same is also true that one SDD can support multiple studies.

For the ingestion of any given DA file, the ingestion of all the following is required: 
* one STD file
* one SSD file
* one or more SDD files
* one or more DPL files, and
* one or more STR files. 
To keep things simple, we suggest that during the process of ingesting study content, when SDD files are ingested, all the SDD files for that study are ingested one after the other. The same suggestion is valid for DPL and STR files.

Finally, and optional DOI file may be used to annotate the Digital Object Identifier (DOI) that was used to derive the data in a DA file, if any. This file can only be submitted for ingestion after the DA files have been ingested.

[Back](https://github.com/HADatAc/hascorepo/wiki/Building-Your-First-Knowledge-Graph)