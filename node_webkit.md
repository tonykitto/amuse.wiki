## node-webkit
[[images/amuse_um_directory.gif]]
[node-webkit](https://github.com/rogerwang/node-webkit) is an app runtime based on Chromium and node.js. Copy node-webkit into the CMS folder and add package.json containing the package name and the main html index. 
````
{
  "name": "amuse_um index",
  "main": "nodewebkit_index.html"
}
````
nodewebkit_index.html is invoked by running nw.exe and can be a very simple page with links to other apps making full use of node. 

amuse_nw.html manages the archiving and automatic update of amuse_um JSON files. It only make limited use of node.js for synchronous text file access using the FSO module (nFSO.js). FSO is based on the old Microsoft ActiveX Control FileSystemObject but supports the utf-8 character set. The root directory is the nw.exe home directory, in this case CMS.

NW provides the means to prevent the web application from accidentally closing down before any property changes have been published or discarded by the editor. Each property change is logged in a text file that is automatically applied on restart in the event of system failure.

