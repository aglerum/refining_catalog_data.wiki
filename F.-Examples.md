# Examples

## Examples for the Refining Catalog Data Tutorial

### [[F.1 Data Analysis Example 1|F.1 Data Analysis Example 1]]
### [[F.2 Data Analysis Example 1|F.1 Data Analysis Example 2]]



### List of Example Files

These files are located in `refining_catalog_data/examples/`.

Filename |  Notes |
--- | --- |
fsu_items.xml|XML result of a **ret-01** Aleph Services report |
fsueres20181211_gpo.dsv|Delimiter Separated Value (delimiter =  ‡) file result of an XSLT transformation|
fsueres20181211_gpo.xlsx|Excel created from OpenRefine export|
fsueres20181211.mrc|Original MARC of Sublibrary = FSUER/Collection = ERES|
fsueres20181211.mrk|fsueres20181211.mrc MARC transformed to MRK using MarcEdit|
fsueres20181211.tsv|fsueres20181211.mrk exported as a Tab-Delimited file using MarcEdit|
fsueres20181211.xml|fsueres20181211.mrc transformed to MARCXML using MarcEdit|
fsueres20181211_excerpt.xml|The first 10 records of fsueres20181211.xml with only basic MARC fields|
fsueres20181211_data_excerpt.xml|fsueres20181211.xml transformed to interpret MARC codes as phrases|
xml2dsv_item_reports.xsl |XSLT to transform MARCXML to a Delimiter Separated Value (delimiter =  ‡) file|
remove_tags.xsl |XSLT to transform MARCXML to a brief record|