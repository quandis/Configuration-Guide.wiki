[[_TOC_]]

# Overview

The `ZipGenerator` compresses documents into a file stored as a `Document`.

# Inject Data

Use a dataset to determine the documents to compress.

- [Batch Apply](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#batch-apply)
- [Bulk Operations](/quandis/Configuration-Guide/wiki/Processor/Document-Management)

Set the `Plugin Parameters` for the `Document` template for more control.

| Parameter | Type | Description |
| - | - | - |
| Password | String | Password to use for opening the zip file. |
| OnError | String | The default is to log exceptions. |
|  |  | **Ignore** will ignore exception. |
|  |  | **Stop** will log exceptions and throw the exception. |
| Link | String | Create a [Linked Object](/quandis/Configuration-Guide/wiki/Rules-Administrator/Linked-Objects) between `Documents` with the provided label. |
