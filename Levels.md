Levels in Macdom are used to define if the tag is nested into another or not.

##Defining levels
**Three methods**

1. Spaces
2. Tabulators
3. Combined - default

When you want to use for example only spaces or tabulators, set the number of the constant **INDENT_METHOD** in 
the **Compiler.php** to 1 for spaces or 2 for tabulators.

###Spaces
Is important to set the number of the constant **SPACES_PER_INDENT** (also in the compiler.php) to the same number as you have in your editor for **spaces per indent** and use only spaces in your editor (Macdom will not use tabulators to define a level). In Macdom, this number specifies the number of spaces that are equal to one level. Default value is 4. That means that 4 spaces = one level, 8 spaces = 2 levels, 12 spaces = 3 levels etc.

*Example:*

	div (0 spaces)
		div (4 spaces)
			div (8 spaces)

###Tabulators
Just set the number of the constant **INDENT_METHOD** to **2** and use only tabulators in your editor. Macdom will not use spaces to define a level. In this method *1 tabulator = 1 level*.

*Example:*

	div (0 tabulators)
		div (1 tabulators)
			div (2 tabulators)


###Combined
This method is combination of those previous. The number for **INDENT_METHOD** is **3** and it uses the combination of spaces and tabulators in one document to define a level. 
Important is to set the number of **tabulator length** in your editor twice bigger than the **spaces per indent**. That means **4 spaces = 1 level**, **one tabulator = 8 spaces = 2 levels**.

*Example:*

	div (0 spaces + 0 tabulators)
	    div (4 spaces + 0 tabulators)
			div (0 spaces + 1 tabulator)
				div (4 spaces + 1 tabulator)
					div (0 spaces + 2 tabulators)
						div (4 spaces + 2 tabulators)
