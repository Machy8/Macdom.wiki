All customizations must be set before the compilation starts.

**Examples:**
```` PHP
$m = new new \Machy8\Macdom\Loaders\Loader;

// Add boolean attributes
$m->setup->addBooleanAttributes = 'first second third';

// Add elements with settings
$m->setup->addElements = [
	'elementyx',	
	'svg' => [
		'qkAttributes' => ['width', 'height']
	],
	'elementxy' => [
		'unpaired',
		'qkAttributes' => ['data-somedata']
	]
];

// Add Macros
$inputFunction = function ($line) {
	return '<input type="password" data-user="' . $line . '" placeholder="New password">';
};
$m->setup->addMacros = [
	'title1' => function ($line) {
		return '<h1>' . $line . '</h1>';
	},
	'passwordInput' => $inputFunction
];

// Boolean attributes with value => disabled="disabled"
$m->setup->booleansWithValue = TRUE;

// Change quick attributes
$m->setup->changeQkAttributes = [
	'a' => [
		'target' => 'href',
		'href' => 'target',
	]
];

$m->setup->changeQkAttributes = [
	'a' => [
		'target' => NULL,
		'href' => NULL
	]
];

// Close self-closing tags => <input />
$m->setup->closeSelfClosingTags = TRUE;

// Compress compiled code
$m->setup->compressCode = TRUE;

// Finall code indentation character
$m->setup->finallCodeIndentation = "spaces";

// Indent method you will use in code 1 = spaces, 2 = tabulators, 3 = combined
$m->setup->indentMethod = 2;

// No-compile/skip areas - regular expression that match a line or the start/end of the line which inner content will not be compiled
$m->setup->ncaRegExpInlineTags = ['\<(?:skipthisarea) *[^>]*\>.*\<\/skipthisarea\>']; // Will not compile the code between <skipthisarea></skipthisarea>
$m->setup->ncaRegExpOpenTags = ['\<(?:skipthisarea) *[^>]*\>']; // Will start the area for <skipthisarea>
$m->setup->ncaCloseTags = ['</skipthisarea>']; // Will end the area for <skipthisarea>

// Prefer xhtml
$m->setup->preferXhtml = TRUE;

// Remove boolean attributes
$m->setup->removeBooleanAttributes = 'disabled required';

// Remove elements
$m->setup->removeElements = 'div a span table';

// Remove macros
$m->setup->removeMacros = '!5 utf-8 js';

// Add elements, that will be skipped
$m->setup->skipElements = 'div a span table';

// Spaces per indent as you have in your editor or you want as one level
$m->setup->spacesPerIndent = 8;

// Switch off the automatical structuring of the html skeleton = html, head, body
$m->setup->structureHtmlSkeleton = FALSE;

$m->compile($someContent);
````