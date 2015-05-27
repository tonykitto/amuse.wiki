## Welcome to the amuse wiki!

### Introduction
To re-use the words of [CollectiveAccess](http://www.collectiveaccess.org), amuse is open-source collections management and presentation software designed for museums that allows you to create catalogues that closely conform to your needs. Unlike CollectiveAccess, amuse does not claim to handle large, heterogeneous collections that have complex cataloguing requirements, rather it aims to handle simple cataloguing requirements in the simplest way. Here simple means being written in vanilla JavaScript (no framework or 3rd-party libraries), using only a flat-file database with no back-end server.

Central to amuse is the JSON subset used, see overview of [[amuse JSON|JSON]] for a description of the basic features. An amuse JSON file can be viewed with [[Viewer.js|VIEWING]] and [[Editor.js|EDITING]] extends the viewer to update and extend the file content. An amuse JSON file can also be created by importing a csv file with [[amuse_CSV.js|csv_to_JSON]] .

[[images/amuse_directory.gif]]
amuse is seen as one tool within a Collection Management System and the file structure is organised with directory CMS as the root with **images** and **amuse** as sub-directories. 
  
The programming [[style|Style_guide]] aims for ease of reading and no attempt has been made to improve performance at the expense of understanding by a programmer with limited experience of JavaScript. The current target is to handle collections with one million object property-value pairs and select one particular object within 1 second. See [[Demonstrations and Performance|Demonstrations]] .

