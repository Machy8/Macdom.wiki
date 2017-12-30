# About
Macdom is an HTML preprocessor that works like a filter so you can use it in any template engine and implement it into already existing project.

## Try it!
* Forget on close tags and brackets => use levels
* Use shortcuts for class, id and data attributes
* Write text wherever you want and however you want
* Try something extra
 * Use quick attributes for the most common attributes
 * Explore and use macros
 * Write your code more flexible with replicator

## Sample
```` Slim
!5
html
	head
		utf-8
		viewport
		favicon includes/favicon.ico
		title Macdom example
	body
		h1 #title .titles .main-title Hello world
		nav
			@ a $http://www.[@].com $blank Link on -
			[google] .first-link Google
			[yahoo] Yahoo
			[github] Github	
		div #wrapper Some text <b>here</b>.
		https://www.code.jquery.com/jquery-1.12.0.min.js async
````
### Result
```` html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8">
		<meta content="width=device-width" name="viewport">
		<link rel="shortcut icon" href="includes/favicon.ico">
		<title>Macdom example</title>
	</head>
	<body>
		<h1 id="title" class="titles main-title">Hello world</h1>
		<nav>
			<a target="blank" href="http://www.google.com" class="first-link">Link on - Google</a>
			<a target="blank" href="http://www.yahoo.com">Link on - Yahoo</a>
			<a target="blank" href="http://www.github.com">Link on - Github</a>
		</nav>
		<div id="wrapper">
			Some text <b>here</b>.
		</div>
		<script async="" type="text/javascript" src="https://www.code.jquery.com/jquery-1.12.0.min.js"></script>
	</body>
</html>
````