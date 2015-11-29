Two options
* For short values or values without spaces use *$attributeValue*.
* For long values like text in a placeholder use *$attribute value;* (closed by a semicolon).

The number and order of quick attributes is given by settings in the *ElementsSettings.php* in the *Elements* folder. Please feel free to modify the settings.

For example an *a* tag:
```
qkAttributes: ['href', 'target', 'role'] => a $www.google.com $blank Text parameter
qkAttributes: ['target', 'href', 'role'] => a $blank $www.google.com Text parameter
```
If you want to add for example only the third attribute you can write it like this:
```
a $null $null $button Just a button
```
or use the index of the attribute:
```
a 3$button Just a button
```
Is posible to combine those options:
```
input $text 3$Placeholder here;
```