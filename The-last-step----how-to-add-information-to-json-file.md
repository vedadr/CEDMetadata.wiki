This is the last step:

1. git pull dingo maps repository
2. install node 
3. install dependencies with npm install 
4. yarn start (in cmd)
5. dingo-maps -> maps -> json
6. copy one json map and change the name
7. Open in editor 
8. "name" -> has to be the same as in the metadata editor (xml)
9. "id" -> you can out the same as name
10. "survey name" -> you can put the same as name
11. to choose the color palette for the default variable -> ced-collor-palletes.json (dingo-maps\mas\color-palletes\)
12. "data-source-layers" -> you add here all the geographies -> "id" you change name, 
layer ids you can find on geobuffer when you choose an option Show info on file (the three dots on the right side)
geo-layer-id: on the geobuffer go to Geo tile layer id, replace all the old ids with the new one
for the dataset id: "datasets": "dataset-id": data-layer-id in the geobuffer, replace all the old ids with the new one
13. dataset-abbreviation: change it according to the abbreviation in xml

Go to Groups.json

14. "base-maps-id": add you new map name
"base-maps-metadata": add you new map name with its attributes (the best is to copy from the previous line)


