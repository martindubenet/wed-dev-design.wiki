# Ressources

> _Add_ `.ToLower` function to your ressource string to print it in lowercase.

```
@Resources.Template.ResourceManager.GetString(String.ToLower())
```

> _Add variables within your_ `.cshtml` _templates._

```
@{ 
    var templateBrand = "#= Brand ? 'Brand' : '' #";
    var templateModel = "#= Model ? 'Model ' : '' #";
}
```

# Kendo

## Kendo UI

### Kendo Grid

> `.Title()` content will be populating the `<thead><tr><th>`_table column heading_`</th></tr></thead>` while the `.ClientTemplate()` wraps it's value within the `<tbody><tr><td>`_table column cell_`</td><tr></tbody>`.

```
c.Template(p => {} )
    .Title( Resources.Template.HeadingString1 + " " + Resources.Template.HeadingString2 )
    .ClientTemplate( "td" );
```