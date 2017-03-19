Macros in Macdom are "prearranged code". All default macros are in the *CoreMacros.php* in the *Macros* folder. If you want to add your own macro, you can add another via [function](https://github.com/Machy8/Macdom/wiki/Customization#macros).

## Default macros

| Input                         | Output                                                             |
|-------------------------------|--------------------------------------------------------------------|
| !5                            | \<!DOCTYPE html>                                                   |
| !DOCTYPE html                 | \<!DOCTYPE html>                                                   |
| charset utf-8                 | \<meta charset="utf-8">                                            |
| utf-8                         | \<meta charset="utf-8">                                            |
| keywords keyword1, keyword2   | \<meta name="Keywords" content="keyword1, keyword2">               |
| description Short description | \<meta name="Description" content="Short description">             |
| author Vladimír Macháček      | \<meta name="Author" content="Vladimír Macháček">                  |
| viewport width=device-width   | \<meta name="viewport" content="width=device-width">               |
| index-follow                  | \<meta name="robots" content="index, follow">                      |
| no-index-follow               | \<meta name="robots" content="noindex, nofollow">                  |
| fb title Short title          | \<meta property="og:title" content="Short title">                  |
| tw creator @8machy            | \<meta name="twitter:creator" content="8machy">                    |
| css path/to/style.css         | \<link rel="stylesheet" type="text/css" href="path/to/style.css">  |
| favicon favicon.ico           | \<link rel="shortcut icon" href="favicon.ico">                     |
| js somescript.js              | \<script type="text/javascript" src="somescript.js"></script>      |
| js-async somescript.js        | \<script type="text/javascript" src="somescript.js" async></script>|
| // Inline comment here        | \<!-- Inline comment here -->                                      |
| /* Openning html comment      | \<!--                                                              |
| */ Closing html comment       | \-->                                                               |

Se an [example](https://github.com/Machy8/Macdom/wiki#sample) of how to use them on homepage.