[[_TOC_]]

# Overview

The `DelimitedGenerator` is used to merge a dataset to a delimited file.

# Inject Data

For each datatable returned within a dataset, a `Document` is created with an associated delimited file based on the [BCP Format](#BCP-Format).

## BCP Format

Upload an XML file to the `Transform` of the `Document` template to override default BCP format settings.

| Setting | Default Value |
| - | - |
| FieldFormat | "{0}" |
| FieldTerminator | , |
| RowTerminator | \r\n |
| RegexPattern | " |
| RegexReplace | "" |
| FileName | {Table}.{DateTimeStamp}.csv |
| ColumnHeader | True |
| BOF |  |
| EOF |  |
| HeaderDataPrefix |  |
| RowDataPrefix |  |
