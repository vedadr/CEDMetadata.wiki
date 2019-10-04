# Reports in local and virtual machine
1. Prepare raw data csv files, geotype and sumlev file, files list file, geographies id file, config yml file
2. Create the new database in sql
3. Run process_to_db.r script to write the data into sql database
4. Run create_metadata_file.py script to create an xml file
5. Detach the database
6. Attach it to the virtual machine sql database
7. Push the xml to github and pull it to virtual machine
8. Restart IIS
9. See the report on the website (localhost)

# Reports on staging testing machine
-----Staging machine---- Testing machine before the final deployment (another virtual machine)
9a. From the local computer where you have already detached the sql database (or you can also detach it from the virtual machine), upload the mdf files (sql database) to google drive (for now)
9b. Download it to the staging machine and attach the downloaded database
9c. Pull the xml file on staging machine
9d. Restart the IIS on staging machine 
9e. See the staging website
-------------------------------------------
# Creating maps
###maps###
10. Download data as csv (dont forget to put &Guid=1 in the end of the url to get guids downloaded instead of variable names)
11. Zip each csv file
12. Upload it to the app.geobuffer.com
13. Upload shp files to app.geobuffer.com
14. Link the shp files in geobuffer to data files
15. Copy the similar json file from the dingo maps repository and change name and change the parameters inside of it according to the xml file and ids after data uploaded
16. open group.json file and add the new data to every element where it should be added. Follow the old data thata has been added to this group.json file. 




