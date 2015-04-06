## collection metadata properties
**"$props"** lists all the valid property names that may apply to a museum object and this list can be used as part of a validity check of the museum objects records. Because there may be a large number of possible property names, the list can be organised into smaller groups for viewing or as tabbed forms used during editing. **"$groups"** lists all the small groups of property names. If there is no need for any small groups "$groups" has the value ["$props"] . 

The main groups of information covered by [Collections Trust's Spectrum](http://www.collectionstrust.org.uk/spectrum) include acquisition, identification, location and movement control, description, production, association and disposal. This example grouping is part of the metadata used in the Towneley PCF demo example :
```
  "$props": [
    "briefly",
      ...
  ],
  "$groups": [
    "$identity",
    "$description",
    "$location",
    "$production",
    "$acquisition",
    "$other_info",
    "$disposal"
  ],
  "$identity": [
    "briefly",
      ...
  ],
  "$description": [
      ...
  ],
  "$location": [
      ...
  ],
  "$production": [
      ...
  ],
  "$acquisition": [
      ...
  ],
  "$other_info": [
      ...
  ],
  "$disposal": [
      ...
    ]
```

The metadata property names "date", "edition", "author", "image_folder", "manual", "name" and "version" are reserved.
* **date** is added or updated in the form of the string "date month year" by the **Editor** module when an amuse_um file is published.
* **edition** is a decimal string incremented by 1 when an amuse_um file is published.
* **author** has a string value, which by convention is a set of initials indicating who edited the record
* **image_folder** has the name of a sub_folder used for the images of a particular collection.
* **manual** with a string value of "yes" shows the file has been saved as a JSON file that may be edited by hand rather than as a JavaScript file that is automatically saved in the objects folder with changes recorded in the json_archive folder, (see [[editing amuse_um JSON files|EDITING]] for more details).
* **name** is optionally added as a brief description of the recorded collection.
* **version** is currently unused but is reserved for any future incompatible updates to the amuse_um JSON format.

