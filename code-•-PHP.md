Very basic PHP stuff that I keep on forgetting after a while...

## Shorthands

| Original (long) | Shorthand |
| --- | --- |
| `<?php echo( `$my_var` ); ?>` | `<?=` $my_var `?>` |

## Conditions

### If a var exist and is NOT empty

This is fundamentally a negative check so in order to use it you need to add the negation « `!` + `empty` ».

In the following example

```
<?php
if (!empty( $var1 )) {
	echo '<code>' . $var2 . '</code>';
}
?>
```