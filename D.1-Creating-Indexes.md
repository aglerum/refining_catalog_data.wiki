## Creating Indexes Record and Row Indexes

### Record Index

The record's unique identifier (e.g. bib number) should only be present in the first column of the record. Otherwise, if identifier is present in every row, then the data set cannot be interpreted as a record. To be interpreted as a record, the identifier column must be at the first column position and the subsequent cells in that column must be blank for each record.



If the record's unique identifier (e.g. bib number) is only present in the first row of the record, then blank down that column by going to **Edit cells>Transform...>Blank down**.

These instructions are based on a project created by importing marc_data_reformatted.tsv.

1. If not so already, move the identifier column to the beginning by going to **Edit columns>Move column to beginning**.
2. Change the _Show as:_ mode to **record**. 
3. In the identifier column, **Edit column>Add a column based on this column...** and name the new column **record_index**.
3. Enter this GREL: `row.record.index`

### Row index

Verify the project is in _Show as:_ **rows** mode.

1. Add a column based on this column... and give the column a name (such as rows_index).
2. Enter this GREL:

`rowIndex+1`