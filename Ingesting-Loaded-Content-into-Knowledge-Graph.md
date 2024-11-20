# 4.3. Ingesting Loaded Content into Knowledge Graph

The blue box in the diagram below shows the categories of metadata files required to ingest the data fed through message streams. The grey box in the diagram below (which includes the content inside of the blue box) shows the categories of metadata files required to ingest data fed through data files.
 
![](https://github.com/HADatAc/hascorepo-tech-guide/blob/main/images/4.3-MT-dependencies.png?raw=true)

Each white box in the diagram corresponds to one metadata template category. The arrows connecting the white boxes show how one metadata template category relies on another metadata template category. For example, a DA file can only be ingested when its corresponding STRs have  also been ingested. In that way, we can see, for example, that DSG, SDD, and INS files can be ingested at any time, since they do not depend on other metadata files. Since the INS file is optional, a DP2 file may depend or not on an INS file. If not, the DP2 file can also be ingested at any time. 

From the dependencies, we see that an STR file can only be ingested after its corresponding DSG, SDD, and DP2 files have been ingested.

From the diagram, we see that the process of ingesting study content needs to respect a partial order on how files are ingested. The order is said to be partial because it does not matter if, for example, SDDs are loaded before DPLs as long as all that is required for the ingestion of an STR file (e.g., its SSD, SDDs, and DPL files) are ingested before an STR file is submitted for ingestion.

Note that every study must have one DSG file.

Note that SDD files and DP2 files are not study specific. This means that, for example, one DP2 can support multiple studies. Similarly, one SDD can support multiple studies.

For the ingestion of any given DA file, the ingestion of all the following is required: 
* one DSG file
* one or more SDD files
* one or more DP2 files, and
* one or more STR files. 
To keep things simple, we suggest that during the process of ingesting study content, when SDD files are ingested, all the SDD files for that study are ingested one after the other. The same suggestion is valid for DP2 and STR files.

Finally, and optional DOI file may be used to annotate the Digital Object Identifier (DOI) that was used to derive the data in a DA file, if any. This file can only be submitted for ingestion after the DA files have been ingested.

[ [Previous](Loading-Content-into-the-Repository) | [Next](Ingesting-Studys-Instrument-Information-INS) ]

[Back](Building-Your-First-Scientific-Knowledge-Graph)