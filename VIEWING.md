## VIEWING amuse_um json files
[[images/VIEW_1.jpg]]

Objects are displayed one at a time on the right of the screen. The left column contains the object box with the currently selected object number and below it a filter text box and a properties sort select list. The collection list in the bottom part of the left column is constrained to be contained within the viewing screen and makes use of the CSS overflow property scroll control.

Each line in the collection list contains an object number followed by the value of the object's mandatory property. The mandatory property name for a museum object is normally "briefly", where the value is a very brief description of the object and need not be unique. This value may also be appropriate for the description metadata field of the object's main digital image. 

With a desktop system the quickest way to scroll through the collection is to focus on the object box and use the keyboard's up and down arrow keys. The equivalent on a tablet is tap the up and down arrow icons at the top of the page.

Clicking on the object number, highlighted blue in the collection list, also brings up the selected object. A particular object may also be selected by typing its  object number in the object box and pressing return or tab. 

The number of objects in the collection list can be substantially reduced by showing only records matching the words in the filter text box. The order in which the objects are shown in the collection list can be changed by selecting a property name from the sort select list. The list is shown with the property values in natural sort order. Objects that do not have a value for this property are filtered out. 

The order in which properties are displayed on the right side of the screen is determined by the $groups values. The main object image is displayed to the right and up to three additional images are displayed below. 

There are a variety of ways in which the record filtering can be implemented. The current implementation searches all the records, selecting those that match all the words. The text matched need not be a whole word and the matches are not case sensitive. A special case is the placing a # character at the front of the word. Here the word is only matched against whole words with $tag property values, but as in the general case, the matches are not case sensitive. The keyword filtering can be started by either pressing the return or tab key or changing the property name selected in the sort select list.

The clear button on the right side of the filter text box clears the text box contents. It does not change the sort order in the collection list but does include all the objects. This causes those objects that have no value for the sort property to appear at the top of the list. This can be useful to highlight objects that are currently lacking information that need to be added, for example objects with no image displayed.

