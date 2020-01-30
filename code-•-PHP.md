Very basic PHP stuff that I keep on forgetting after a while...

## Shorthands

| Original (long) | Shorthand |
| --- | --- |
| `<?php echo( `$my_var` ); ?>` | `<?=` $my_var `?>` |

## Tips

Return and start on a new line. (_this requires double quotes characters_)
```
echo "\r\n";
```

## Logics

### If a var exist and is « NOT empty » : « `!` + `empty` »

This is fundamentally a negative check so in order to use it you need to add the negation « `!` » as prefex to make it positive.

In the following example

```
<?php
if (!empty( $var1 )) {
	echo '<code>' . $var2 . '</code>';
}
?>
```

### Read external dataset from Json file

This works fine for a simple single level of data

```
$jsonFile 	= utf8_encode( file_get_contents( "../any_path/file.json" ) );
// Decode JSON data as a PHP associative array
$phpArray	= json_decode($jsonFile, true);

// Loop through the associative array of a multi-level Json data node
foreach( $phpArray as $loopedWithinSquareBracketItem ) {
	echo '<dt>'
		.$phpArray["unlooping_jsonNode"]. 
		'</dt><dd>'
		.$loopedWithinSquareBracketItem["parentContainer_jsonNode"]["childData_jsonNode"].
		'</dt>';
}
```