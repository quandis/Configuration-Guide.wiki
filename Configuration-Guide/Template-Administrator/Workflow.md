[[_TOC_]]

# Overview

Implement **flowcharts** that orchestrate data flows, user tasks, document creation and delivery, analytics and systems integration.  The `Workflow` module handles the coordination of activities in a system, executing of a flow chart of steps.

Workflows can orchestrate the executing anything QBO can do. When creating a workflow, many power users start with a flow chart representing their current workflows.

Given a flow chart, a rule of thumb is:

- Each flow chart is a `Workflow` template <img src="http://www.quandis.com/wp-content/uploads/2014/10/Workflow.png" width="40%" align="right">
- Each shape on the flow chart is a `Step` in the `Workflow`
- Each line on the flow chart is a `Dependency` in the `Workflow`

Examples of `Steps` include:

- Creating a task: tasks are human-based steps, and cause users to be assigned to complete them
- Generate a document: mail merge a document, and deliver the document to imaging, a print vendor, or a third party
- Calculate a score: run an analysis model on a parent record
- Send a mesasge: create a note, send an email, or SMS text message
- Create a process: create a new processes
- If/Then statement: evaluate data to arrive at a true or false condition, on which other steps can depend
- Polling step: cause the workflow to wait for some data condition
- Launch a workflow: one workflow can launch a child workflow, and wait for the child to complete
- Advanced step: catch-all functionality to call any QBO method signature

## Changing Templates for existing Workflows

As workflow template evolve, power users will need to weigh the impact of changing existing workflow templates versus creating entirely new templates. Assume we have a simple workflow comprising the following steps:

|Original Workflow Template|New Workflow Template|
|--|--|
|* Referred to Vendor<br/>* Important Step 1<br/>* Unimportant Step 2<br/>* Notification Step 3<br/>* Case Closed*<br/>* Vendor Paid|* Referred to Vendor<br/>* Important Step 1<br/>* Notification Step 3<br/>* Notification Step 4<br/>* Case Closed<br/>* Vendor Paid|

In short, we've decided that **Unimportant Step 2** no longer needs to be tracked, but we wish to start tracking a **Notification Step 4**.

Further assume we have existing sample workflows based on this template:

|Workflow 1<br/>(closed)|Workflow 2<br/>(recently opened)|Workflow 3<br/>(in progress)|Workflow 4<br/>(in progress)|
|--|--|--|--|
|* Referred to Vendor<br/>* Important Step 1<br/>* Unimportant Step 2<br/>* Notification Step 3<br/>* Case Closed<br/>* Vendor Paid|* Referred to Vendor<br/>* Important Step 1|* Referred to Vendor<br/>* Important Step 1<br/>* Unimportant Step 2<br/>* Notification Step 3|* Referred to Vendor<br/>* Important Step 1<br/>* Unimportant Step 2<br/>* Notification Step 3<br/>* Case Closed|

When adding a new step to a workflow template:

* if an existing workflow is closed, calling `Decision/Process` will do nothing, so the new step will not be added to an existing closed workflow
* if an existing workflow is open, but the new step's dependencies have not been met, the new step will not be added until it's dependencies have been met
* if an existing workflow is open, and the new step's dependencies have been met, the new step will be added the next time `Decision/Process` is called

When deleting a step from a workflow template:
* existing workflows that already have the step completed will retain the step
* existing workflows that do not yet have the step will never get the step
* existing workflows that already have the step, but the step is not yet completed, will retain the step, and the step must be manually completed

Thus, deleting Unimportant Step 2 and adding Notification Step 4 will affect the existing sample workflows as follows:

|Workflow 1<br/>(closed)|Workflow 2<br/>(recently opened)|Workflow 3<br/>(in progress)|Workflow 4<br/>(in progress)|
|--|--|--|--|
|* Referred to Vendor<br/>* Important Step 1<br/>* Unimportant Step 2<br/>* Notification Step 3<br/>* Case Closed<br/>* Vendor Paid<br/><br/>**Unchanged**: since it is closed.|* Referred to Vendor<br/>* Important Step 1<br/><br/>**Unchanged**: it will never have the Unimportant Step 2 added, and it will have Notification Step 4 added after Notification Step 3 is complete.|* Referred to Vendor<br/>* Important Step 1<br/>* Unimportant Step 2<br/>* Notification Step 3<br/><br/>**Unchanged**: Unimportant Step 2 has already been completed, and will be left alone. Notification Step 4 will be added when Notification Step 3 is completed.|* Referred to Vendor<br/>* Important Step 1<br/>* Unimportant Step 2<br/>* Notification Step 3<br/>* Notification Step 4<br/>* Case Closed<br/><br/>**Changed**: Unimportant Step 2 has already been completed, and will be left alone. Notification Step 4 was added (by calling Decision/Process), and needs to be 'back filled', if appropriate.|

In the Workflow 4 example, a business question arises: should Notification Step 4 be "back filled" or not?  Note that the number of workflows affected by this question are limited:

* Already closed workflows are not affected, so no back fill consideration needs to be made
* Open workflows that have not yet progressed to the new step have no back fill consideration; the vendor will complete Notification Step 4 in the "normal course of business"
* Thus, open workflows that have progressed "past" Notification Step 4 are subject to back fill consideration

There are three possible answers to the back fill question:

* They do not need to be back-filled (don't make the vendor do the work): in this case, update the Notification Step 4 steps to be complete via a query
* They must all be back-filled (vendor needs to do the work for in-process workflows): in this case, leave the Notification Step 4 alone, and it will appear in Smart Worklists, task lists, etc.
* The answer depends on the individual workflow: in this case, instruct the vendor to use their "best judgement"

If the changes to the workflow template include many new steps, many deleted steps, or a significant change in dependencies between steps, the back fill question tends toward the "it depends" scenario. In such cases, consider creating a new workflow template and deprecating the old workflow template instead of tasking the vendor (or power user) to try to think through all the "it depends" business scenarios.

## Defining a Workflow Hold Template

Workflow Holds, also called Delays, enable users to place workflows on hold. When a workflow is on hold, none of it's steps will process, and the number of days a workflow is on hold may be tracked.

> Note: `Workflow Hold` templates can be maintained from the from the `Templates` Main Menu.

| Property | Description |
| - | - |
| Hold Template | Name of the hold or delay. |
| Applies To | The type of object the hold applies to. In this case, Bankruptcy Holds are place upon Foreclosure records. |
| Type | Optional; user-defined. |
| Status | Optional; user-defined. |
| Duration Scale | The range of time the hold is allowed to last. |
| Parent Status | When a hold is added, it will cause the parent record's status to change to this value. |
| Task | When selected, a user adding a hold will be presented with a task to justify the reason for the hold. |

# Home Page

The `Workflow` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#home-pages).

# Summary Page

The `Workflow` Summary Page works in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types)
- [Custom Statuses](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-statuses)
- [Repeatability](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#repeatability)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Workflow` template to a new template. |
| Documentation | Export the `Workflow` documentation. |
| Export | Export the `Workflow` XML. |

| **Configuration Panel** | **Description** |
| - | - |
| [Workflow Steps](#Workflow-Steps) | `Workflow Steps` allow for management of the steps used when processing a `Workflow`. |

## Workflow Steps

`Workflow Steps` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results).

- Drag-and-drop a `Step` to another `Step` to create a `Dependency`.
- Click a `Dependency` to change the properties.
- Drag-and-drop a `Dependency` to the footer to remove a `Dependency`.

Typically, a step in a workflow occurs once per workflow. This can be overridden, however, to handle different use cases:

- **`Multiple`**: this option is used for workflow steps where a user may need to trigger a workflow step manually. For example, a workflow may include an "Interim Bill" task that occurs at a certain point of the workflow, and users are allowed to inject such a step whenever they deem it appropriate.

- **`Ad-hoc`**: this option is used for workflow steps that only occur when a user chooses to add them manually. For example, a foreclosure workflow might have a Sale Adjournment step. One would not plan a sale adjournment for a standard workflow, but wish to allow a user to add them to a workflow when real-world situations dictate.

While a task can be added at any time to a record, it is often used to "bind" a task to a specific workflow within a record. This is where multiple or ad-hoc steps become useful.

The `Workflow Steps` panel includes additional items in the `New` and `Custom` options menu.

| New Option | Description |
| - | - |
| Add a Task | Create a new `Task` from a [Task Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management). |
| Generate a Document | Create a new `Document` from a [Document Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Document-Management). |
| Send a Message | Create a new `Message` from a [Message Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Messaging). |
| Calculate a Score | Create a new `Score` from a [Score Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring). |
| Create a Ledger | Create a new `Ledger` from a [Ledger Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Accounting). |
| Launch a Workflow | Create a new `Workflow` from a [Workflow Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Workflow). |
| Open a Process | Create a new `Process` from a [Process Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Process-Management). |
| Add an If/Then Statement | Create an if/then condition to use as a `Dependency` for other `Steps`. |
| Add a Polling Step | Create a polling step, to use as a `Dependency`, that waits for a data condition before completing. |
| Add an Advanced Step | Create a batch step and/or call a custom method. |

| Custom Option | Description |
| - | - |
| Calculate Sequence | Calculate and set the `Sequence`, for each `Step`, based on the conditional logic of the `Workflow` template. |
