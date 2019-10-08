1. Select all the original tables you want to use.
2. Go to Tools - Export - Export Selected Tables as SE Census Doc
3. File path: file_path/name-of-file.txt
4. Start table from: 1 (or whatever you'd like)
5. Open your txt file in editor (ConText or Notepad++)
6. Change the Survey dataset name
7. Change the table you want
8. Don't forget to put GUID into GD
9. Copy the changes
10. Open Census Metadata Editor and then go to survey dataset where you want to add the new tables.
11. Tools - Import SE Census Doc
12. Check Xml Metadata, Check Export Formula, Choose if you want to use the table numbers from the txt file or you want it to distribute the new ones. 
13. Click Process
14. Copy to Clipboard
15. Open the xml file
16. Find the survey dataset where you want to add these tables
17. Add it under the tables node, but dont forget to close the tables node
17. Save it.
Open it in census Metadata editor
