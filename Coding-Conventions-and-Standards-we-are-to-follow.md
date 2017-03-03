# Coding conventions and standards we are to follow

Below is a list of the coding conventions we are to follow. In addition, I will be listing preferred standards that we are to follow.

* All source files should begin with a c-style comment 
 ```
/*
 * Classname 
 * 
 * Version information
 *
 * Date
 * 
 * Copyright notice
 */ 
    ```

* Start with package, a new line, then the imports
```
\package java.awt;

import java.awt.peer.CanvasPeer;
```

* Conditions and loop bracktes - After closing parenthesis, there should be a blank space, then the first curly bracket
with the closing in the next 2 lines where the start of the condition or loop is located
```
if (condition) {

    /* Handle the condition. */
    ...
}
```

  Also applies for classes, interfaces... anything using curly brackets as containers
* All long fields will follow camelCase, for example -> `editTextField`

* One declaration per line unless of same type
```
String startAddress;
String endAddress;
//Or
String startAddress; endAddress; //notice the space
```
* Constants are all caps : `int MAX_WIDTH`

