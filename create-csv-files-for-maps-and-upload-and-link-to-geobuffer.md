1. Choose All Geographies for every Geo level you want to see on the map
2. Choose the dataset you want to see on the map
3. Choose all the tables from the dataset you want to see on the map
4. On the report site, click on Data Download option
5. add '&Guid=1' to the end of the url so you get guids instead of variable names as are in the xml
6. download each csv file
7. zip each file separately
8. open the app.geobuffer.com
9. Upload the zipped data -> Upload data
10. Change the encoding to Windows-1252
10. You can make the collections for each survey on geobuffer so its easy for you to each for the uploaded data for each survey. For example Padrons 2018 and you add there sl030_pc2018 csv file, and sl040_pc2018 csv file etc

-- add shp files to geobuffer

11. Make a new collection for shape files for each year because you will use the same shape files for other surveys that are the same year as is the shape file
12. to link the data file (not the shp file): go to the three dots on the right side -> Link geography
13. click on the map and then next
14. Choose the geography identifiers on both side, which means the geo columns you want to merge: Geo_FIPS (data table) and FIPS (shp file column name fips)
 

