[[_TOC_]]

# Overview

The SQLEngine supports processing spreadsheets (typically MS Excel or CSV).

- Template requires an `Import Statement`

# Parameters

The SQLEngine will dynamically add parameters for the name of each worksheet using the format **Worksheet{SequenceOfWorksheet}**.

- **{SequenceOfWorksheet}** is replaced with the numeric sequence of the worksheet within the workbook

FilePath

- String (Default is the relative path of the spreadsheet)
- Relative file path of the uploaded file

FullPath

- String (Default is the full path of the spreadsheet)
- Full file path of the uploaded file

DatabaseDefaultPath

- String (Default is **d:\\Documents\\ImportFile\\**)
- Full file path of the shared database folder

# File Mapping

Not supported.
