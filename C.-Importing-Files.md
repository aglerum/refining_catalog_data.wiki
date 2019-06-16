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

XML files can be a flat data structure, without any child elements other than those branching from the root elements. See the `fsu_items_excerpt.xml` example file. 

Import the file following the steps 1-3. For step 4, the _Configuring Parsing Options_ window has an instruction to _Click on the first XML element corresponding to the first record to load_. Hover over and click to select the element that you wish to represent rows. In `fsu_items_excerpt.xml` this would be the `<section-02>`. In a MARCXML file, this would be `<marc:record>`, not root element `<marc:collection>`. 

After the Project is created, remove the column for the parent element as there are no values in the column for the parent element. For example, the **<section-02>** column. Then, delete any empty rows.

#### Remove columns

_Method 1_

1. In the column's pull down menu, go to **Edit column>Remove this column**.

_Method 2_

1. In the **All** column's pull down menu, go to **Edit columns>Re-order/remove this columns**.
2. Drag the column to be deleted to the right hand _Drop columns here to remove _ pane.

#### Delete Empty Rows (flat data)

Identify a column that has values present in each record. For example, if the record has a document or index number. In this example, it would be **section-02 - z13-doc-number**.
 
1. In the column's pull down menu, go to **Facet>Customized facets>Facet by blank (null or empty string)**.
2. In the facet pane, select **true**. 
3. In the **All** column's pull down menu, go to **Edit rows>Remove all matching rows**.

However, if the XML is hierarchical, that is, if the XML consists of child elements nested inside of parent elements and  (or in MARC-speak, sub-fields of a field), then the data needs to be reformatted from records into rows to assure that the association of any row with its original record is not lost.

#### Delete Empty Rows (nested data)

Follow the instructions above to create a Project importing `fsueres20181211_excerpt_data.xml`.

Note the red lines above the headers that represent nested fields. Also note that Show as: has **records** in bold and rows as a hyperlink. This indicated that the project is in Record Mode.

[Nested.jpg]

1. For the most interior nested columns with data, e.g. `marc:record - marc:datafield - marc:subfield`, use the pull down menu to go to **Facet>Customized facets>Facet by blank (null or empty string)**.
2. For the second most interior nested columns with data, e.g. `marc:record - marc:datafield - tag`, use the pull down menu to go to **Facet>Customized facets>Facet by blank (null or empty string)**.
2. In the facet pane, select **true**. 
3. In the **All** column's pull down menu, go to **Edit rows>Remove all matching rows**.