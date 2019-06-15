# Manipulating Data in OpenRefine

## Importing data

### Delimited files: CSV, TSV, DSV

Since OpenRefine data is formatted as a tabular flat file, importing other tabular flat file, such as delimited files, is preferable especially when the files are large.

1. In OpenRefine's left hand Main Menu, click on **Create Project**.
2. Under _Get data from_ **This Computer**, click _Choose Files_.
3. Click **Next**.
4. Examine the preview to verify that the data has parsed correctly.
Click **Create Project**.

### Excel

Excel data is also tabular, but the file includes style parameters in addition to the data values. This isn't an issue unless the file is too large for OpenRefine to import.

The steps are exactly the same as above.

1. In OpenRefine's left hand Main Menu, click on **Create Project**.
2. Under _Get data from_ **This Computer**, click _Choose Files_.
3. Click **Next**.
4. Examine the preview to verify that the data has parsed correctly.
Click **Create Project**.

### MARC

It is possible to import MARC into OpenRefine using XX in MarcEdit. This could be useful if the edits needed to be done programmatically outside of the capabilities of MarcEdit.

1. In the MarcEdit main menu, go to **Tools>OpenRefine>Export Data To**.
2. For the **Source File**, navigate to a `.mrc` or `.mrk` file.
3. For the **Save File**, choose the folder and name the save file as `.tsv` or `.json`. 
4. Click **Process**.

### XML, including MARCXML

_Reformatting XML_
1. Facet by blank.
1. Remove matching rows.
1. Remove/Reorder Columns.

## Faceting
* Facet by Text
* Common facets	
* Custom Facets
* Delete faceted rows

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