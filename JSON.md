## amuse_um JSON
A JSON Object is a text format that begins with a left curly bracket { and ends with a right curly bracket } . Inside it there can be one or more name/value pairs.

Each name is a character string surrounded by double quotation marks eg "name" .  
In **amuse_um JSON**, the value, separated from the name by a colon character, may only be one of three kinds
* character string - "name" : "value"
* a list (a one-dimensional array of strings - "$name" : ["value", ... "value"]
* a JSON object - "name" : { name/value pairs }

At the top level of name/value pairs, only one pair with the name __"objects"__ has a JSON Object as its value. Each name/value pair in this JSON Object describes one museum object in a collection, using the collection's 'object number' as the name . The value of each museum object is itself a JSON Object with one or more name/value pairs where each name is a property key and its value is either a character string or list. 

### Short example of an amuse_um Object used to describe a watercolour collection
```
{
  "name": "Towneley watercolours collection",
  "objects": {
    "waco102": {
      "briefly": "Towneley Hall by J. M. W. Turner",
      "acquisition_method": "purchase",
      "acquisition_date": "1939"
    },
    "waco69": {
      "briefly": "8 Studies of Crosses and Brasses by Joseph Mallord William Turner"
    }
  },
  "$props": ["briefly", "acquisition_method", "acquisition_date"],
  "$group": ["$props"],
  "edition": "1",
  "date": "03 Nov 2014"
}
``` 

Each 'object number' in the collection must be unique. There are no restriction on the number of properties of each museum object other than there must be at least one property name which is common to all the museum objects. There is no restriction on the property name and the property's value need not be unique to each museum object. See [[museum object properties|object_properties]] for more information on a variety of properties with special features.

All the properties other than the museum object properties are called the collection's metadata properties. Only two metadata properties are mandatory "$props" and "$groups".   "$props" provides a list of all the named object properties. When there are a large number of object properties, "$groups" allows the viewer and editor to arrange the properties into groups. If there is no requirement to organise the properties into groups, "$group" initially has a single entry ["$props"] . There is no restriction on the names of groups other than they must be unique identifiers beginning with $ and the list may only contain existing property names. Other metadata properties, such as "name", "edition" and "date" are not mandatory in order to view the collection, but they are required in order to provide revision control when the document is edited. SEE [[collections metadata properties|metadata_properties]]
 
#### Notes
* There is an arbitrary restriction that the name of a list begins with a dollar sign, chosen with the belief it makes it easier to read amuse_um JSON.
* In the domain of museums, 'object number' is a unique number assigned to a physical object that is part of a museum's collection, also known as a catalog or accession number.
