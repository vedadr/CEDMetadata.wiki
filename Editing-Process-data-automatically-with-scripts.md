# Processing steps
	
	0. Prerequisites
	1. Data preparation
	2. Database load
	3. Metadata file creation
	4. Create reports on prime
	5. Move reports to staging server
	6. Process geographies on system back-end (optional)
	7. Process data on system back-end 
	8. Create project.xml
	9. Create maps

### 0. Prerequisites

Scripts for data processing can be found [here](https://github.com/SocialExplorer/ContentProduction/tree/master/sedatatools/sedatatools/tools/data_processing).

Following files must be created at the beginning of each project (templates are provided in templates directory):
	
**config.yml**  
Used for database load and metadata creation, detailed explanation of each option is in comments inside the template file.

**all_geotypes_and_sumlev.csv**  
Contains all possible geographies for project, required columns are FIPS, SUMLEV, NAME, TYPE

**variable_descriptions.txt**  
Used for metadata file for variable labels. You can use it also to automatically indent variables inside metadata tables. In case you don't want to indent any variables file should contain two columns (header is optional) in format: variable_name, variable_name_for_metadata_file e.g.

var1id,"Total sex"  
var2id,"Male"  
var3id,"Female"  

If you want to add indentation you must add another column with number of indented places e.g.

var1id,"Total sex",0  
var2id,"Male",1  
var3id,"Female",1  

Variables in resulting table would look like this:

    Total sex  
     Male  
     Female  

**geo_divisions_by_dataset_ID.txt**  
Contains summary level for each dataset in the project, contains columns dataset id and summary level name. No header is required here. 

**file_list.csv**  
This file contains a list of tables (csv files).It is used to preserve order when creating original tables in the metadata file. Use this file if you know that there is a possibility of new data additions to your project. If you don't want to use this just leave parameter fileNamesList: '' in the config file.

Note: Use folder organization proposed by Sejla for your project. ( located on \\\prime\Datasets\0 ProjectNameTemplate )

### 1. Data preparation

Data must be prepared from original format (SDMX, Excel, JSON etc.) to predefined format described bellow. This part of the process is out of the scope of processing scripts.
		
Prepare data in tables with rows on geo level and variables in columns. e.g. 
	
|Geo | Var1 | Var2 | Var3 |
|----|------|------|------|
|01  | 3874 |  14  | 89|
|02  | 1234 |  22  | 14|
|0201|  241 |   1  | 89|
|03  |  532 |  55  | 87|
|0301| 3425 |  13  | 11|

_Note that data for all geo levels are stored in the same table._

In case there are geographies on different summary levels but with the same lengths of FIPS codes, it's necessary do add a column called SUMLEV which will indicate to which geo level that FIPS belongs to e.g.
	
|Geo | SUMLEV | Var1 | Var2 | Var3|
|----|--------|------|------|-----|
|01  |  SL040 | 3874 |  14  | 89|
|0101|  SL050 | 2000 |   1  | 89|
|0101|  SL500 | 1874 |  13  | 89|	
|02  |  SL040 | 2374 |  15  | 89|
|0201|  SL050 | 3234 |  74  | 89|	
	
_Note how the Geo column is the same but SUMLEV is different_

Variable names must start with dataset id as prefix and contain project year if you wan't to store multiple years in one db. Avoid variable names that contain any of the terms used by SE system such as FIPS, QNAME, NAME, SUMLEV, SL050, SL040 etc.. Columns required by the system with these names will be created by the scripts.

Place data in files prefixed with dataset Id like this:
	
**DATASETID_file_name_where_data_is_stored.txt**
	
This will allow you to combine multiple datasets in one project like this:
	
**DATASETID1_file_name_where_data_is_stored.txt**
**DATASETID2_file_name_where_data_is_stored.txt**
	
Data files must be the only files in data folder!
	
### 2. Database load:

Once you have created your data files, you can load it into the database. To do that run process_to_db.r script.  
By default script will look in the same folder for config.yml, alternatively, you can provide a new path to the config file with -c flag like this 'process_to_db.r -c c:/config file path/config.yml'.

### 3. Metadata file creation

When the database is created and loaded, run create_metadata_file.py. By default script will look in the same folder for config.yml, alternatively, you can provide a new path to the config file with -c flag like this 'process_to_db.r -c c:/config file path/config.yml'. This script will connect to the database and create metadata file in the folder defined in 'output_folder' setting in the config file.
After metadata file is created, always open it in metadata editor and check its content, fix or add things that are not created properly.  
After you are satisfied with the metadata file, you can start creating Social Explorer tables. 
	
### 4. Create reports on prime

First, you must copy metadata file to prime's metadata directory.
Then, create a module for your project. Go to https://http://prime/admin/Login.aspx, log in and go to System config > New module and fill the required fields. Make sure to point the module to your metadata file and that "proj name" matches to Name in the metadata file.  
Restart IIS (twice!).  
Open your report on http://prime/pub/reportdata/GeoSelection.aspx?Census=YOUR_MODULE_NAME and check the report.
	
### 5. Move reports to staging server

After you confirm that everything works on prime server, you can move your project to staging server. 
The first export database from prime. Right click your database in SQL Management Studio and go to tasks > Generate scripts then click next twice. On the final window chose advanced and in the 'Types off data to script' choose Data and schema, and click OK.  
You can change the file name if you want, and in case your database is large choose 'Single file per object' instead of 'Single file'. Click Finish.  
	
Pack your script and copy it to staging server. Unpack and execute it. In case you chosen to export 'Single file per object', you'll end up with a lot of .sql files. Instead of running it one by one you can create and run the batch script with following code:
	
	for %%G in (*.sql) do sqlcmd /S localhost /d YOUR_DATABASENAME -E -i"%%G"
	pause	
	
This will run each .sql file it found in its directory.
	
After your db is populated, go to c:\projects\Website-ASP.NET on your computer and make sure you have the latest version by running 'git pull origin master'. Then create a branch (with whatever name e.g. 'my_branch') and add your metadata file to metadata folder. You should see it when you run 'git status'.  
Go to github site and create pull request. After you get the confirmation that merge is completed switch to master branch and delete branch you created (e.g. 'git branch -D my_branch'). Pull changes from master branch once again.
Then go to staging server and pull the changes on a master branch. After that, your metadata file should be on staging server.  
Create module on staging server (not covered here), point it to your metadata file and restart IIS on staging. 
	

**Troubleshooting tips:**
- Project doesn't appear when it's web address is entered
	- check if project id in project definition matches project name in the metadata file
	
- There is only one table with more than 20 columns or write to db failed because table exceded 1024 columns
	- check if variable names contains projectID
	
- There is only one sumlev in db but data are should be nested under smaller geographies
	- check if there is at least one geography for each summary level in the data file (e.g. for Couty, there should be at least one fips for whichever state in the data file)

- Everything failed with weird messages in console
	- check if the data file contains column Geo (optionally SUMLEV), and don't contain columns called FIPS, QNAME or with names containing FIPS, _NAME, QNAME, STATE, COUTY, SL_100 etc. or any other system required names
	- check if you properly named columns in required files

- Report table is downloaded in CSV format, but instead of CSV file HTML structure is present
	- check if all "Geography identifiers" in "Geography Summary File" section of metadata file have Data Type set to a string

- Different values for the same variable in original and SE tables
	- check if aggregation method is the same on both places
- Various errors appear
	- check if DATASETID contains any of the following symbols %^&({}+-/ ][''' or starts with a number, it shouldn't

Modified on: **17/10/2016**
