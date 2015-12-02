Macros in Macdom are "prearranged code". All macros are in the *CoreMacros.php* in the *Macros* folder. Please feel free to add your own.

##How to add your own macro

First parameter of the function *addMacro* is the name of the function. The second parameter is the macro selector.

Prefix for all macro functions is *macro* and this function have only one optional parameter and that is *$line*. It is the rest of the content of the actual compiled line after macro selector. See the example below. 

    $this->addMacro(functionName, nameInTemplate);

    public function macroFunctionName ($line)
    {
        // Some process here
        return $something;
    }

You can also add your macro via [function](https://github.com/Machy8/Macdom-for-Nette/wiki/Customization#macros).

##Example with a link tag:

*CoreMacros.php:*

    $this->addMacro('css', 'css');

    public function macroCss ($line)
    {
        return '<link rel="stylesheet" type="text/css" href="'.$line.'">';
    }

*Temp.latte:*

    css style.css

*Result:*

    <link rel="stylesheet" type="text/css" href="style.css">