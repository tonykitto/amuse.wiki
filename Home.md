## Welcome to the amuse_um wiki!

### Introduction
To re-use the words of [CollectiveAccess](http://www.collectiveaccess.org), amuse_um is open-source collections management and presentation software designed for museums that allows you to create catalogues that closely conform to your needs. Unlike CollectiveAccess, amuse_um does not claim to handle large, heterogeneous collections that have complex cataloguing requirements, rather it aims to handle simple cataloguing requirements in the simplest way. Here simple means being written in vanilla JavaScript (no framework or 3rd-party libraries), using only a flat-file database with no back-end server.

Central to amuse_um is the JSON subset used, see overview of [[amuse_um JSON|JSON]] for a description of the basic features. An amuse_um JSON file can be viewed with [[amuse_VIEW.js|VIEWING]] and [[amuse_EDIT.js|EDITING]] extends the viewer to update and extend the file content. An amuse_um JSON file can also be created by importing a csv file with [[amuse_CSV.js|csv_to_JSON]] .

[[images/amuse_um_directory.gif]]
amuse_um is seen as one tool within a Collection Management System and the file structure is organised with directory CMS as the root with **images** and **amuse_um** as sub-directories. 
  
The programming [[style|Style_guide]] aims for ease of reading and no attempt has been made to improve performance at the expense of understanding by a programmer with limited experience of JavaScript. The current target is to handle collections with one million object property-value pairs and select one particular object within 1 second. See [[Demonstrations and Performance|Demonstrations]] .

