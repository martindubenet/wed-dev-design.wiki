# Razor.101

* [Introduction to Razor framework](https://weblogs.asp.net/scottgu/introducing-razor)
* [Razor reserved keywords](https://docs.microsoft.com/en-us/aspnet/core/mvc/views/razor?view=aspnetcore-2.2#razor-reserved-keywords)

# Coding Tips and Tricks

Remembering what I once knew ;)

## Conditional statements

### IF inline

`class="@(varName ? "ifTrue_thisClass" : "orElse_thatClass" )"`

### IF + ELSE block

    @if (varName) {
        <code class="ifTrue">thisHTML</code>
    }
    else
    {
        <code class="orElse">thatHTML</code>
    }
