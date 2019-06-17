## Example GREL Snippets for Transforming Data in OpenRefine

### Parse by Particular Character

_Original String_

`FAMU ARCHITECTURE LIBRARY`

_GREL_

`split(value,' ')[0]`

_Result String_

`FAMU`

_GREL_

`split(value,' ')[1]`

_Result String_

`ARCHITECTURE`

`split(value,' ')[2]`

_Result String_

`LIBRARY`

### Combining Values

#### Concatenate Values of Multiple Columns

This example adds punctuation to format names that might have associated Terms of Address or Dates. Note that proper punctuation was added to `termsOfAddress` and `date` before running this GREL

`cells["family"].value + ', ' + cells["given"].value + if (cells["termsOfAddress"].value!='null', cells["termsOfAddress"].value,'') + if (cells["date"].value!='null', ' ' + cells["date"].value,'')`

### Manipulating Strings

#### Remove ".0" from numbers transformed to text; add leading a zero for single digit numbers. 

For example, the number "3" transforms to text as "3.0". If a single digit text number is need, use this GREL:

`replace(value,'.0','')`

However, if the text number needs to have a leading zero, e.g. "03" then add a length of value conditional:

`if (length(value) == 3, "0" + replace(value,'.0',''), replace(value,'.0',''))`

### Remove duplicate string in expected position

_Original String_

`OSU OSU FDA`

_GREL_

`if(value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[0] == value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[1],value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[0] + value.match(/([A-Z]{3})\s([A-Z]{3})(.*)/)[2],value)`

_Result String_

`OSU FDA`

#### First seven words of a string

Caution: This does not render consistently. Not sure why. Check result. It may be because of leading or trailing spaces.

_Original String_

`EXPERIMENTAL STUDY AND MODELING OF NANOTUBE BUCKYPAPER COMPOSITE ACTUATOR FOR MORPHING STRUCTURE APPLICATIONS`

_GREL_

`substring(value,0, indexOf(value,value.split(" ")[7]))`

_Result String_

`EXPERIMENTAL STUDY AND MODELING OF NANOTUBE BUCKYPAPER`

### Tranform string type date to YYYY-MM-DD

_Original String_

`Tue Aug 14 11:31:13 2018`

_GREL Parts_

Parse Year

`substring(value,20)`

Parse Date

`substring(value,8,10)`

Conditional for converting 3-character Month to 2-digit number

`if(substring(value,4,7) == 'Jan','01',if(substring(value,4,7) == 'Feb','02',if(substring(value,4,7) == 'Mar','03',if(substring(value,4,7) == 'Apr','04',if(substring(value,4,7) == 'May','05',if(substring(value,4,7) == 'Jun','06',if(substring(value,4,7) == 'Jul','07',if(substring(value,4,7) == 'Aug','08',if(substring(value,4,7) == 'Sep','09',if(substring(value,4,7) == 'Oct','10',if(substring(value,4,7) == 'Nov','11',if(substring(value,4,7) == 'Dec','12',''))))))))))))`

_Complete GREL_

`substring(value,20) + '-' + if(substring(value,4,7) == 'Jan','01',if(substring(value,4,7) == 'Feb','02',if(substring(value,4,7) == 'Mar','03',if(substring(value,4,7) == 'Apr','04',if(substring(value,4,7) == 'May','05',if(substring(value,4,7) == 'Jun','06',if(substring(value,4,7) == 'Jul','07',if(substring(value,4,7) == 'Aug','08',if(substring(value,4,7) == 'Sep','09',if(substring(value,4,7) == 'Oct','10',if(substring(value,4,7) == 'Nov','11',if(substring(value,4,7) == 'Dec','12','')))))))))))) + '-' + substring(value,8,10)`

_Result String_

`2018-09-03`

#### Parse out interior string plus conditional

_Original String_

`jdoe (Jane Doe)`

`Nobody in particular`

_GREL_

`if(not(startsWith(value,'Nobody')), substring(substring(value,0,indexOf(value,')')),indexOf(value,'(')+1),'No Owner')`

_Result String_

`Jane Doe`

`No Owner`

## Create a column "based on" to parse out particular string

_GREL_

`substring(value,indexOf(value,'BY '))`

_Result string_

`BY MARGARET CHERYL ADAMS ROBYN G. WALL`

`BY THE AMINO ACID POOL IN NEUROSPORA CRASSA`

`BY RECIPROCAL EXERCISES ON THE FUNCTIONAL LEVEL OF PASSIVE CRIBCASES DESIGNATED AS MENTALLY RETARDED BY F. GENEVIEVE ANTONSON`

Count for occurrences of "BY". Note that in this case, there is no space before "BY " because the string may begin with "BY" and that the length() is not reduces by 1 as in the "Count Occurrences of Characters" snippet.

`value.split("BY ").length()`

For any counts of 2, review for double responsibility statements.

`BY JOHANN CHRISTIAN BACH. EDITED BY J. LEE MCHUGH`

For any strings that are not double responsibility statements, parse out the latter string.

_Original String_

`BY AN ANNOTATED EDITION OF LA CONTRAMYE DE COURT BY CHARLES FONTAINE BY MARIE CUYX BARNES`

_GREL_

`substring(value,indexOf(value,'BY '))`

_Result String_

`BY CHARLES FONTAINE BY MARIE CUYX BARNES`

Finally, remove the "BY" string from the Normalized Title. Facet the By_string column by blank and choose false and then transform the Normalized_Title column:

`replace(value, cells.By_string.value,'')`

Clean up the result: Edit cells>Common transformations>Trim the leading and trailing whitespaces

### Facet if Condition True in More than One Column

_Faceted column (Normalized_Title) value_

`MAGNETIC AND TRANSPORT STUDIES OF BARUO₋3₋S BY CHARLES SCOTT ALEXANDER`

_GREL_

`and(contains(value,' BY '),contains(value,cells.Author_Last.value))`

_Referred column (Author_Last) value_

`ALEXANDER`