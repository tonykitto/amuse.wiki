## The amuse_um version control system

The version control system is a separate app, **revise_JSON.html** that combines a collection's current object file with a user selected JSON file provided the files share a common base edition and there is no clash between them for each individual property value. The common base edition is determined by the contents of the collection's .arch file contained in the json_archive folder.

The normal work-flow for updating collection records is one writer and any number of users for each collection. The person responsible for recording the collection will update the object file using node_webkit. However, it is also possible to save a copy of the current edition of the collection records as a JSON file and edit the file directly with an appropriate text editor. This may allow quicker  bulk editing of large numbers of new records. This may progress in tandem with other unrelated changes such as the relocation of existing objects.

As the standard EDITING function only allows for changes to object property values, the version control system also provides a way to extend property names and group lists by updating a JSON file's metadata to be included in a revised edition of the collection's object file. 
