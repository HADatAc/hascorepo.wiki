# 4.3. Ingesting Loaded Content into Knowledge Graph

## Ingestion dependencies between Metadata Templates

The blue box in the diagram below shows the categories of metadata files required to ingest the data fed through message streams. The grey box in the diagram below (which includes the content inside of the blue box) shows the categories of metadata files required to ingest data fed through data files.
 
![](https://github.com/HADatAc/hascorepo-tech-guide/blob/main/images/4.3-MT-dependencies.png?raw=true)

Each white box in the diagram corresponds to one metadata template category. The arrows connecting the white boxes show how one metadata template category relies on another metadata template category. For example, a DA file can only be ingested when its corresponding STRs have  also been ingested.

From the diagram, we see that the process of ingesting study content into a knowledge graph needs to respect a partial order on how files are ingested. The order is said to be partial because it does not matter if, for example, SDDs are ingested before DP2s as long as all the files required for the ingestion of an STR file (e.g., its SSD, SDDs, and DPL files) are ingested before an STR file is submitted for ingestion. Considering these dependencies, we obser the following: 
 
* DSG, SDD, and INS files can be ingested at any time, since they do not depend on other metadata files. 

* A DP2 file may depend or not on an INS file. If a DP2 file does not depend on any INS file, the DP2 file can also be ingested at any time. 

* An STR file can only be ingested after its corresponding DSG, SDD, and DP2 files have been ingested.

## Ingesting the content of one Study

Every study must have one DSG file. Further, a study may have a collection of SDDs, a collection of INS, a collection of DP2s, a collection of STRs, and a collection of DAs. 

It is important to note that SDD files and DP2 files are not study specific. This means that, for example, one DP2 can support multiple studies. Similarly, one SDD can support multiple studies. This also means that before adding an SDD or DP2 file for a study, that it is important to verify whether such SDDs and DP2 have already been ingested or not.
 
For the ingestion of any given DA file of a study, the ingestion of all the following is required: 
* one DSG file for the study DA's study
* one or more SDD files (we suggest ingesting all the SDDs of the study after the DSG has been ingested)
* one or more INS files (we suggest ingesting all the INSs of the study after the SDDs have been ingested)
* one or more DP2 files (we suggest ingesting all the Dp2s of the study after the INSs have been ingested), and
* one or more STR files (we suggest ingesting all the STRs of the study before any DA is ingested). 

To keep things simple, we suggest that during the process of ingesting study content, that all the SDD files required to ingest the DAs of the study are ingested one after the other. The same suggestion is valid for DP2 and STR files.

Finally, and optional DOI file may be used to annotate the Digital Object Identifier (DOI) that was used to derive the data in a DA file, if any. This file can only be submitted for ingestion after the DA files have been ingested.

[ [Previous](Loading-Content-into-the-Repository) | [Next](Ingesting-Studys-Instrument-Information-INS) ]

[Back](Building-Your-First-Scientific-Knowledge-Graph)