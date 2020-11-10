[[_TOC_]]

# Overview

The ExcelBatchEngine supports processing spreadsheets (typically MS Excel or CSV).

- Bulk copies spreadsheet data into SQL server, and (optionally) executes an `Import Statement` to transform and load the data into QBO tables

# Parameters

CharSet

- String (Default is **OEM**)
- Schema.ini includes **CharacterSet={CharSet}** where **{CharSet}** is a string
- Must be provided within template parameters

ConvertToCsv

- Boolean (Default is **False**)
- Convert an MS Excel file to csv before importing when set to **True**

Delimiter

- Char (Default is **,**)
- Schema.ini includes **Format=CSVDelimited** when set to **,**
- Schema.ini includes **Format=Delimited({Delimiter})** when set to a character other than **,** where **{Delimiter}** is a character
- Must be provided within template parameters

HeaderRow

- Boolean (Default is **True**)
- Schema.ini includes **ColNameHeader=True** when set to **True**
- Must be provided within template parameters

ImportTableCount

- Numeric (Default is **0**)
- Number of worksheets to process within an MS Excel file or **0** to process all worksheets

InferSchema

- String (Default is **NoMapping**)
- **Always** will sync `File Mappings` with the schema.ini file
- **NoMapping** will sync `File Mappings` with the schema.ini file if any `File Mappings` are configured
- Must be provided within template parameters

MaxScanRows

- Numeric (Default is **5**)
- Schema.ini includes **MaxScanRows={MaxScanRows}** where **{MaxScanRows}** is a numeric value
- Must be provided within template parameters

Range

- String
- Cell range within worksheets to process
- Must be provided within template parameters

Sheet

- String
- Explicit list of worksheet names to process
- Must be provided within template parameters

TableName

- String (Default is **import.{SpreadsheetFileName}**)
- **{Param.TableName}** can be used to reference the imported table within an `Import Statement`
- **{Import.StagingTable}** can be used to reference the imported table within an `Import Statement`
- Must be provided within template parameters

TargetTableName

- String
- **{Import.TargetTable}** can be used to reference the target table within an `Import Statement`
- Must be provided within template parameters

Truncate

- Boolean (Default is **False**)
- Truncate the table provided with the `TableName` parameter before bulk importing into it
- Must be provided within template parameters

UseDistinct

- Boolean (Default is **True**)
- Only processes distinct rows in a spreadsheet when set to **True**

# File Mapping

Substitute mappings for fields to query from the spreadsheet as well as using pattern matching within an `Import Statement`.

- Must contain a `Source` that matches a column name
- `Destination` may be used to map to another table within the `Import Statement` by using the format **TableName.ColumnName**.
- Setting `Required` to **True** will not allow NULL values for fields in either the staging table or target table
- Setting `Data Type` to a valid SQL Server type will override the default of **nvarchar(max)**

The following `File Mappings` are used to demonstrate pattern matching behavior:

| **Source** | **Destination** |
| - | - |
| Company_Name | Organization.Organization |
| Processor1_First | Contact.FirstName |
| Processor1_Last | Contact.LastName |
| Processor2_First | Contact.FirstName |
| Processor2_Last | Contact.LastName |

Replace **{Import.AllColumns}** with a list of `File Mappings`.

```code
SELECT {Import.AllColumns} ...
```

> is translated to

```code
SELECT Company_Name, Processor1_First, Processor1_Last, Processor2_First, Processor2_Last ...
```

Replace **{Import.Update.AllColumns}** with a list of `File Mappings`.

```code
UPDATE {Import.TargetTable} 
SET {Import.Update.AllColumns} ...
```

> is translated to

```code
UPDATE {Import.TargetTable} 
SET {Import.TargetTable}.Company_Name = {Import.StagingTable}.Company_Name, {Import.TargetTable}.Processor1_First = {Import.StagingTable}.Processor1_First, {Import.TargetTable}.Processor1_Last = {Import.StagingTable}.Processor1_Last, {Import.TargetTable}.Processor2_First = {Import.StagingTable}.Processor2_First, {Import.TargetTable}.Processor2_Last = {Import.StagingTable}.Processor2_Last ...
```

Replace **{Import.Select.Organization}** with a list of `File Mappings` which have a `Destination` that begins with **Organization.**.

```code
SELECT {Import.Select.Organization} ...
```

> is translated to

```code
SELECT Company_Name ...
```

Replace **{Import.Insert.Organization}** with a list of `File Mappings` which have a `Destination` that begins with **Organization.**.

```code
INSERT INTO Organization ({Import.Insert.Organization}) ...
```

> is translated to

```code
INSERT INTO Organization (Organization) ...
```

Replace **{Import.Update.Organization}** with a list of `File Mappings` which have a `Destination` that begins with **Organization.**.

```code
UPDATE Organization SET {Import.Update.Organization} ...
```

> is translated to

```code
UPDATE Organization SET Organization = Company_Name ...
```

Replace **{Import.Foreach.Contact}...{Import.Endeach.Contact}** with a list of `File Mappings` which have a `Destination` that begins with **Contact.**.

```code
{Import.Foreach.Contact}
INSERT INTO Contact ({Import.Insert.Contact}, Sequence) SELECT {Import.Select.Contact}, {Import.X} ...
{Import.Endeach.Contact}
```

> is translated to

```code
INSERT INTO Contact (FirstName, LastName, Sequence) SELECT Processor1_First, Processor1_Last, 1 ...
INSERT INTO Contact (FirstName, LastName, Sequence) SELECT Processor2_First, Processor2_Last, 2 ...
```
