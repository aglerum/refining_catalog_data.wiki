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

1. In the **All** column, go to **Edit columns>Re-order/remove this columns**.
2. Drag the column to be deleted to the right hand _Drop columns here to remove _ pane.

#### Delete Empty Rows (flat data)

Identify a column that has values present in each record. For example, if the record has a document or index number. In this example, it would be **section-02 - z13-doc-number**.
 
1. In the column, go to **Facet>Customized facets>Facet by blank (null or empty string)**.
2. In the facet pane, select **true**. 
3. In the **All** column, go to **Edit rows>Remove all matching rows**.

However, if the XML is hierarchical, that is, if the XML consists of child elements nested inside of parent elements and  (or in MARC-speak, sub-fields of a field), then the data needs to be reformatted from records into rows to assure that the association of any row with its original record is not lost.

Follow the instructions above to create a Project importing `marc_data.xml`. Remove the parent element's column (i.e. **record**.

Note the red lines above the headers that represent nested fields. Also note that in the top info bar, _Show as:_ has **records** in bold and rows as a hyperlink. This indicates that the project is in Record Mode.

[Nested.jpg]

#### Rename Columns

Rename each column to remove the path of the enclosing elements. This is optional but recommended because spaces in column names affect the format of GREL expressions. For example, change **record - urls** to **urls** and **record - urls - url** to **url**. 

1. For each column, go to **Edit column>Rename this column**.

#### Review the data set

Change the number of rows to show from 10 to 50.

1. In the top info bar, _Show:_ 5 **10** 25 50 rows (the default), click on **50**.

Scroll through the data to review. Note that all records have a values for **bib_num** but not all records (i.e. the record for bib number 020015978) have values for **link**. This is why we cannot assume that if a value is blank that the entire record is blank.

#### Verify Cells that Appear Blank Truly Are

Sometimes the data set includes values that appear to the blank but actually contains spaces. This causes problems when faceting the columns by blank. If you data set is small with only a few columns and rows, it is easy enough to identify them.

1. In the **urls** column, go to **Facet>Text facet**.
2. Notice there are two choices for the text facet plus a blank facet, but the two text facets do not contain any information. This often is the case with columns for parent elements. If the text facets are all spaces or blanks, the column can be deleted. 
3. In the column's pull down menu, go to **Edit column>Remove this column**.
4. Repeat these steps for the **url** column.

#### Create a Row ID index

_Note: _When working with Aleph data, this often is the Bib number. A word of caution though, if the data comes from the MARC record, as opposed to an Aleph Sequential report, the "Bib number" is likely taken from the `MARC 001` field which is not always present in Aleph records. For this tutorial, `marc_data.xml` does have Bib numbers for each record.

1. Identify a column that contains a unique identifier for the record (i.e. **bib_num**). 
2. Move that column to first position by going to **Edit column>Move column to beginning**.
5. Change the mode so that _Show as:_ has **rows** in bold and records as a hyperlink.
6. In the **bib_num** column, go to **Edit cells>Fill down**.
7. In the same column, go to **Edit column>Add a column based on this column...** and name the new column **concat**.
8. To concatenate all of the column's values except for **bib_num**, Enter this GREL: `if(not(isNull(cells.ind1.value)),cells.ind1.value,'NULL') +
if(not(isNull(cells.ind2.value)),cells.ind2.value,'NULL') +
if(not(isNull(cells.link.value)),cells.link.value,'NULL') +
if(not(isNull(cells.orgCode.value)),cells.orgCode.value,'NULL') +
if(not(isNull(cells.gpo.value)),cells.gpo.value,'NULL') +
if(not(isNull(cells.type.value)),cells.type.value,'NULL') +
if(not(isNull(cells.blvl.value)),cells.blvl.value,'NULL') +
if(not(isNull(cells.form.value)),cells.form.value,'NULL') +
if(not(isNull(cells.gpub.value)),cells.gpub.value,'NULL')`.
9. Click OK.
10. In the **concat** column, go to **Facet>Text facet**.




#### Facet by Blank to Find Rows with Values

1. For each column, go to **Facet>Customized facets>Facet by blank (null or empty string)**.
2. Any column that has all blank fields, i.e. the true facet, can be removed.
2. Review the facet panes. Examine any facets  

#### Delete Empty Rows

3. In the **All** column, go to **Edit rows>Remove all matching rows**.