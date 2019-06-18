## Records vs. Rows

### Records

OpenRefine data can be displayed as records or as rows. Sometime the difference is subtle, but it can be significant depending on how the data is to be manipulated.

The record's unique identifier (e.g. bib number) must only be present in the first column of the record. Otherwise, if identifier is present in every row, the data set is interpreted as rows and not as a record. To be interpreted as a record, the identifier column must be at the first column position and the subsequent cells in that column must be blank for each record.

If the record's unique identifier is present in more than the first row of the record, then blank down that column by going to **Edit cells>Transform...>Blank down**.

![image of OpenRefine data in record mode](https://github.com/aglerum/refining_catalog_data/blob/master/Screenshots/records.jpg)

### Rows

Rows on the other hand, do not have any stipulations on the order of columns or whether information is repeated in subsequent cells.

![image of OpenRefine data in row mode](https://github.com/aglerum/refining_catalog_data/blob/master/Screenshots/rows.jpg)

## Creating Record and Row Indexes

### Record Index

For an example, create a project by importing `marc_data_reformatted.tsv`. In that data set, **bib_num** would be the identifier column.

If not so already, verify that the identifier values not repeated in subsequent rows and that the _Show as:_ mode is 

1. In the identifier column, go to **Edit column>Add a column based on this column...** and name the new column something like **record_index**.
2. Enter this GREL: `row.record.index`

### Row index

Verify that the _Show as:_ mode is **rows**. 

1. In the identifier column, go to **Edit column>Add a column based on this column...** and name the new column something like **row_index**.
2. Enter this GREL: `rowIndex+1`.

## Deleting Rows

1. In the **All** column, go to **Edit rows>Remove all matching rows**.

## Adding rows

Work In Process!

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