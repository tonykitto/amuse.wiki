## Style guide
Two JavaScript style guides have been consulted [Google JavaScript Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml) and [airbnb/javascript](https://github.com/airbnb/javascript). The current JavaScript sources already follow many of the _**airbnb**_ guidelines such as softtabs set to two spaces and over time will conform to other guidelines that are not currently strictly adhered to such as Google's guidance on not using for-in loops to loop over elements in an Array. However a small number of guidelines will not be followed as listed below. 

### Strings
Double quotes (") are used rather than single quotes ('). The reason is that double quotes are required around JSON keys and string values and the majority of text in amuse_um consists of padded JSON  loaded as JavaScript in the form  
```
 'var amuse_X = { ... JSON ... } ;'
```

### Naming conventions
Neither leading or trailing under_score or camelCase are used. Under_score within a name is used in place of space where more than one word is used to provide a descriptive name. This style is commonly known as snake_case. It is intended that amuse_um is extended beyond the simple display of museum object properties to provide more general information about a museum's collections in a wiki format using a markup format, (currently github flavoured Markdown is preferred). It is thought that people with little programming experience find snake_case easier to read than camelCase.

Single letters are used in for loops, starting with i and progressing through j,k etc. , avoiding unintentional use of same variable in different loops. 

### Variables
All variables within functions are declared at the top of their scope, appearing in the order in which they are assigned on the lines below, rather than any being assigned where they are declared. 

The software is organised as a small number of JavaScript files using the Revealing Module Pattern so as to minimise the number of global variables. The shared variables within each module should have meaningful names and these names should not be re-used for local variables within the module's functions. 

