All customizations must be set before the compilation starts. See an example below.

##Elements
* **fn:** addElements
* **parameters:** array with elements
 * **possible keys:** qkAttributes [], unpaired
````
addElements([
   'svg' => [
      'qkAttributes' => ['width', 'height']
   ],
   'element2',
   'element3' => [
       'unpaired',
       'qkAttributes' => ['width', 'height']
   ]
]);
````

##Boolean attributes
* **name:** addBooleanAttributes
* **parameters:** array with attributes
````
addBooleanAttributes([
    'disabled', 'readonly' ...
])
````
##Macros
* **fn:** addMacro
* **parameters:** macroId, function
````
addMacro('title1', function($line){
    return '<h1>'.$line.'</h1>';
});
````
##Indent method
* **fn:** indentMethod
* **parameters:** id of the method
 * **posible keys:** 1 - only spaces, 2 only tabulators, 3 combined (default)
````
indentMethod(3);
````
##Spaces per indent
* **fn:** spacesPerIndent
* **parameters:** number of spaces per indent (4 is the default number)
````
spacesPerIndent(4)
````
##Code compression
* **name:** compressCode
* **parameters:** optional boolean

````
compressCode() // the code will be compressed
compressCode(TRUE) // the code will be compressed
compressCode(FALSE) // the code will NOT be compressed
````
#Example
````
$macdom = new \Machy8\Macdom\Loader;
$macdom->addElements([
   'svg' => [
      'qkAttributes' => ['width', 'height']
   ],
   'element2',
   'element3' => [
       'unpaired',
       'qkAttributes' => ['width', 'height']
   ]
])->addBooleanAttributes([
    'disabled', 'readonly'
])->spacesPerIndent(4)
  ->indentMethod(1)
  ->compressCode();
````