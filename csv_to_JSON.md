## csv to amuse_um JSON
There is a close relationship between comma separated variable files and the amuse_um sub-set of JSON. The first line of a csv text file being transformed into an amuse_um JSON file is expected to contain the key names and the following lines are expected to contain text values in column order.

In order that the JSON file subsequently created is easy to read, the key names are required to be between 1 and 80 characters in length. One key name is the name of the primary key and this will normally be the collection's object number and each value must be unique. The length of the primary key is required to be less than 25 characters.

**amuse_CSV.js** expects file lines to be all separated by CRLF or all separated only by LF. In addition to creating the **objects** part, the metadata property names $props and $groups are also created. The $props value is the list of all the key names except for the primary key and the $groups value is "$props" .



