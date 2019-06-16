## Importing files into OpenRefine

### Delimited files: CSV, TSV, DSV

Since OpenRefine manipulates data in a flat, tabular structure, importing other tabular files, such as delimited files, is preferable especially when the files are large.

#### Import Files to Create a Project

1. In OpenRefine's left hand Main Menu, click on **Create Project**.
2. Under _Get data from_ **This Computer**, click _Choose Files_.
3. Click **Next**.
4. In the _Configuring Parsing Options_ window, examine the preview to verify that the data has parsed correctly.
5. Click **Create Project**.

_MARC as TSV_

It is possible to import MARC into OpenRefine using a custom export function in MarcEdit. This could be useful if the edits needed to be done programmatically outside of the capabilities of MarcEdit.

#### Export MARC as TSV in MarcEdit

1. In MarcEdit's main menu, go to **Tools>OpenRefine>Export Data To**.
2. For the **Source File**, navigate to a `.mrc` or `.mrk` file.
3. For the **Save File**, choose the folder and name the save file as `.tsv` or `.json`. 
4. Verify the Export to OpenRefine radio button is selected. 
5. Click **Process**.

Depending on the size of your file, this could take a while. Be patient!

In OpenRefine, follow the same steps as above to import the `.tsv` or `.json` file.

Note that importing the example file fsueres20181211.tsv, which contained XX records, resulted in importing 9,404,625 rows of data.

After editing the data, export the data then import back into MarcEdit.

#### Import MARC as TSV in MarcEdit

1. In In OpenRefine's upper right hand menu, go to Export>Tab-separated value.
2. Save the file.
3. In MarcEdit's main menu, go to **Tools>OpenRefine>Import Data To**.
4. For the **Source File**, navigate to a `.tsv` or `.json` file exported from OpenRefine.
5. For the **Save File**, choose the folder and name the save file as `.mrk`.
6. Verify the Import from OpenRefine radio button is selected. 
7. Click **Process**.

### Excel

Excel data is also tabular, but the file includes style parameters in addition to the data values. This isn't an issue unless the file is too large for OpenRefine to import.

The steps are the same as above, except for in step 4, the Configure Parsing Options are different. If your Excel file has more than one worksheet, you can choose which worksheets to import.

### XML

XML files can be a flat data structure, without any child elements other than those branching from the root elements. See the `fsu_items_excerpt.xml` example file. Import the file following the steps 1-3. For step 4, the _Configuring Parsing Options_ window has an instruction to _Click on the first XML element corresponding to the first record to load_. Hover over and click to select the element that you wish to represent rows. In `fsu_items_excerpt.xml` this would be the `<section-02>`. In a MARCXML file, this would be `<marc:record>`, not root element `<marc:collection>`. After the Project is created, delete any empty rows.

1. Remove the column for the parent element as there are no values in the column. In this example, the **<section-02>** column.

#### Remove columns



2. Identify a column that has values present in each record. For example, if the record has a document or index number. In this example, it would be 
In the Title column's pull down menu, go to Facet>Facet by blank (the last option).
3. Repeat the same with a few other columns that are expected to have multiple child elements. This often is found in the XX fields.
4. Compare the column facets to determine which one has the 
5. Romove matching rows
6. Remove/Reorder Columns.

However, if the XML is hierarchical, that is, if the XML consists of parent elements and child elements (or in MARC-speak, fields and sub-fields), then the data can to be reformatted from record into rows to assure that the association of any row with its original record is not lost.

2. Attempt to identify the column with the most child elements. This may be a trial and error process, especially with a large file, that can be done using the **Facet by Blank** facet. The goal is to facet columns by  until there are only blank rows. 