Two options
* For short values or values without spaces use *$attributeValue*
* For long values like text in a placeholder use *$attribute value;* (closed by a semicolon)

The number and order of quick attributes is given by settings in the *ElementsSettings.php* in the *Elements* folder. You can can the settings via [method](https://github.com/Machy8/Macdom/wiki/Customization#elements).

## Default settings for each element

| Element  | Attributes                      |
|----------|---------------------------------|
| a        | href, target, role              |
| abbr     | title                           |
| audio    | src                             |
| base     | href                            |
| bdo      | dir                             |
| button   | type, value                     |
| canvas   | width, height                   |
| col      | span                            |
| data     | value                           |
| embed    | src, type, width, height        |
| form     | method                          |
| html     | lang                            |
| iframe   | src, frameborder, width, height |
| img      | src, alt                        |
| input    | type, value, placeholder        |
| label    | for                             |
| link     | href, rel, title                |
| meta     | name, content                   |
| object   | data, type                      |
| ol       | type, start, reversed           |
| optgroup | label                           |
| option   | value                           |
| param    | name, value                     |
| progress | value, max                      |
| q        | cite                            |
| script   | src, type                       |
| source   | src, type                       |
| style    | type                            |
| td       | rowspan, colspan                |
| textarea | placeholder                     |
| track    | src, srclang, kind              |
| menu     | type, label                     |
| menuitem | type                            |

## Example with "a" tag

```
qkAttributes: ['href', 'target', 'role'] => a $www.google.com $blank Text parameter
qkAttributes: ['target', 'href', 'role'] => a $blank $www.google.com Text parameter
```
If you want to add for example only the third attribute you can write it like this:
``` Slim
a $null $null $button Just a button
```
or use the index of the attribute:
``` Slim
a 3$button Just a button
```
Is posible to combine those options:
``` Slim
input $text 3$Placeholder here;
```