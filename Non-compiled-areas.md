Non-compiled areas are places where the code will not be compiled.

##Skip tag
Skip tags are used on places, where we dont want to compile the code. Skip tag nested into another skip tag will be taken as a text.
````
a Chocolate SKIP

div #wrapper SKIP-CONTENT
    h1 Skipped title
    h2 Skipped title

div #wrapper
    SKIP-CONTENT
        h1 Skipped title
        h2 Skipped title

div #wrapper
    SKIP
    h1 Skipped title
        h2 Skipped title
    /SKIP
````

##Default ignored areas
* Style
* Script
* Textarea
* Code
* Php

Following style tag will not by compiled. Style tag is used only as an example.
````
<style>...</style>

<style>
...
</style>
````