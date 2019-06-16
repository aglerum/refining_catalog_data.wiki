# Manipulating Data in OpenRefine

## [[D.X Facets|D.X Facets]]

### Facet by Text

### Facet by Blank

### Common facets	

### Custom Facets

## [[D.X Adding columns|D.X Adding columns]]

### Add new columns

### Add new columns with data “based on”

## [[D.X Adding rows|D.X Adding rows]]

OpenRefine does not have a specific function for adding rows, but rows can be added following these steps.

In a cell of any of the columns, but preferably the first or last for convenience, enter delimiters and placeholders for the new rows. In this example, the delimiter is `$`.

_Original data

|---|---|
|Record|Formats|
|1|Online resource|

_New data_

|---|---|
|Record|Formats|
|1|Online resource|
|1|Media|
|1|Print|

## [[D.X Transposing Data|D.X Transposing Data]]

## Joining Multiple Cells in a Record

This process should be performed in **Row** mode.

_With Multiple Cells_

|---|---|
|Record|Formats|
|1|Online resource|
| |Media|
| |Print|

1. For the column with multiple cells within a records (i.e. the Formats column), go to **Edit cells > Join multi-valued cells**.
2. Enter a semicolon (`;`) for the separator.
3. Click **OK**.

_With Joined Cells_

|---|---|
|Record|Formats|
|1|Online resource;Media; Print |
| | |
| | |

The empty rows can be deleted.

## Split Multi-valued Cell

This process does the opposite-- It splits cells with multiple values separated by a delimiter into a new row of the same record.

This process should be performed in **Row** mode.

With the project `Show as:` set to `Records`, go to the dropdown menu of the column with joined values.

_With Joined Cells_

|---|---|
|Record|Formats|
|1|Online resource;Media; Print |

1. For the column with joined cells (i.e. the Formats column), go to **Edit cells>Split multi-valued cells**.
2. Verify **by separator** is checked.
3. Enter a semicolon (`;`) as the separator.
3. Click **OK**.

_With Spilt Cells_
|---|---|
|Record|Formats|
|1|Online resource|
| |Media|
| |Print|

## Transposing Multiple Columns into One Column

# IN PROCESS!

Perhaps you wish to transpose multiple columns into one column. There are two methods available for this. One creates columns with names based on the source column, the other creates one

This process should be performed in **Row** mode.

_Original_
|---|---|
|Record|Location|Formats|
|1|Main|Print|
|2|Main|Media|
|3|Medical|Online resource|

## Transposing Rows into Columns

Use **Get multiple rows from a Record row column** to transpose values into columns for each ordinal name, i.e., the first value is transformed into a column for Value1, the second name into a column for Value2, etc. 

1. Add a column based on that new column using this GREL: `row.record.cells["NAME-OF-COLUMN-TO-TRANSPOSE"].value[0]` for Row Index 1 of the record; `row.record.cells["NAME-OF-COLUMN-TO-TRANSPOSE"].value[1]` for Row Index 2 of the record, etc.
2. Blank down the first, i.e. index column
3. Facet by blank
4. Remove matching rows

## Editing data
* Tranformations
* Common transforms
* Custom transforms