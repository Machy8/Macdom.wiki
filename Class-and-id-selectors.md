Class and id selectors have the same syntax as in CSS.

* id = **#**
* class = **.**

##Class selectors
Class selectors are synchronized with html class attributes.

*Example:*

    div .myClass => <div class="myClass"></div>
    div .myClass .myClass2 => <div class="myClass myClass2"></div>
    div .myClass class=myClass2 => <div class="myClass myClass2"></div>

##Id selector
Id selector is not the primary selector and is removed if there is html id attribute on the same line.

*Example:*

    div #myId => <div id="myId"></div>
    div #myId id=myId2 => <div id="myId2"></div>
