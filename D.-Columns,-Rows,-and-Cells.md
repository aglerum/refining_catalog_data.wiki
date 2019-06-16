# Manipulating Columns, Rows, and Cells in OpenRefine

## Creating Indexes

### Record Index

These steps assume that the record's unique identifier (e.g. bib number) is only present in the first row of the record. Otherwise, if identifier is present in every row, then the data set cannot be interpreted as rows.

If the record's unique identifier (e.g. bib number) is only present in the first row of the record, then blank down that column by going to **Edit cells>Transform...>Blank down**.

These instructions are based on a project created by importing marc_data_reformatted.tsv.

1. If not so already, move the identifier column to the beginning by going to **Edit columns>Move column to beginning**.
2. Change the _Show as:_ mode to **record**. 
3. In the identifier column, go to **Edit columns>Add a column based on this column...* and give the column a name (such as record_index).
3. Enter this GREL: `row.record.index`

### Row index

Verify the project is in _Show as:_ **rows** mode.

1. Add a column based on this column... and give the column a name (such as rows_index).
2. Enter this GREL:

`rowIndex+1`

## Faceting
* Facet by Text


* Common facets	
* Custom Facets

## Adding columns
* New data
* Derived data “based on”

## Adding rows

OpenRefine does not have a specific function for adding rows, but rows can be added following these steps.

In a cell of any of the columns, but preferably the first or last for convenience, enter delimiters and placeholders for the new rows. In this example, the delimiter is `$`.

_Original cell values_

`Online resource`

_Edited cell values_

`Online resource$Media$Print`

## Editing data
* Tranformations
* Common transforms
* Custom transforms