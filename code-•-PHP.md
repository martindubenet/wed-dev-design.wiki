Very basic PHP stuff that I keep on forgetting after a while...

## Shorthands

| Original (long) | Shorthand |
| --- | --- |
| `<?php echo( `$my_var` ); ?>` | `<?=` $my_var `?>` |

## Conditions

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