[[_TOC_]]

# Overview

Bulk operations are available by default for the Manager role.  These operations appear in `Options` menus as well as `Custom Options` menus.

# Options Menu

The Options Menu allows for bulk operations.

| **Operation** | **Description** |
| - | - |
| Change Status | Change the ```Status``` of the selected records. |
| Change Type | Change the ```Type``` of the selected records. |
| Add Label | Add a ```Label``` to the selected records or [search results](/quandis/Configuration-Guide/wiki/Manager#search-results). |
| Remove Label | Remove a ```Label``` from the selected records or [search results](/quandis/Configuration-Guide/wiki/Manager#search-results). |
| [Batch Apply](#Batch-Apply) | Batch apply an operation to the selected records or [search results](/quandis/Configuration-Guide/wiki/Manager#search-results). |
| Delete | Delete the selected records.  |

## Batch Apply

Batch apply an operation to the selected records or [search results](/quandis/Configuration-Guide/wiki/Manager#search-results).

> Parameters must be provided in the form of Name1=Value1&Name2=Value2... and can be substituted with values from the search results by encompassing the column name with { and } (e.g. ContactID={ContactID}).

1. Specify whether the operation should apply to selected records or all records returned in the search results
2. Specify a ```ClassName```, ```Operation``` and ```Parameters```
3. Override the default ```Queue``` used for processing the batch operation
4. Create an ```Import File``` to store the results of the batch operation
5. Create a ```Job``` by scheduling the re occurrence of the batch operation

![ManagerContactHomeBatchApply.png](/quandis/.attachments/ManagerContactHomeBatchApply-19811259-866c-4a67-ae7a-17d3703b75d7.png)

# Custom Options Menu

The Custom Options Menu allows for ```Module``` specific ```Methods```.

## Buckets

The Bucket Custom Options Menu allows for bucket management.

| **Operation** | **Description** |
| - | - |
| Process Method | Execute the Template's Method for each Item in the selected `Buckets`. |
| Process Workflow | Execute the Template's Workflow for the selected `Buckets`. |

## Documents

The Manager role enables additional functionality to [Processor Document Management](/quandis/Configuration-Guide/wiki/Processor/Document-Management).

| **Operation** | **Description** |
| - | - |
| Move | Move the selected documents to another ```File Object```. |
| Copy | Copy the selected documents to another ```File Object```. |
| Transfer | Move the selected documents to another ```File Object``` and point the record to the transferred location. |

## Ledgers

The Ledger Custom Options Menu allows for accounting management.

| **Operation** | **Description** |
| - | - |
| Approve | Generate an ```Invoice Document```, set the ```Completed``` date and ```Status``` to "Approved", then ```Lock``` the selected ```Ledgers```. |
| Authorize and Capture | Authorize and capture from a valid ```Payment Method``` for the selected ```Ledger's``` ```Parents```, set the ```Posted Date``` and ```Status``` to "Posted", then ```Lock``` the selected ```Ledgers```. |
| Calculate | Calculate the ```Balance``` and ```Adjusted Balance``` for the selected ```Ledgers```.
| Post | Set the ```Posted Date```, ```Status``` to "Posted" and ```Lock``` the selected ```Ledgers```. |

## Ledger Items

The Ledger Items Custom Options Menu allows for line item accounting management.

| **Operation** | **Description** |
| - | - |
| Include in Total | Flag the `Ledger Item` to be **included** in the total when the `Ledger` is calculated. |
| Exclude from Total | Flag the `Ledger Item` to be **excluded** from the total when the `Ledger` is calculated. |
| Calculate | Calculate the `Amount Money` and `Amount Decimal` for the selected `Ledger Items`.

## Reports

The Report Request Custom Options Menu allows for setting a final status to a  ```Report Request``` and terminate the schedule.

| **Operation** | **Description** |
| - | - |
| Set Status to {FinalStateStatus} | Set a final state status for the selected ```Report Requests```.  |

## Scores

The Score Custom Options Menu allows for calculating ```Scores```.

| **Operation** | **Description** |
| - | - |
| Calculate | Calculate ```Score Values``` for the selected ```Scores```.  |

## Tasks

The Task Custom Options Menu allows for uncompleting ```Tasks```.

| **Operation** | **Description** |
| - | - |
| Uncomplete Tasks | Clear the ```Actual Completion``` and ```Projected Completion``` values for the selected ```Tasks```. |

## Workflows

The Workflow Custom Options Menu allows for workflow managment.

| **Operation** | **Description** |
| - | - |
| Cancel | Set the ```Canceled Date``` and ```Status``` to "Canceled" for the selected ```Workflows```, ```Workflow Steps``` and ```Tasks```. |
| Re-Activate | Clear the ```Canceled Date``` and ```Actual Completion``` then set the ```Status``` to "Reactivated" for the selected ```Workflows```. |
| Re-Process | Re-Activate, Re-Process the ```Workflow Steps``` and ```Queue``` ```DecisionStep/Start``` for the selected ```Workflows```. |

## Worklists

The Worklists Custom Options Menu allows for the management of ```Worklist Members```.

| **Operation** | **Description** |
| - | - |
| Assign Members | Manually assign selected ```Worklist Members``` to a ```Team``` or a ```User``` within a ```Team```. |
| Auto-Assign Members | Auto-assign selected ```Worklist Members```. |
| Cancel Members | Set the ```Cancelled Date``` for the selected ```Worklist Members```. |
| Complete Members | Set the ```Completion Date``` and the ```Assigned Person``` for the selected ```Worklist Members```. |
| Requeue Items | Clear the ```Start Date```, ```Skip Date``` and ```Cancelled Date``` for the selected ```Worklist Members``` and specify whether to keep the ```Priority```, ```Team``` or ```User```. |
| Set Priority | Set the ```Priority``` for the selected ```Worklist Members```. |
