[[_TOC_]]

# Overview

Use Import Files to easily import data from spreadsheets, text files, database connections or parameters.

# Home Page

The `Import File` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#home-pages).

## Search Results

The `Import File` Search Results work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results).

- Drag-and-drop a file onto the Search Results panel to create a new `Import File Template` with `File Mappings`

# Summary Page

The `Import File` Summary Pages work in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types)
- [Custom Statuses](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-statuses)
- [Repeatability](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#repeatability)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Import File` template to a new template. |
| Delete Schema and File Mapping | Delete the `Import Transform` and `File Mapping` associated with the `Import File` template. |
| Import Sample File | Import the sample file bound to the `Import File` template. |

| **Configuration Panel** | **Description** |
| - | - |
| File Mapping | `File Mapping` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results) and allow for configuring data mappings within an `Import File`. |

# Plugins

Import Files contains pre-packaged plugins commonly used for importing data.

## Import Engine

Set the `Import Engine` for an `Import File` template to determine where the file should be imported.

| **Import Engine** | **Description** |
| - | - |
| [BatchEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/BatchEngine) | Batch import Microsoft Excel spreadsheets or CSV files. |
| [ExcelBatchEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/ExcelBatchEngine) | Batch import Microsoft Excel spreadsheets or CSV files. |
| [ExcelBulkEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/ExcelBulkEngine) | Bulk import Microsoft Excel spreadsheets or CSV files. |
| [ExcelEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/ExcelEngine) | Import Microsoft Excel spreadsheets or CSV files. |
| [ExcelXsltEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/ExcelXsltEngine) | Convert Microsoft Excel spreadsheets or CSV files to XML before importing. |
| [GeoCodeBulkEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/GeoCodeBulkEngine) | Import Microsoft Excel spreadsheets or CSV files and Geocode the addresses before importing. |
| [ImportFileQueueEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/ImportFileQueueEngine) | Queue the processing of each `Transaction` within an `Import File`. |
| [ParameterEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/ParameterEngine) | Queue the processing of parameters passed over the wire.  |
| [SQLEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/SQLEngine) | Use an `Import Statement` to import Microsoft Excel spreadsheets or CSV files. |
| [SqlBulkADONetEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/SqlBulkADONetEngine) | Use an ADO connection string to execute a stored procedure and create a table with the results that can be processed by an `Import Statement`. |
| [SqlBulkEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/SqlBulkEngine) | Bulk import Microsoft Excel spreadsheets or CSV files. |
| [TaskEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/TaskEngine) | Bulk import a `Worklist` of `Tasks` from Microsoft Excel spreadsheets or CSV files. |
| [TextBatchEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/TextBatchEngine) | Batch import text files. |
| [TextBulkEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/TextBulkEngine) | Bulk import text files. |
| [TextXsltEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/TextXsltEngine) | Bulk import text files into a `Post Transform`. |
| [XmlEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files/XmlEngine) | Import XML. |
