## Example GREL Snippets for Faceting Columns in OpenRefine

_Note:_ The `isNotNull()` control limits the expression to only cells that are not NULL.

### Contains Numbers

The match() function uses RegEx in between two forward slashes to match with the column's value.

`value.match(/REGEX-GOES-HERE/)`

`isNotNull(value.match(/.*(\d).*/))`

### Value Starts with String

`isNotNull(value.match(/^Title from.*/))`

OR

`isNotNull(startsWith(value, "Title from"))`

### String within Value

Replace STRING with the text string you wish to facet.

`isNotNull(value.match(/.*(STRING).*/))`

### One Value or Another

This is useful for collocating similar values. In this example, Print and Media are both physical resources, so other columns could be edited on the basis on the **true** facet being physical resources

`or(value =="Print",value =="Media")`

### Count Occurrences of Characters

Replace CHARACTERS with the characters or text string you wish to facet by count.

`value.split('CHARACTERS').length()-1`

### Facet by Facet Count

Facet the column's value on "value" for column "Formats".

`facetCount(value, "value", "Formats")`
