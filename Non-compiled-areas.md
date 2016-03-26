Non-compiled areas are places where the code will not be compiled.

##Skip tag
Skip tags are used on places, where we dont want to compile the code. The skip tag cannot be in another skip tag.
````
SKIP
  content is not being compiled
/SKIP
````

##Default ignored areas
* Style
* Script
* Php

Following rules applies for all ignored areas. Style tag is used only as an example.
````
// Not skipped
<style>...</style>

// Skipped 
<style>
...
</style>
````