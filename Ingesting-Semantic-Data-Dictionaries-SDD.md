# 4.7. Ingesting Semantic Data Dictionaries (SDDs)

## Definition

 * SDD metadata templates describe the meaning of values in terms of objects and their properties.<br>
 * SDDs are composed of objects and attributes.<br>
 * Attributes are used to specify object properties including relationships among objects.<br><br>
 * In terms of spatial knowledge, objects can be used to represent locations.<br>
 * For temporal knowledge, objects can be used to represent events and time instants.

***

## TUTORIAL: Adding an SDD Template file to HascoRepo

<br>

| Index |
| -------- |
|  [STEP #1 - Login and SDD Template Page](#step-1---login-and-sdd-template-page) |
|  [STEP #2 - Login and SDD Template Page](#step-2---add-new-sdd-template) |
|  [STEP #3 - Ingest SDD Template](#step-3---ingest-sdd-template) |
|  [FINAL STEP - Conclusion](#final-step---conclusion) |
|  [Considerations and Warnings](#considerations-and-warnings) |


### Add an SDD Template

#### Requirements

|File | Location |
| --------| --------|
| NHANES BMX | [**hascorepo Repo Location**]/examples/sdd/SDD-NHANES-BMX.xlsx |

***

### STEP #1 - Login and SDD Template Page

1. Using your prefered Browser, Login to your HascoRepo Instalation normally using http://localhost:8081
2. Open menu **Study Elements**, and then sub-menu **Manage SDD Templates***
3. Choose your prefered view using button-icons on the right<br>
3.1 For this tutorial purpouse we will be using **Card View**

***

### STEP #2 - Add New SDD Template

1. Press the **+ Add New SDD** button
2. Wait for the **Add Form** page to load
3. Fill the required fields:<br>
3.1 Name: **NHANES BMX**<br>
3.2 Version: **1**<br>
3.3 Upload file: **SDD-NHANES-BMX.xlsx**<br>
<br>
Your should have someting linke this image<br>

![image](https://github.com/HADatAc/hascorepo-tech-guide/blob/main/images/4.7.1.png?raw=true)

4. Click the **Save** button.
5. There will be visible a success message if all goes OK.

***

### STEP #3 - Ingest SDD Template

1. Locate the Card with the name **NHANES BMX**
2. Press button **Ingest**
3. There should be visible a success message **The SDD selected was successfully submited for Ingestion.**<br>
3.1. This will begin the Ingestion Process with the API.<br>
3.2. There will be a status field stating that progess, the objective is to have **PROCESSED** in it.<br>
3.3. If not refresh your browser page<br>
4. You sould have someting like this by now.

![image](https://github.com/HADatAc/hascorepo-tech-guide/blob/main/images/4.7.2.png?raw=true)


***

### FINAL STEP - Conclusion

This completes the Add New SDD Template file to Hascorepo, you can check for you Semantic Data Dictionary info on the location:

1. Menu **Study Elements**
2. Sub-menu **Manage Semantic Data Dictionary**
3. There should be there a new entry called **NHANES-BMX**

![image](https://github.com/HADatAc/hascorepo-tech-guide/blob/main/images/4.7.3.png?raw=true)

***

### Considerations and Warnings

**Warning:** In case you Uningest or Delete the Template file, all the Semantic Data Dictionaries will also be deleted.


***

<br>

[ [Previous](Ingesting-Studys-Information-DSG) | [Next](Ingesting-Information-about-contents-sources-STR) ]

[Back](Building-Your-First-Scientific-Knowledge-Graph)