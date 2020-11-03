[[_TOC_]]

# Overview

The ExcelBatchEngine supports processing spreadsheets (typically MS Excel or CSV).

- Creates a `Task Template` if one does not exist
- Creates a `Question` for each column in the  spreadsheet
- Creates a `Task` for each row in the spreadsheet

# Parameters

Batch

- Boolean (Default is **False**)
- Create a `Transaction` and queue for processing when set to **True**
- Must be provided within template parameters

ConvertToCsv

- Boolean (Default is **False**)
- Convert an MS Excel file to csv before importing when set to **True**

Object

- String
- Binds to a `Task` template with a matching `Applies To`
- Must be provided as a column within the spreadsheet

SmartWorklist

- String
- Name of the `Worklist` to use for the imported `Tasks`
- Must be passed as a parameter when calling the `Import` method

Template

- String
- Binds to a `Task` template with a matching name
- Must be provided as a column within the spreadsheet

# File Mapping

Enforce required parameters.

- Must contain a `Source` that matches a column name

Append text parameters.

- Setting `Text` to **True** will substitute the `Destination` for the field and `Source` for the value
