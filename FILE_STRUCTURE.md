## FILE_STRUCTURE
[[images/amuse_um_directory.gif]]

Documents and images that may be viewed through the amuse_um html files are not constrained by the amuse_um structure but it is best if the image files are less than 1 Mb. in size as amuse_um does not create thumbnails to reduce network traffic.

A amuse_um JSON file with any file name may be loaded from any location, viewed, edited and saved to any location using CHOOSE_amuse_um.html, see [[demo|Demonstrations]] . Files with the name **amuse_X.json** qualify for editing and archiving using NodeWebkit software  when X is any sequence of the characters A-Z.

Files edited using NodeWebkit (amuse_nw.html) are stored as JavaScript scripts, amuse_X.js, in the objects folder and changes to a collection's records are recorded as amuse_X.arch in the json_archive folder.

Individual collections files amuse_X.html may be viewed without using NodeWebkit. The sub-folders css, images and js within the folder amuse_um provide the sources for the amuse_X.html files. When NodeWebkit is not being used, any edited file is saved as amuse_X.json. As with CHOOSE_amuse_um.html, these .json files can be stored in any location but the json sub-folder in amuse_um is created as a preferred location. See [[version control|VERSION_CONTROL_SYSTEM]] for more about saved amuse_X.json files.

