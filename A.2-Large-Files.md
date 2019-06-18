## Handling Large Files

Large files (i.e. > .5GB), and in particular large MARC files, may require some preprocessing before uploading to OpenRefine.

Take this example of a set of all EEBO catalog records as of June 16, 2019. The report was run using Aleph Service `print-03` outputting as MARC. The result file downloaded as 583.9 KB, or just over .5GB, representing 423,720 MARC records.

This MARC file is too large for MarcEdit to Convert to an OpenRefine TSV file. (See [Export MARC as TSV in MarcEdit](https://github.com/aglerum/refining_catalog_data/wiki/B.-Importing-Files#export-marc-as-tsv-in-marcedit)) The solution is to parse the MARC into smaller files using MarcEdit's SplitMarc tool. In the case of the EEBO records, trial and error determined that 50,000 MARC records could be converted to an OpenRefine TSV file, albeit that it takes almost 30 minutes per file to process.

After each split MARC files were converted to TSV, they can be concatenated using your computer's command line. By using the command line, you are not constrained by the memory limits of a text editor application, like TextEdit to NotePad.

Here is the script for OSX's Terminal.

`cat *.tsv > eebo.tsv`

This merged TSV file can then be uploaded to OpenRefine. The 583.9 MB eebo.tsv file (the same size as the original MARC file) loaded into OpenRefine in less than a minute as 6,275,518 rows representing 423,720 records.

To export the edited data as TSV to import into MarcEdit's OpenRefine tool, the project can be given a column for index numbers dividing the rows into 9 sections. 