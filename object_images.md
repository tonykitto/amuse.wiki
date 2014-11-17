## museum object images
[[images/amuse_um_directory.gif]]
One design aim of amuse_um is that object images may be viewable off-line and to this end object images can be stored in one or more sub-directories of CMS/images and accessed via [a file URI](http://en.wikipedia.org/wiki/File_URI_scheme). The sub_folder used for a particular collection is given by the value of collection's metadata property "image_folder". 

It is recommended that most museum objects have at least one digital image that provides a fair representation of the whole object. This may be recorded in the name/value pair "image": "x.jpg" where x is the object_number of this object. This image together with additional images of the object may also be recorded in the name/value pair "$images": ["x.jpg","x_1.jpg, ...]. It is also recommended that the main image contains a brief description as part of its [photo metadata](http://www.photometadata.org/meta-resources-field-guide-to-metadata).

As an alternative to storing images locally, "primary_image" has a URL (uniform resource locator) as its value. (The name "primary_image" has been chosen to follow its use by [Cooper Hewitt, Smithsonian Design Museum](https://collection.cooperhewitt.org/).

