[[_TOC_]]

# Overview

The ExcelBulkEngine supports processing spreadsheets (typically MS Excel or CSV).

- Creates a table and calls an `Import Statement`
- **{Param.TableName}** can be used to reference the imported table within an `Import Statement`

# Parameters

ConvertToCsv

- Boolean (Default is **False**)
- Convert an MS Excel file to csv before importing when set to **True**

ImportForceText

- Boolean (Default is **False**)
- Forces all columns created in the table to be of type nvarchar(255)

ImportTableCount

- Numeric (Default is **0**)
- Number of worksheets to process within an MS Excel file or **0** to process all worksheets

ClassName

- String
- Module used for processing a post import operation by row
- Must be provided as a column within the results of the `Import Statement`

Operation

- String
- Operation used for processing a post import operation by row
- Must be provided as a column within the results of the `Import Statement`

PostImportProcessingType

- PostImportProcessingType (Default is **BatchStep**)
- **Queue** the post processing when `ClassName` and `Operation` are provided
- **BatchStep** post processing will create and process an `Import File Transaction` when `ClassName` and `Operation` are provided
- Must be provided within template parameters

TablesToImport

- Comma delimited String
- List of worksheets to process within an MS Excel file
- Must be provided within template parameters

# File Mapping

Not supported.
