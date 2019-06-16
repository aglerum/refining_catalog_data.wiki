## Reformatting Nested XML Data

Follow the instructions in [[C. Importing Files|Importing Files]] to create a Project by importing `marc_data.xml`.

Note the red lines above the headers that represent nested fields. Also note that in the top info bar, _Show as:_ has **records** in bold and rows as a hyperlink. This indicates that the project is in Record Mode.

[Nested.jpg]

Remove the parent element column, i.e. **record**.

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