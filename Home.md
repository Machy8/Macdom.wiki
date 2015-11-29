**Upcoming documentation for v1.1**

#About
Macdom for Nette is preprocessor for Latte templates working like a filter.

##Try it!
* Forget on close tags, use levels
* Create your code more clearer by using quick attributes
* Save your time by using macros
* Minifie your code with replicator
* Use shortcuts for tags and attributes
* Define class by dot and id by hash
* Write a text wherever you want

##Sample
*(For upcoming v1.1)*

    !5
    html
	    head
		    utf-8
		    viewport $width=device-width
		    favicon ${$basePath}/favicon.ico;
		    title Nette web
	    body
		    h1 #title .titles .main-title Hello world
		    nav
			    @ a $http://www.[@].com $blank Link on -
			    [google] Google
			    [yahoo] Yahoo
			    [github] Github	
		    div #wrapper
			    {include content}
		    {block scripts}
		    js-async http://www.nette.github.io/resources/js/netteForms.min.js
		    {/block}
###Result
    <!DOCTYPE html>
    <html>
		<head>
			<meta charset="utf-8">
			<meta content="width=device-width" name="viewport">
			<link rel="shortcut icon" href="/test/www/favicon.ico">
			<title>Nette web</title>
		</head>
		<body>
			<h1 id="title" class="titles main-title">Hello world</h1>
			<nav>
				<a target="blank" href="http://www.google.com">Link on - Google</a>
				<a target="blank" href="http://www.yahoo.com">Link on - Yahoo</a>
				<a target="blank" href="http://www.github.com">Link on - Github</a>
			</nav>
			<div id="wrapper">
				Content from template
			</div>
			<script async="" type="text/javascript" src="http://www.nette.github.io/resources/js/netteForms.min.js"></script>
		</body>
	</html>
        