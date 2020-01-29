Very basic PHP stuff that I keep on forgetting after a while...

## Shorthands

| Original (long) | Shorthand |
| --- | --- |
| `<?php echo( `$my_var` ); ?>` | `<?=` $my_var `?>` |

## Json

### Read external dataset from Json file : `file_get_contents`

```
$string = file_get_contents("../any_path/file.json");
```

## Logics

### If a var exist and is NOT empty : « `!` + `empty` »

This is fundamentally a negative check so in order to use it you need to add the negation « `!` » as prefex to make it positive.

In the following example

```
<?php
if (!empty( $var1 )) {
	echo '<code>' . $var2 . '</code>';
}
?>
```