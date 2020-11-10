[[_TOC_]]

# Overview

The Manager role enables additional functionality to the [Processor Worklists](/quandis/Configuration-Guide/wiki/Processor/Worklists).

# Home Page

The `Worklists` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Manager#home-pages).

1. Dashboards for viewing `Worklist Members` by Age, Performance and Charts
2. Create a `Worklist` of `Tasks` by dragging and dropping a file to the "Current" Dashboard
3. Clicking the `Inspect` link will render additional details regarding the ```Worklist Member```

![ManagerWorklistHome.png](/quandis/.attachments/ManagerWorklistHome-973a4a15-c24e-40a9-9daf-8004b1685b4c.png)

## Current

The `Current` panel works in accordance with [Processor Worklists](/quandis/Configuration-Guide/wiki/Processor/Worklists#current).

### Upload a spreadsheet

Create a `Worklist` of `Tasks` by dragging and dropping a file to the "Current" Dashboard.

File requirements:

1. Must be in xls, xlsx or csv format
2. Must contain a column for "Template" for the Task Template to bind the columns to as Questions.

Import the file using an existing template if a valid schema is found within another `Import File` Template.

1. Select an existing template or create a new template
2. Specify a name for the Worklist

![ManagerWorklistImportTasksExisting.png](/quandis/.attachments/ManagerWorklistImportTasksExisting-3b34836e-17de-40ba-92b6-59502fb0516b.png)

Create a new Import File Template to import `Tasks`.

1. Specify a name for the Worklist
2. Specify a name for the new Import File Template
3. Leave AppliesTo set to ImportForm
4. Leave Import Engine set to TaskEngine

![ManagerWorklistImportTasksNew.png](/quandis/.attachments/ManagerWorklistImportTasksNew-07a8d84d-581b-4ce0-8c0f-69609a40ab90.png)

## Age

The `Age` panel breaks down 'inflows' and 'outflows' for worklists, teams or people over time.

## Peformance

The `Performance` panel breaks down 'inflows' and 'outflows' for worklists, teams or people over time by measuring:

|**Field**|**Description**|
|-|-|
|Starting|Number of pending work items when the time period started.|
|Queued|Number of work items added during the time period.|
|Completed|Number of work items completed during time period.|
|Ending|Number of pending work items when the time period ended.|

## Members

The `Members` panel works in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results).

- [Custom Options](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#worklists)
