[[_TOC_]]

# Overview

The Scoring module supports calculating **analytic models** to evaluate your data, and use the results to drive workflow, merge documents, etc.

# Home Page

The `Score` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Manager#home-pages).

## Search Results

The `Score` Search Results work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results).

- [Custom Options](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#scores)

## Calculate Scores

Easily calculate scores using a MS Excel file.

### Create a Score Template

Create a new ```Score Template``` by selecting MS Excel from the ```New``` option within the ```Score Templates``` panel.

> Use named ranges to map ```Score Items``` as well as a named range of "ScoreValue" to map to the ```Score```.

1. Specify a name for the new ```Score Template```
2. Specify a ```QBO Module``` if the ```Score``` should be bound specifically
3. Upload a valid MS Excel template file
4. Check the box if the ```Score Item Templates``` should be created based on the named values

![ManagerCalculateScoresNewTemplate.png](/quandis/.attachments/ManagerCalculateScoresNewTemplate-84a3a4f7-82f7-40e9-9f2f-ea71c73598bb.png)

### Upload a spreadsheet

1. Select a ```Score Template```
2. Drag-and-drop a valid MS Excel file to the ```Information Banner``` near the top of the screen
3. Click the ```Primary Link``` from the [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) to render a popout panel and view the calculated scores

![ManagerCalculateScoresUploadBatch.png](/quandis/.attachments/ManagerCalculateScoresUploadBatch-0d9f1f95-50ff-4d0c-b04c-4d895b9c40f2.png)

# Summary Page

The `Score` Summary Page works in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Manager#summary-pages).
