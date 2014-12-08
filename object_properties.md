## museum object properties
Each museum object contains only name/value pairs for non-empty property values, not any unused properties. This example shows a possible starting point whatever the kind of collection being handled.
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

There is no set standard set of property names common to all museums. However, [Collections Trust's Spectrum](http://www.collectionstrust.org.uk/spectrum),which is recognised internationally as the primary specification for collections management activity in museums, contains the details of over 400 possible units of information required for an object as it goes through its life-cycle in a museum. Many of these apply only to particular types of object, such as natural history specimens or archaeological finds and most objects have less than 20 name/value pairs recorded. Spectrum identifies over 40 different groups to distinguish these units of information. Groupings of this kind are recorded in a collection's metadata, see [[collections metadata properties|metadata_properties]].

There must be at least one name/value pair for each museum object. This mandatory property must be common to all the museum objects and is normally the property "briefly". The value of the mandatory property need not be unique to each museum object. It can be edited but cannot be deleted.

amuse_um supports additional property values not part of the Spectrum standard. One such property of general use is **"$tags"** with a value of an array of user defined single words. These allows a subset of the collection to be quickly selected and viewed by use of a  hashtag when searching with a word prefixed with a hash character # .

An important group of property values not specifically mentioned in Spectrum but part of all modern collection management systems is records of digital images of collection objects. There are three property names supported by amuse_um "primary_image", "image" and "$images", see [[object_images|object_images]] for more information. 

Two more specialised property values can be used with a group of objects that have many property values in common. These two properties are **"has_parts"** and **"part_of"**. A typical use might be recording a tea set. The acquisition records are common to all the parts and are recorded with a group object number, for example, "1999.123" . The object record would include the property name/value pair "has_parts": "a tea set of tea pot and milk jug with two cups and saucers". Individual parts would have their own object number, for example "1999.123.2" would include the property name/value pair "is_part": "1999.123" . When displayed individually, each separate object may be displayed with the group's common property values together with their own unique properties.

