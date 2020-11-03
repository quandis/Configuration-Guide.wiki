[[_TOC_]]

# Overview

The GeoCodeBulkEngine supports processing spreadsheets (typically MS Excel or CSV).

- Template requires an `Import Statement`

# Parameters

ConvertToCsv

- Boolean (Default is **False**)
- Convert an MS Excel file to csv before importing when set to **True**

Truncate

- Boolean (Dfault is **False**)
- Truncate the table provided with the `TableName` parameter before bulk importing into it
- Must be provided within template parameters

UseDistinct

- Boolean (Default is **True**)
- Only processes distinct rows in a spreadsheet when set to **True**
- Must be provided within template parameters

TableName

- String (Default is **Import.ImportFile_{ImportFileID}**)
- **{Import.StagingTable}** can be used to reference the table within an `Import Statement`
- Must be provided within template parameters

AddressTable

- String (Default is **Contact**)
- Name of table to check for a geocode subscription prior to importing
- Must be provided within template parameters

AddressColumn

- String (Default is **Address**)
- Name of the table (provided with the `TableName` parameter) column to check for a geocode subscription prior to importing
- Ensure table with create or alter the column as nvarchar(255) and create an index
- Must be provided within template parameters

CityColumn

- String (Default is **City**)
- Name of the table (provided with the `TableName` parameter) column to check for a geocode subscription prior to importing
- Ensure table with create or alter the column as nvarchar(50) and create an index
- Must be provided within template parameters

StateColumn

- String (Default is **State**)
- Name of the table (provided with the `TableName` parameter) column to check for a geocode subscription prior to importing
- Ensure table with create or alter the column as nvarchar(20) and create an index
- Must be provided within template parameters

PostalCodeColumn

- String (Default is **PostalCode**)
- Name of the table (provided with the `TableName` parameter) column to check for a geocode subscription prior to importing
- Ensure table with create or alter the column as nvarchar(20) and create an index
- Must be provided within template parameters

ProcessingQueue

- String (Default is **DefaultQueue**)
- Queue used to save the `Property` record
- Must be provided within template parameters

InlineGeocode

- Boolean (Default is **True**)
- Geocode each row in the spreadsheet and create a `Property` record
Log import count to the `Import File`
- Must be provided within template parameters

MaxDegreeOfParallelism

- Numeric (Default is **-1**)
- Sets the maximum number of concurrent rows processed within the spreadsheet
- Must be provided within template parameters

Fields

- Comma delimited String
- List of additional fields in the format of **FieldName:SQLFieldType** (i.e. UnformattedAddress:nvarchar(255)) to be added to the table created from the `TableName` parameter
- Must be provided within template parameters

Indexes

- Comma delimited String
- List of additional fields to index in the table created from the `TableName` parameter
- Must be provided within template parameters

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

# File Mappings

Substitute mappings using pattern matching within an `Import Statement`.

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
