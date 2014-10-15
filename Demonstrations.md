## Demonstrations and performance measures
The two demonstration programmes can be run simply by cloning amuse_um in Desktop or downloading as a zip file.

###CHOOSE_amuse_um.html
allows any file to be chosen. Valid amuse_um JSON will be viewed. Four example amuse_um JSON files are provided in folder demo/json.

**cooper_hewitt_Matchsafe.json** has been created from [the Cooper Hewitt collection objects csv on github](https://github.com/cooperhewitt/collection/blob/master/meta/objects.csv). No modifications were required to the data used and the property **id** was selected as the object number. An url to each object on the [cooperhewitt.org](https://collection.cooperhewitt.org/) website allows a comparison to be made with the demo. version and the on-line version.

**tate_turner_oils.json** has been created from the [Tate Art Gallery artwork csv on github](https://github.com/tategallery/collection/blob/master/artwork_data.csv). In this case, one modification was made with thumbnail_url being re-named primary_image to correspond with the cooperhewitt image property name. It is apparent that in the Tate artwork csv, the dimensions width and height are incorrectly transposed.

The two above examples simply show the flexibility in amuse_um being able to handle csv files from different organisations. The third example, **pcf_towneley.json** has been created from Towneley Art Gallery's own amuse_um JSON file but with a primary_image url taken from [Towneley oil paintings on Your Paintings website](http://www.bbc.co.uk/arts/yourpaintings/galleries/locations/towneley-hall-art-gallery-museum-6220). Here the JSON file provides significantly more information about each painting than is available on the BBC website.

The fourth example, **performance.json**, has 10,000 objects created with pseudo-random data, each object with an average of 10 non-zero property values out of 100 possible properties. The purpose is to provide a simple test of the performance  A single element selected by filtering on a sequence of three words (#2 two 2221) was measured with Google Chrome version 38 and Windows 7 using an Intel i7 CPU 860 and 8 Gb store in under 0.2 seconds.

In a further test too large to set up on github, the full Cooper Hewitt collection of 182,763 objects, each with up to 28 property values, was filtered for a single object "London silver spoon" in 4 seconds. Similar checks with the latest versions of IE11, Firefox and Opera all provided performances similar to or faster than Google Chrome. The main purpose in making performance measurements is to check for any bugs resulting in poor performance. One example of a performance bug during development has been in the rendering of display:list-item elements in Google Chrome 30.0 that was fixed by adding a css rule of li{display:block;} .

###cooper_hewitt_Matchsafe.html
A version of the cooper_hewitt_Matchsafe.json has been created as padded JSON in the form 'var amuse_X = { ... JSON ... } ;'. Two additional properties, "viewer_contribution_note" and "$tags" have been added. This has been stored as demo/web/objects/cooper_hewitt_Matchsafe.js . This demonstrates how an updated json file can be created with amuse_EDIT.js. The html file also handles any location search data as a web API to display filtered data by making use of demo/web/common/amuse_um.js . In this instance, editing is not supported.


**Note** The resulting edited records are saved as a json file rather than being saved as a padded json file that overwrites cooper_hewitt_Matchsafe.js. Rather than using amuse_EDIT.js, a more practical approach to saving edited files automatically has been implemented with [[node-webkit|node_webkit]].





