# Overview

QBO's Scoring module enables analytics via a variety of plugins, including native Excel spreadsheets. We have found that clients frequently build valuable intellectual property in Excel, then hand it over to the IT folks to re-implement in code. With QBO, you can skip the coding part. Simply:

- Create your model in Excel, marking the cells you want to push data into, and the cells to extract data from
- Upload the spreadsheet to a Score Template
- You now have an API (REST or batch) to process data against

## Example

To configure QBO to handle [Freddie Mac's Flex Mod](https://sf.freddiemac.com/working-with-us/servicing/servicing-initiatives/freddie-mac-flex-modification) calculations, we will perform the following steps:

- Create a Score Template using Excel that has appropriate formulas to calculate a flex mod for a single loan
- Upload a spreadsheet of loans that include inputs needed by Flex Mods
- Review the output of all the scores created
- Inspect the audit trail for one of the score calculations done

## Create a Score Template

The Scoring module includes a number of plugins to support analytics, the most popular one being Excel. In this walk through we will use a scoring model based in Excel.

### Creating the model in Excel
After analyzing the Flex Mod reference guide, we [created a spreadsheet](/quandis/.attachments/Freddie.Flex.Mod-beab30ec-1896-40eb-a96c-be74475d391c.xlsx) that implements the calculations required. The spreadsheet was designed with three columns:

- Pre-mod inputs
- Capitalization calculations
- Guidelines

![image.png](/quandis/.attachments/image-218e8eb8-af8c-4d04-9cbc-0f9092f5762f.png)

In order to map data from QBO into the spreadsheet, 

QBO will need to push data into this spreadsheet, and extract data from it.  To push data into the spreadsheet, we use Excel's Name Manager:

![image.png](/quandis/.attachments/image-e8db4241-d3a0-4f19-962c-61a2a9bcba7f.png)

Any of the Names can be extract by QBO, such as:

```
RevisedTerm
RevisedPayment
PaymentSavings
```

The Comments column is used to identify where to push data into the spreadsheet, by using expressions like:

```
?=Insurance
?=PrincipalInterest
?={and field name from QBO}
```
Once configured at tested entirely in Excel, we're ready to load the model into QBO.

### Create the Score Template from Excel

From Design > Scores, we create a new Score Template and upload our Excel model as the Rendering template for the Score:

![image.png](/quandis/.attachments/image-ab524e3a-4560-46c7-a5c1-c0453b12a5af.png)

A few items to note:

- The Score Engine select is the `ExcelEngine`, which understands how to use Excel-based models
- The Applies To option is `Loan`, so that QBO understands the data to feed to the model is centered on a `Loan` record
- Score Items are created for each of the data points to be extracted, by setting the `Name` of the item to match that is Excel's Name Manager.

Now we're ready to use the model.

## Upload a Spreadsheet

We can upload a spreadsheet using the Batch engine. For demonstration purposes, we create a spreadsheet with a made-up loan number, the inputs required for the Flex Mod model.  There are also three extra columns to tell QBO what to do with the data:

|Column|Value|Description|
|-|-|-|
|ClassName|`Score`|Tells QBO that the data should be passed to the Score module.|
|Operation|`Calculate`|Tells QBO that the Score module's `Calculate` method should be called.|
|Template|`Freddie Flex Mod`|Tells QBO that the Score should use the Freddie Flex Mod template.|

After dragging and dropping our spreadsheet onto the QBO Batch Engine import, we can see the imported results:

![image.png](/quandis/.attachments/image-c037d2b7-09b6-4163-8582-076e52bf236b.png)

## Review the Output

Now that we've calculate the Flex Mod score for a bunch of loans, we can navigate to Home > Scores, click on the Flex Mod template, and see the results:

![image.png](/quandis/.attachments/image-f89b10f8-cb4e-4497-85c7-45004b56dd34.png)

Each data point we chose to extract from the Excel model is provided as a column, and we have a row for each of the loans that we calculate the score for.

This output can be dumped to a spreadsheet, or use by QBO in other ways, including:

- used by workflows in if/then statements
- included as merge data in documents
- exported to a data warehouse for reporting
- fetched via API calls by third party applications

## Inspect the Audit Trail

Should you wish to audit how QBO arrived at the calculations it did, you can inspect the spreadsheet QBO creates as it calculates the score for any given loan. This audit spreadsheet will contain an exact copy of the formulas we created and uploaded to the Score Template, with loan-specific data injected into the spreadsheet as the calculation was being made.

