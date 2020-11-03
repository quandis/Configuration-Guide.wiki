[[_TOC_]]

# Overview

The ExcelEngine performs analytics leveraging MS Excel spreadsheets to perform calculations.

- [Inject data](#Inject-Data) into a spreadsheet and allow MS Excel to perform calculations
- [Extract data](#Extract-Data) from a spreadsheet and store within a `Score's` `Item`

The following occurs when a `Score` is calculated:

- A spreadsheet is created from the template's `Render` document
- Each method signature is found, substituted, executed, and the method signature cell is overwritten with the resulting data
- For each defined `Item`, if the spreadsheet contains a named cell matching the `Item` safe name(1), the cell's value is saved to the `Score's` `Item`
- The final spreadsheet is copied to the default imaging store and associated with the `Score`

> Note: Method must return a DataSet (or DataReader); XmlReaders are not supported

# Inject Data

There are three methods of injecting QBO data into MS Excel:

- [Cells](#Cells)
- [Tables](#Tables)
- [Rules Engine values](#Rules-Engine-Values)

## Cells

The simplest method of injecting data into MS Excel is to enter a value starting with `?=`.

| **Example** | **Description** |
| - | - |
| `?=Param1` | Map `Param1` from the parameters into a cell. |
| `?=FirstName` | Map the `Contact.FirstName` into a cell when the template applies to `Contact`. |
| `?=Contact.1.LastName` | Map the `Contact.LastName` of the first contact associated with the parent being scored. |
| `?=MyTask.MyField` | Map the user-defined field `MyField` from the user-defined task `MyTask`. |
| `?=//Some/Crazy/XPath/Expression` | Evaluate the XPath expression against the parent record's `Summary` output. |

If one enters a `?=` expressions into a cell's value, references to this cell may result in the dreaded #VALUE! errors. An alternative is to add a `Name` with a `Comment`, where the `Comment` contains the same `?=` expression above.

To add a name and comment to a cell, either:

- Right-click on the cell, and choose **Define Name**, or
- From the **Formulas** ribbon, choose **Name Manager**

## Tables

To inject tables into a spreadsheet, enter a method signature beginning with `?=` in any cell.

For example:

| **Description** | **Expression** |
| - | - |
| List of users | `?=Person/Search?OrderBy=LastName&SqlColumns=FirstName,LastName,Address,Person,PersonID` |
| Valuations associated with a Loan |`?=Valuation/Search?Object=Loan&ObjectID={LoanID}` |
| Random ledger items | `?=LedgerItem/Search?DisplaySize=5&OrderBy=-LedgerItemID` |

The method signatures may use string substitution, including any data from the score's parent object, or the score row itself. For example, if scoring a `Loan`, any column from the `Loan` table may be substituted.  If scoring a `Person`, any column from the `Person` table may be substituted.

When the data is injected, spreadsheet cells to the right of the method signature cell will be overwritten with the resulting data. However, spreadsheet rows below the method signature line will remain in place; each row after the first row of data will cause a new spreadsheet row to be inserted.

An MS Excel file with the following rows and columns

|Sample Score||||
|--|--|--|--|
|?=Person/Search?...|Goodbye cruel world|||
|Hello World||||

is translated to

|Sample Score||||
|--|--|--|--|
|123|John|Doe|...|
|124|Mary|Smith|...|
|Hello World||||

> Note: 'Goodbye cruel world' was overwritten with 'John', however the 'Hello World' row remains intact.

## Rules Engine Values

Rules implemented in the matrix module can be used in MS Excel spreadsheets using this pattern:

```
?=Matrix:{Matrix}:{Output}
```

For example:

```
?=Matrix:Calculation Matrix:InterestFloor
```

When the `ExcelEngine` encounters such an expression, the rules are evaluated against whatever the `Score` is associated with, and the best matching rule outputs will be injected into the matching cell(s).

# Extract Data

When defining an MS Excel spreadsheet as a scoring model, a named range called `ScoreValue` will be extracted and saved in the appropriate `Score` column depending on the template's `ReturnType`:

- `money`: saved to `ScoreMoney`
- `int`: saved to `ScoreInt`
- `float`: saved to `ScoreFloat`
- `boolean`: saved to `ScoreBoolean`
- `date`: saved to `ScoreDate`
- `string`: saved to `ScoreChar`
- `enumerated`: saved to `ScoreChar`

A `Score` template can comprise zero or more `Item`, which are individual data points that contribute to a `Score`. In the case of the ExcelEngine plugin, each `Item` can be mapped to a cell in the spreadsheet by setting the name of the cell to match the name of an `Item`.

Assume the following `Items` are defined for a `Score` template:

* Per Diem
* NPV
* Confidence

Within an MS Excel spreadsheet, choose a cell (any cell in any sheet) that will represent the value to populate the `Score's` `Item` with. The cell will typically be an MS Excel formula, and may leverage any data injected into the spreadsheet. Select the cell, and change the 'name' of the cell to match the safe name(1) of the `Item`.  

(1) Safe name is the `Item` name with spaces and special characters removed (e.g. 'Per Diem' becomes 'PerDiem').
