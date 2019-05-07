# Razor.101

* [Introduction to Razor framework](https://weblogs.asp.net/scottgu/introducing-razor)
* [Razor reserved keywords](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-2.2#razor-reserved-keywords)

# Coding Tips and Tricks

Remembering what I once knew ;)

## Conditional statements

### IF inline

`@(varName ? "ifTrue_thisString" : "orElse_thatString" )`

`@Html.Raw(varName ? "<i class="fas thumbs-up"></i>" : "<i class="fas thumbs-down"></i>")`

`<* class="@(ViewBag.Theme == null ? "ourTheme" : "sponsoredTheme")">`...`</*>`

### IF + ELSE block

    @if (varName) {
        <code class="ifTrue">thisHTML</code>
    }
    else
    {
        <code class="orElse">thatHTML</code>
    }
