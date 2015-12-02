All customizations must be done before compilation. See an example below.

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
````
indentMethod(3);
````
##Spaces per indent
* **fn:** spacesPerIndent
* **parameters:** number of spaces per indent
````
spacesPerIndent(4)
````
#Example
````
...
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
  ->indentMethod(1);
$template->getLatte()->setLoader($macdom);
...
````