[[_TOC_]]

# Overview

The TextBulkEngine supports bulk processing of text files.

- Bulk copies a text file into SQL server, and (optionally) executes an `Import Statement` to transform and load the data into QBO tables
- Template requires an `Import Transform` for a schema.ini file

# Parameters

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

RetainTempTable

- Boolean (Default is **False**)
- Drop import table after processing if set to **True**
- Must be provided within template parameters

# File Mapping

Not supported.
