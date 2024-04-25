&#91;&nbsp; [Localize text language strings](/martindubenet/wed-dev-design/wiki/code-•-Localize-text-language-strings-for-a11y-internationalization)  &nbsp;&#93;&#91;&nbsp; [Common UI strings](/martindubenet/contents/wiki/translation-•-Common-UI-strings-•-en_CA-—-fr_CA-—-fr_FR)  &nbsp;&#93;&#91;&nbsp; _Script languages syntaxes_  &nbsp;&#93;

# Script languages syntaxes

&nbsp;

## Common MVCs

Useful for doing fast « Search & Replace » actions in a temples page.

| Platform | Opening/Closing tags | Conditions | Multi conditions | Shorthand conditions | Comments |
| --- | :---: | :---: | :---: | :---: | :---: |
| Mustache templating | `{{` `}}`
| Djanco | `{{` `}}` | if, elsif, else, endif | and, or || `<!--` `-->` |
| C# Razor.CSHTML | `@(` `)` || == | `"#= Value ? 'True_String' : 'False_String' #"`<br>—<br>`@(ViewBag.Value ? "True_String" : "False_String")` | `@*` `*@` |
| C# Kentico portal engine ASCX | `{%` `#%}` | if, elseif, else, end | # || `@*` `*@` |
| PHP | `<?php`, `<?=` `?>` |||| `/*` `*/` |
| PHP Silex or Symfony ||||| `/*` `*/` |
| VueJS | `{{` `}}`, `@click=""`,<br>`return this.key;` | `:prop`, `:class="{ css-class: vueParameter }"`, `v-if` `v-else`


&nbsp;

&nbsp;

