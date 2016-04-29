Class and id selectors have the same syntax as in CSS.

* id = **#**
* class = **.**
* data = **-**

##Class selectors
Class selectors is synchronized with html class attribute.

*Example:*
```` Slim
div .myClass => <div class="myClass"></div>
div .myClass .myClass2 => <div class="myClass myClass2"></div>
div .myClass class=myClass2 => <div class="myClass myClass2"></div>
````
##Id selector
Id selector is not the primary selector and is removed if there is html id attribute on the same line.

*Example:*
```` Slim
div #myId => <div id="myId"></div>
div #myId id=myId2 => <div id="myId2"></div>
````

##Data selector
Data selectors are not synchronized with the same attribute written in html. 

*Example:*
```` Slim
div -myData=someData => <div data-myData=someData></div>
div -myData='Some data' => <div data-myData='Some data'></div>
div -myData="Some data" => <div data-myData="Some data"></div>
````