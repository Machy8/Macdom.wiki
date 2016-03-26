**Two options**

* On the same line as the tag is => good for a short text => text in a link
* On the next nested line => long text => paragraph in an article

You can also combine those options. The text will be connected with a space automatically. If there is a special character (- _ : | / \ +) on the line or if the tag is being connected to the text then the space will not be added.

*Example:*
```
b Bold

b
  bold

span <b>Bold</b>

span
  <b>Bold</b>

span Some <b>bold</b> text.

span Some
  <b>bold</b>
  text.
```

*Result:*
```
<b>Bold</b>

<b>Bold</b>

<span>
</span>

```