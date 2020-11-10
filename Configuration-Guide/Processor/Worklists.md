[[_TOC_]]

# Overview

Worklists provide a dashboard view of all work to be completed.

# Home Page

The `Worklists` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Processor#home-pages).

## Current

The `Current` panel renders aggregate values based on the filtered criteria and contains clickable links to drive the results in the `Members` panel.

1. Search using the name of a `Worklist`, `Person` or `Team`
2. Clicking the `Start` link will start the `Worklist Member`

![ProcessorWorklistHome.png](/quandis/.attachments/ProcessorWorklistHome-eca5186b-288d-43f4-a4e8-849df1d4df7f.png)

|**Column**|**Description**|
|-|-|
|Items|Total number of items assigned to a worklist, team or person.|
|Queued|Items that are queued to be done, but no one has started working on.|
|Started|Items that someone has started working on, but not yet completed.|
|Skipped|Items that someone started working on, but not yet completed, and has been 'delayed' as they work on other items.|
|Completed|Items that have been completed.|
|Cancelled|items that have been cancelled.|

## Members

`Members` operate in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Processor#search-results).

|**Filter**|**Description**|
|-|-|
|All|Show all work items (no filter).|
|Cancelled|Show cancelled work items.|
|Completed|Show completed work items.|
|Pending|Show queued, started and skipped work items (there's still stuff to be done!).|

### Save a Task

Save to postpone or complete the `Task`.

1. Postpone the `Task` by entering a projected completion date
2. Complete the `Task` by entering an actual completion date
3. Save the `Task` to postpone or complete the `Worklist Member`

![ProcessorContactSummaryTaskSave.png](/quandis/.attachments/ProcessorContactSummaryTaskSave-68feada1-5da3-456a-ba7c-20338fd20fed.png)

### Escalate a Task

Status route the `Task` to another `Team` or `User` or `Pause` to postpone.

1. Pause the `Task` to save changes without escalating
2. Status route the `Task` to another `Worklist`

![ProcessorContactSummaryTaskStatusRoute.png](/quandis/.attachments/ProcessorContactSummaryTaskStatusRoute-ea8a5f88-1a74-4372-b5db-14e0357abc84.png)
