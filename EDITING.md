## EDITING amuse_um json files
[[images/EDIT_1.jpg]]
Once a collection has been selected in the amuse_um viewer / editor, the first options at the top of the page are EDIT? and ADD OBJECT? . If EDIT? is selected, the list of $group properties are displayed along the top of the page. After one of these groups is selected, the group's property names and current values are displayed down the left hand side. Clicking on the property name/value opens a text box or, in the case of a controlled value, a drop-down list of controlled values (see [[TERM_LISTS|TERM_LISTS]] ).

The data input to the text boxes is checked on saving to remove any html tags and any excess white-space. If the updated property value is an empty string, the name/value pair is deleted. One exception is the mandatory property ($props[0]), where any attempt to create the value as an empty string is rejected.

When a new object is added to the collection, the first step is to select the next appropriate object number in a series and then the mandatory property is created with a default string value.

As changes are SAVED, they are applied to the in-store memory. At the end of a session, all the combined changes are saved to file-store. How the changes are saved depends on the platform being used. Currently on a tablet computer, the changes can only be stored manually by the user using the file API control. On platforms where [[node_webkit|node_webkit]] is available, the results are stored automatically to the objects folder as an updated edition of the current JavaScript file and added to the collection's archive file in the json_archive folder so that, if required, the changes can be rolled back to an earlier edition.

The location of the changes stored manually using the file API depend entirely upon the user and the file is stored only as a JSON file. In order to be incorporated into the collection's latest published edition, the JSON file must be transferred to a computer supporting node-webkit and added via amuse_um's [[version control system|VERSION_CONTROL_SYSTEM]] .

**Note on JSON to JavaScript**  
A valid JSON file "{ ... JSON ... }" can be transformed into a valid JavaScript file by simply prefixing it with "var something = {" and adding ";" after the final curly bracket, provided that the JSON file does not contain any line separators (character U+2028) or paragraph separators (character U+2029). These must be replaced by the escape sequences \u2028 and \u2029 . 
