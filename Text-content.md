**Two options**

* On the same line as the tag is => good for a short text => text in a link
* On the next nested line => long text => paragraph in an article

You can also combine those options. The text will be connected with a space automatically. If there is a special character (- _ : | / \ +) on the line or if the tag is being connected to the text then the space will not be added.

*Example:*
```
b Bold
p
    Lorem ipsum dolor sit amet, consectetur adipiscing elit...
div Number
    one
div Lorem
    ipsum
    dolor
    sit
    amet
div Lorem-
    ipsum
    dolor-
    sit
    /amet
```

*Result:*
```
<b>Bold</b>
<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit...</p>
<div>Number one</div>
<div>Lorem ipsum dolor sit amet</div>
<div>Lorem-ipsum dolor-sit/amet</div>
```