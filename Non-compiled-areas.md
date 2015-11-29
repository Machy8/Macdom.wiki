Non-compiled areas are places where we dont want to compile the code.

##Skip tag
Skip tags are used on places, where we dont want to compile the code. The skip tag cannot be in another skip tag. You can change the name of this tag in the *Compiler.php* class.

    SKIP
      content is not being compiled
    /SKIP

##Default ignored areas
* Style
* Script
* Php

Is possible to add another area in the *Compiler.php* on the end of the file in the *detectNoCompileArea* function.

Following rules applies for all ignored areas. Style tag is used only as an example.

	// Not skipped
	<head><style>...</style></head>

	// Not skipped
	<head>
		<style>...</style>
	</head>

	// Skipped 
	<head>
		<style>
		...
		</style>
	</head>
