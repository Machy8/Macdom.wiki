**Two options**

* On the same line as the tag is => good for a short text => text in a link
* On the next nested line => long text => paragraph in an article

You can also combine those options. The text will be connected with a space automatically. If there is a special character (- _ : | / \ +) on the line or if the tag is being connected to the text then the space will not be added.

*Example:*
```
// 1
b Bold

// 2
b
  bold

// 3
span <b>Bold</b>

// 4
span
  <b>Bold</b>

// 5
span Some <b>bold</b> text.

// 6
span Some
  <b>bold</b>
  text.
```

*Result:*
```
// 1. & 2.
<b>Bold</b>

// 3. & 4.
<span>
  <b>Bold</b>
</span>

// 5. & 6.
<span>
  Some
  <b>bold</b>
  text.
</span>
```