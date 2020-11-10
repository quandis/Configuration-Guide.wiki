[[_TOC_]]

# Overview

The `CellsEngine` uses Aspose Cells to merge data into an MS Excel spreadsheet. In this tutorial, we will merge multiple data calls into specific ranges in Excel.

# Inject Data

To identify where to inject data, use Excel's Name Manager, found on the Formulas ribbon.  In the image below, note that the Comment of each of the named ranges:

![image.png](/quandis/.attachments/image-a347096c-0df9-4664-9596-85d8917d1c75.png)

Comments that begin with `?=` are processed by the `CellsGenerator`.

|**Comment**|**Description**|
|-|-|
|`?={FirstName}`|Injects the first `FirstName` property found in the summary data being merged into the FirstName named range.|
|`?={Contact/Search}`|Execute the qbo3 `Contact/Search` method, placing the results into the User range.|

## Tables

Usually, the output of a qbo3 method signature includes columns you may not need in Excel. To control which columns to render in Excel:

- Defined a named range that is 2 rows high and at least 1 column across
- In the first row, enter the names of the fields you wish mapped from qbo3
- In the second row, optionally enter formulas for columns that are not qbo3 columns

In the image below, we have three columns from qbo3 (FirstName, LastName, ContactID), and 1 new column (Type) that will be intended for user data entry later.

![image.png](/quandis/.attachments/image-9697132c-99cc-4e85-bf80-2f2c7a21ca88.png)

### Customizing Column Headers

If the Excel column headers do not match the output from a method signature, you can create a mapping range similar to that pictured below:

![image.png](/quandis/.attachments/image-8165b9c0-a458-45a5-be62-694d572f1d8e.png)

- The named range to inject data into is named `WithMapping`
- The mapping between `WithMapping` column headers and the data column headers must be named `WithMappingMap`
  - the first column contains the Excel column header
  - the second column contains the data source column name

# Restricting Data Entry

For the Type column, let's force the users to enter one of a limited number of types.  To do this, we will:

- Inject the allowed types from qbo3's `ObjectType` table, and
- Use Excel's Data Validation feature to define the allowed values

In a new worksheet (named 'Lookup'), we will define another named range called `Options`, with a single column `ObjectType` (matching qbo3's `ObjectType.ObjectType` columns.

![image.png](/quandis/.attachments/image-b3cb3433-ab3a-4345-a810-c212639c2662.png)

In the Name Manager's `Options` range, enter the following comments: `?=ObjectType/List?Object=ContactMethod`

> This renders all the allowed `ContactMethod` types defined.

Lastly, highlight the cells to be validated. Then, from the Data ribbon, select the Data Validation button and choose:

- Allow: List
- Source: `=OFFSET(Lookup!$E$4,0,0,COUNTA(Lookup!$E:$E),1)`

![image.png](/quandis/.attachments/image-c57f9e99-2b6c-449f-a350-7dbdc824824f.png)

> The Source formula allows all distinct values starting on the Lookup worksheet's cell E4, and all rows below E4 that are not empty.


