## Transposing Data in OpenRefine

### Joining Multiple Cells in a Record

This process should be performed in **Row** mode.

_Original_

|Record|Formats|
|---|---|
|1|Online resource|
| |Media|
| |Print|

1. For the column with multiple cells within a records (i.e. the Formats column), go to **Edit cells > Join multi-valued cells**.
2. Enter a semicolon (`;`) for the separator.
3. Click **OK**.

_Result_

|Record|Formats|
|---|---|
|1|Online resource;Media;Print |
| | |
| | |

The empty rows can be deleted.

_Final_

|Record|Formats|
|---|---|
|1|Online resource;Media;Print |

## Split Multi-valued Cell

This process does the opposite-- It splits cells with multiple values separated by a delimiter into a new row of the same record.

This process should be performed in **Row** mode.

With the project `Show as:` set to `Records`, go to the dropdown menu of the column with joined values.

_Original_

|Record|Formats|
|---|---|
|1|Online resource;Media;Print |

1. For the column with joined cells (i.e. the Formats column), go to **Edit cells>Split multi-valued cells**.
2. Verify **by separator** is checked.
3. Enter a semicolon (`;`) as the separator.
3. Click **OK**.

_Result_

|Record|Formats|
|---|---|
|1|Online resource|
| |Media|
| |Print|

### Transposing Multiple Columns into One Column

Perhaps you wish to transpose multiple columns into one column. There are two methods available for this. One method creates two columns, a key column for containing the original columns' names, and a value column for containing the original cells' values. The other method creates one column with values that can optionally be prepended by the original columns name. In both cases, it is often necessary to check _Fill down in other columns_.

This process should be performed in **Row** mode.

#### Method 1: Transpose into two columns

_Original_

|Record|Location|Formats|
|---|---|---|
|1|Main|Print|
|2|Main|Media|
|3|Medical|Online resource|

1. For the first column to be transposed, go to **Transpose cells across columns into rows...**
2. In the _To Column_, select the last column that is part of the transposition.
3. Select the radio button for _Two new columns_.
4. Add names to the _Key Column_ and _Values Column_.
5. Verify _Ignore blank cells_ is checked (default).
6. Check _Fill down in other columns_.

[transpose1.jpg]

_Method 1 Result_

|Record|Category|Values|
|---|---|---|
|1|Location|Main|
|1|Formats|Print|
|2|Location|Main|
|2|Formats|Media|
|3|Location|Medical|
|3|Formats|Online resource|

#### Method 2: Transpose into one column

1. For the first column to be transposed, go to **Transpose cells across columns into rows...**
2. In the _To Column_, select the last column that is part of the transposition.
3. Select the radio button for _One column_.
4. Enter a name for the _One column_.
5. Check _prepend the original column's name to each cell followed by _`:`_ before the cell's value_. (Optional)
5. Verify _Ignore blank cells_ is checked (default).
6. Check _Fill down in other columns_.

[transpose2.jpg]

_Method 2 Result_

|Record|Categories|
|---|---|
|1|Location:Main|
|1|Formats:Print|
|2|Location:Main|
|2|Formats:Media|
|3|Location:Medical|
|3|Formats:Online resource|

### Transposing Rows into Columns

There are also two methods for this transposing rows to columns. One method splits the row into a specified number of columns. The other method creates columns from values that are not delimited. The rows are transposed into columns for each index in the record. For example, the first row in the record is transformed into a column for row 1, the second row in the record is transformed into a column for row 2, etc. 

#### Method 1: Transposing Rows into a Specified Number of Columns

_Original_

|Record|Categories|
|---|---|
|1|Location:Main|
|1|Formats:Print|
|2|Location:Main|
|2|Formats:Media|
|3|Location:Medical|
|3|Formats:Online resource|

1. For the first column to be transposed, go to **Transpose cells in rows into columns ...**
2. Enter a number for _How many rows to transpose?_
3. Click **OK**.

_Method 1 Result: Two columns_

|Record|Categories1|Categories2|
|---|---|---|
|1|Location:Main|Formats:Print|
|1| | |
|2|Location:Main|Formats:Media|
|2| | |
|3|Location:Medical|Formats:Online resource|
|3| | |

_Method 1 Result: Three columns_

|Record|Categories1|Categories2|Categories3|
|---|---|---|---|
|1|Location:Main|Formats:Print|Location:Main|
|1| | | |
|2| | | |
|2|Formats:Media|Location:Medical|Formats:Online resource|
|3| | | |
|3| | | |


#### Method 2: Transposing Rows with Non-delimited Values into Columns

_Original_

|Record|Formats|
|---|---|
|1|Online resource|
| |Media|
| |Print|
|2|Print|
| |Microform|
| |Media|

1. For the column that has the Add a column based on that new column using this GREL: `row.record.cells["NAME-OF-COLUMN-TO-TRANSPOSE"].value[0]` for Row Index 1 of the record; `row.record.cells["NAME-OF-COLUMN-TO-TRANSPOSE"].value[1]` for Row Index 2 of the record, etc.
2. Blank down the first, i.e. index column
3. Facet by blank
4. Remove matching rows

[transpose3.jpg]

_Result_

|Record|Formats|Format1|Format2|Format3|
|---|---|---|---|---|
|1|Online resource|Online resource|Media|Print|
| |Media| | | |
| |Print| | | |

Record rows 2 and 3 can now be deleted.

_Final_

|Record|Formats|Format1|Format2|Format3|
|---|---|---|---|---|
|1|Online resource|Online resource|Media|Print|