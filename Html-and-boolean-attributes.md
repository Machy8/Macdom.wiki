##Html attributes
Html attributes are the same as in html. Class attributes are synchronized with short selectors (.class).

```` Slim
div id=myId => <div id=myId></div>
div id='myId' => <div id='myId'></div>
div id="myId" => <div id="myId"></div>
div class=myClass .myClass2 => <div class="myClass myClass2"></div>
````

##Boolean attributes 
Boolean attributes are the same as in normal html. You can add another boolean attributes via [function](https://github.com/Machy8/Macdom-for-Nette/wiki/Customization#boolean-attributes).
```` Slim
input $text disabled readonly => <input type="text" disabled readonly>
````