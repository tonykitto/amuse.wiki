## Term lists
[[images/TERMLIST_1.jpg]]

Rather than keying text into a text box for a particular property name, data from a list of controlled terms may be optionally selected from a drop-down list. The lists of controlled terms are stored as an amuse JSON file named **amuse_TERMS.js** in exactly the same format as a collection of museum objects. In this case, the file contains only one object entry **amuse_TERMS.objects.terms**.

The property name / value for each list is **"$terms_prop" : ["a", "b", ...]** where prop is the property name associated with the list and each string entry in the JSON Array is placed in the drop-down list. The terms may be applied to all the collection as with
```
  "$terms_condition": [
    "poor",
    "fair",
    "good",
    "excellent"
  ],
```
or applied only a particular collection by prefixing the property name with the name of the unique collection name X as in
```
  "$terms_FUAN.simple_name": [
    ...
    "bed",
     ...   
    "table",
    ...
      ],
```

Term lists may be edited exactly like any other collection.