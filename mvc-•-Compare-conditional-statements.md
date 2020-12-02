# MVC syntaxes

Useful for doing fast « Search & Replace » actions in a temples page.

| Platform | Opening/Closing tags | Conditions | Multi conditions | Shorthand conditions | Comments |
| --- | :---: | :---: | :---: | :---: | :---: |
| Djanco, templating Python.html | `{{` `}}` | if, elsif, else, endif | and, or || `<!--` `-->` |
| C# Razor.CSHTML | `@(` `)` || == | `"#= Value ? 'True_String' : 'False_String' #"`<br>—<br>`@(ViewBag.Value ? "True_String" : "False_String")` | `@*` `*@` |
| C# Kentico portal engine ASCX | `{%` `#%}` | if, elseif, else, end | # || `@*` `*@` |
| PHP | `<?php`, `<?=` `?>` |||| `/*` `*/` |
| PHP Silex or Symfony ||||| `/*` `*/` |

