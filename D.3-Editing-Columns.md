## Editing Columns

### Split into several columns...

1. Go to **Edit column>Split into several columns...**
2. Enter the delimiter or field length that will parse the column.

### Add column based on this column...

This is a particularly versatile function. 

The new column values can be the value of the column based on (`value`), blank (``), an entered new value (`New value`), or a new value created by a GREL expression (`if(or(value == 'Print',value == 'Media'),'Physical','Electronic')`). 

This last example would be appropriate for a column that contains the values `Print`, `Media`, `Online resources`.

1. Go to **Edit column>Add column based on this column...**
2. Name the new column and enter appropriate GREL.

### Rename this Column

This can be useful for copying the column name.

1. Go to **Edit column>Rename this Column**.

### Removing Column

There are two methods for removing columns.

From the column's pulldown menu:

1. Go to **Edit column>Remove this Column**.

From the **All** column's pulldown menu:

1. Go to **All>Edit columns>Re-order / remove columns**.
2. Drag the columns you wish to remove to the right side _Drop columns here to remove_ pane.

### Moving columns

#### Move column to beginning

1. Go to **Edit column>Move column to beginning**.

#### Move column to end

1. Go to **Edit column>Move column to end**.

#### Move column to left

1. Go to **Edit column>Move column to left**.

#### Move column to right

1. Go to **Edit column>Move column to right**.