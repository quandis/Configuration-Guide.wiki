[[_TOC_]]

# Overview

The ExcelBatchEngine supports processing spreadsheets (typically MS Excel or CSV).

- Creates an `Import File Transaction` for each row in the spreadsheet
- Template requires an `Import Statement` or `Applies To`
- Upload an `Import Transform` to the template and override columns from the spreadsheet

# Parameters

ConvertToCsv

- Boolean (Default is **False**)
- Convert an MS Excel file to csv before importing when set to **True**

ImportTableCount

- Numeric (Default is **0**)
- Number of worksheets to process within an MS Excel file or **0** to process all worksheets

UseDistinct

- Boolean (Default is **True**)
- Only processes distinct rows in a spreadsheet when set to **True**

# File Mapping

Substitute required parameters.

- Must contain a `Source` that matches a column name
- `Destination` is used to map to the field to a module
- Value is required for substitution to take place otherwise it will be ignored

Substitute optional parameters.

- Must contain a `Source` that matches a column name
- `Destination` is used to map to the field to a module
- Value is required for substitution to take place otherwise it will be ignored
- Setting `Text` to **True** will substitute the `Source` for the value
