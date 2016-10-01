Indenting in Macdom is used to define whether the tag is nested in another or not.

##Defining levels
**Three methods**

1. Spaces
2. Tabulators
3. Combined - default

When you want to use only tabulators or spaces or change the number of *spaces per indent* you can set it via [function](https://github.com/Machy8/Macdom-for-Nette/wiki/Customization#indent-method).

###Spaces
Is better to set the number of *spaces per indent* as you have setted in your editor. In Macdom, this number specifies the number of spaces that are equal to one level. Default value is 4. That means that *4 spaces = one level, 8 spaces = 2 levels, 12 spaces = 3 levels etc*.

*Example:*
```` Slim
div (0 spaces)
  div (4 spaces)
    div (8 spaces)
````
###Tabulators
Just set the number of the *indent method* to *2* and use only tabulators in your editor. Macdom will not use spaces to define a level. In this method *1 tabulator = 1 level*.

*Example:*
```` Slim
div (0 tabulators)
  div (1 tabulators)
    div (2 tabulators)
````
###Combined
This method is combination of those previous. The number for *indent method* is *3* and it uses the combination of spaces and tabulators in one document to define a level. 
I recommend to set the number of *tabulator length* in your editor twice bigger than the *spaces per indent*. That means *4 spaces = 1 level*, *one tabulator = 8 spaces = 2 levels*.

*Example:*
```` Slim
div (0 spaces + 0 tabulators)
  div (4 spaces + 0 tabulators)
    div (0 spaces + 1 tabulator)
      div (4 spaces + 1 tabulator)
        div (0 spaces + 2 tabulators)
          div (4 spaces + 2 tabulators)
````