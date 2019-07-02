## Transforming Data in OpenRefine

### Transform using GREL

This is a particularly versatile function for manipulating data.

1. Go to **Edit cells>Transform...**
2. Enter the appropriate GREL.
3. Click **OK**.

See [[E.1.2 GREL Snippets: Transformations]] for examples of utilizing GREL for data manipulation.

### Common Transformations

#### Whitespaces

1. Go to **Edit cells>Common transformations>>Trim leading and trailing whitespace**.

1. Go to **Edit cells>Common transformations>>Collapse consecutive whitespaces**.

#### Type Transformations

1. Go to **Edit cells>Common transformations>>To number**.

1. Go to **Edit cells>Common transformations>>To date**.

1. Go to **Edit cells>Common transformations>>To text**.

### Fill down

1. Go to **Edit cells>Transform>Fill down**.

### Fill blank

1. Go to **Edit cells>Transform>Fill blank**.

### "Fill up"

OpenRefine does not have a function to "fill up" values within a record, but the steps below can achieve that result.

In this example, there is a record for each title and its corresponding Bib number. Sometimes the title is duplicated but only one row has the OCLC number associated with the duplicated title.

_Original Table_

|RECORD | BIB | OCLC | Title
|--- | --- | --- | --- |
|1|029243867|(OCoLC)30145531|TITLE A|
|2|028146296||TITLE B|
| |022940704|(OCoLC)03370311|TITLE B|

_Note:_ Add `isNull` conditional if there is a possibility of the cells already being populated.

1. For the column with values to be filled up, go to **Edit cells>Transform**.
2. Enter this GREL: `if(isNull(value), row.record.cells.OCLC.value[0],value)`.
3. Click **OK**.

_Result Table_

|RECORD | BIB | OCLC | Title
|--- | --- | ---| --- |
|1|029243867|(OCoLC)30145531|TITLE A|
|2|028146296|(OCoLC)03370311|TITLE B|
| |022940704|(OCoLC)03370311|TITLE B|