[[_TOC_]]

# Overview

The Manager role is designed for users who manage [Processors](/quandis/Configuration-Guide/wiki/Processor), handle [bulk operations](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations) and [import files](/quandis/Configuration-Guide/wiki/Manager/Import-Files).

| Feature | Description |
| - | - |
| [Bulk Operations](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations) | Bulk operations are available by default for the Manager role.  These operations appear in `Options` menus as well as `Custom Options` menus. |
| [Buckets](/quandis/Configuration-Guide/wiki/Manager/Buckets) | Manage and process `Buckets` of data typically by importing spreadsheets. |
| [CRM](/quandis/Configuration-Guide/wiki/Manager/CRM) | The Customer Relationship Management (CRM) module manages names and addresses of individuals, companies, teams, courts, countries, states, counties and courts. |
| [Document Management](/quandis/Configuration-Guide/wiki/Manager/Document-Management) | The Document Management module works in accordance with [Processor Document Management](/quandis/Configuration-Guide/wiki/Processor/Document-Management). |
| [Import Files](/quandis/Configuration-Guide/wiki/Manager/Import-Files) | The Import File module allows for easy creation and execution of imports using spreadsheets, csv or text files. |
| [Messaging](/quandis/Configuration-Guide/wiki/Manager/Messaging) | The Messaging module works in accordance with [Processor Messaging](/quandis/Configuration-Guide/wiki/Processor/Messaging). |
| [Scoring](/quandis/Configuration-Guide/wiki/Manager/Scoring) | The Scoring module supports calculating **analytic models** to evaluate your data, and use the results to drive workflow, merge documents, etc. |
| [Worklists](/quandis/Configuration-Guide/wiki/Manager/Worklists) | The Manager role enables additional functionality to the [Processor Worklists](/quandis/Configuration-Guide/wiki/Processor/Worklists). |

# Main Menu

The Main Menu provides permission driven links to [Home Pages](#Home-Pages).

1. The `Home` menu option will redirect to [Worklists](/quandis/Configuration-Guide/wiki/Manager/Worklists) by default
2. The `Sign out` menu option is used to sign out of the system
3. The `Search` input on the main menu allows for finding matching records based on configured `Search Terms` and `Filters`
4. The `Notifications` menu option will render any configured notifications for the current page

![ManagerMainMenu.png](/quandis/.attachments/ManagerMainMenu-1bdd7870-9e5c-4f67-a669-02b80ef2889f.png)

# Home Pages

Home Pages work in accordance with [Processor Home Pages](/quandis/Configuration-Guide/wiki/Processor#home-pages) and allow managers to search, select, update, create, delete and export records.

## Dashboard

The `Dashboard` panel will render aggregates of `Dimensions` and configured `Custom Dimensions`.

1. Clicking the Refresh option from the dashboard menu will refresh the results when cached
2. The `Options` menu allows for grouping by `Dimension` or configured `Custom Dimension` as well as applying a `Filter`
3. Clicking the `Primary Link` from the dashboard results will render the detail in the [Search Results](#search-results) panel

![ManagerContactHomeDashboard.png](/quandis/.attachments/ManagerContactHomeDashboard-c44e160c-1187-48f7-8848-64a7da30fa3d.png)

## Pivot

The ```Pivot``` panel will render a pivot table using ```Dimensions``` and configured ```Custom Dimensions```.

1. Clicking the Refresh option from the dashboard menu will refresh the results when cached
2. The ```Options``` menu allows for pivoting by ```Status``` by any ```Dimension``` or configured ```Custom Dimension```, applying ```Filters``` and selecting the aggregate output
3. Clicking the ```Pivot``` option from the dashboard header will prompt for a custom pivot using any ```Dimension``` or configured ```Custom Dimension```
4. Clicking the aggregate link from the dashboard results will render the detail in the [Search Results](#search-results) panel

![ManagerContactHomePivot.png](/quandis/.attachments/ManagerContactHomePivot-7baddf87-8512-46b1-8fc6-7faaf7dc99ef.png)

## Charts

The ```Charts``` panel will render a pie chart for each ```Dimension``` and configured ```Custom Dimension```.

- Clicking a slice from a pie chart will render the detail in the [Search Results](#search-results) panel

## Search Results

The ```Search Results``` panel will render all matching records by using the ```Search``` input on the [Main Menu](#main-menu).

The Manager role enables additional functionality to the [Processor Search Results](/quandis/Configuration-Guide/wiki/Processor#search-results):

- Drag-and-drop a file onto the ```Search Results``` panel to import the data using a valid ```Import File Template```
- [Options](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#options-menu)
  - Column Designer for customizing the columns rendered for the `Search Results`
- [Custom Options](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#custom-options-menu)

# Summary Pages

Home Page [Search Results](#search-results) will redirect to the `Summary Page` for a selected record.

The Manager role enables additional functionality to the [Processor Summary Pages](/quandis/Configuration-Guide/wiki/Processor#summary-pages):

- Generic ```Children``` also include ```Import Results```, ```Linked Objects```, ```Service Requests```, ```Subscriptions``` and ```Workflows```