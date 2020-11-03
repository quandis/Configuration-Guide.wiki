[[_TOC_]]

# Overview

The ExcelEngine supports processing spreadsheets (typically MS Excel or CSV).

# Parameters

ConvertToCsv

- Boolean (Default is **False**)
- Convert an MS Excel file to csv before importing when set to **True**

ImportTableCount

- Numeric (Default is **0**)
- Number of worksheets to process within an MS Excel file or **0** to process all worksheets

Operation

- String (Default is **Save**)
- Override the **Save** operation called for each row in the spreadsheet

Truncate

- String
- Specify the name of a table to truncate before processing

UseDistinct

- Boolean (Default is **True**)
- Only processes distinct rows in a spreadsheet when set to **True**

Template Parameters

- Supports substitution of parameters with a value of `{ColumnOrPropertyName}` in the following order:
  - Columns provided in the spreadsheet
  - `Parent` properties of the `Import File`
  - `Import File` properties

# File Mapping

Substitute required parameters.

- Must contain a `Source` that matches a column name
- `Destination` is used to map to the field to a module
- Setting `Text` to **True** will substitute the `Source` for the value

Substitute optional parameters.

- Must contain a `Source` that matches a column name
- `Destination` is used to map to the field to a module
- Value is required for substitution to take place otherwise it will be ignored
