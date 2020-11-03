[[_TOC_]]

# Overview

The TextBatchEngine supports batch processing of text files.

- Creates an `Import File Transaction` for each row in the spreadsheet
- Template requires an `Import Statement` or `Applies To`
- Template requires an `Import Transform` for a schema.ini file

# Parameters

Not supported.

# File Mapping

Substitute required parameters.

- Must contain a `Source` that matches a column name
- `Destination` is used to map to the field to a module
- Value is required for substitution to take place otherwise it will be ignored
- Setting `Text` to **True** will substitute the `Source` for the value

Substitute optional parameters.

- Must contain a `Source` that matches a column name
- `Destination` is used to map to the field to a module
- Value is required for substitution to take place otherwise it will be ignored