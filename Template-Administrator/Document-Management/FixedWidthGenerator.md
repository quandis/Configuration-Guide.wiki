[[_TOC_]]

# Overview

The `FixedWidthGenerator` is used to merge a dataset to a fixed width file.

# Inject Data

For each datatable returned within a dataset, a `Document` is created with an associated fixed width file based on the [BCP Format](#BCP-Format).

## BCP Format

Upload an XML file to the `Transform` of the `Document` template to override default BCP format settings.

| Setting | Default Value |
| - | - |
| RowTerminator | \r\n |
| RegexPattern | " |
| RegexReplace | "" |
| FileName | {{Table}}.{DateTimeStamp}.csv |
| ColumnHeader | false |
| BOF |  |
| EOF |  |
| HeaderDataPrefix |  |
| RowDataPrefix |  |

Below is a sample XML document.  Multiple **File** nodes are supported under the **FixedWidthFormat** node.

```xml
<FixedWidthFormat>
  <File>
    <Table>Contact</Table>
    <FileName>{{Table}}.{DateTimeStamp}.csv</FileName>
    <RowTerminator>\r\n</RowTerminator>
    <IncludeHeader>false</IncludeHeader>
    <Fields>
      <field start="1" length="5" column="FirstName" label="First" justification="left" formattype="None" formatpattern="" />
      <field start="6" length="8" column="CreatedDate" label="Date" justification="left" formattype="DateTime" formatpattern="" />
      <field start="15" length="4" column="Amount" label="DollarAmount" justification="left" formattype="Money" formatpattern="" />
    </Fields>
    <RegexPattern>"</RegexPattern>
    <RegexReplace>""</RegexReplace>
    <ColumnHeader>false</ColumnHeader>
    <BOF />
    <EOF />
    <HeaderDataPrefix />
    <RowDataPrefix />
  </File>
</FixedWidthFormat>
```