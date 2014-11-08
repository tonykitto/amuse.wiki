## museum object properties
Each museum object has only its own set of non-zero property values. This example shows a starting point whatever the kind of collection being handled.
```
    "some_object": {
      "briefly": "a very short description",
      "acquisition_method": "gift",
      "donor": "A. N. Other, Burnley",
      "aquisition_date": "2014-11-08",
      "object_entry_form": "oef123",
      "image": "some_object.jpg",
      "current_location": "store",
      "normal_location": "store"
    },
``` 

There is no set of property names common to all museums. However, [Collections Trust's Spectrum](http://www.collectionstrust.org.uk/spectrum),which is recognised internationally as the primary specification for collections management activity in museums, contains the details of information required for an object as it goes through its life-cycle in a museum.

The main groups of information covered by Spectrum include acquisition, identification, location and movement control, description, production, association and disposal. Acquisition and identification occur at the start of the life-cycle. It is good practice to photograph objects early in the life-cycle, see details of image records on the [[object images|object_images]] page. A more detailed description of an object, such as measurement of dimensions and recording material composition, comes next. More detailed cataloguing will vary with the kind of collection. Once an object is accessioned, its records must remain as long as the collection itself exists including details of its disposal if it is no longer in the collection.

amuse_um supports additional property values not part of the Spectrum standard information groups. One such property of general use is **"$tags"** with a value of an array of user chosen words. These allows a subset of the collection to be quickly selected and viewed by use of a  hashtag when searching with a word prefixed with a hash character # . 

Two more specialised property values can be used with a group of objects that have many property values in common. These two properties are **"has_parts"** and **"part_of"**. A typical use might be recording a tea set. The acquisition records are common to all the parts and are recorded with a group object number, for example, "1999.123" . The object record would include the property name/value pair "has_parts": "a tea set of tea pot and milk jug with two cups and saucers". Individual parts would have their own object number, for example "1999.123.2" would include the property name/value pair "is_part": "1999.123" . When displayed individually, each separate object may be displayed with the group's common property values together with their own unique properties.

