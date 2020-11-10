[[_TOC_]]

# Overview

The Processor role is designed for users that perform daily operations assigned by a [Manager](/quandis/Configuration-Guide/wiki/Manager).

| Feature | Description |
| - | - |
| [Document Management](/quandis/Configuration-Guide/wiki/Processor/Document-Management) | Document Management includes imaging, generation and revision tracking. |
| [Messaging](/quandis/Configuration-Guide/wiki/Processor/Messaging) | Messaging includes sending and receiving messages to email recipients with attachments. |
| [Worklists](/quandis/Configuration-Guide/wiki/Processor/Worklists) | Worklists provide a dashboard view of all work to be completed. |

# Main Menu

The Main Menu provides permission driven links to [Home Pages](#Home-Pages).

1. The `Home` menu option will redirect to [Worklists](/quandis/Configuration-Guide/wiki/Processor/Worklists) by default
2. The [Get next item](#Get-next-item) menu option will redirect to the next most important [Task](/quandis/Configuration-Guide/wiki/Processor/Worklists#members)
3. The `Sign out` menu option is used to sign out of the system
4. The `Search` input on the main menu allows for finding matching records based on configured `Search Terms` and `Filters`
5. The `Notifications` menu option will render any configured notifications for the current page

![ProcessorMainMenu.png](/quandis/.attachments/ProcessorMainMenu-fffff782-bedc-4e8c-bdea-da5e25b1d1f9.png)

## Get next item

Clicking `Get next item` will start the next most important `Worklist Member`, which is usually a [Task](/quandis/Configuration-Guide/wiki/Processor/Worklists#members).  The first item in the list of active `Members` is started for the `User`.

> Note: `Start` and `Assigned Person` properties will be set for the `Member` when started.

Active `Members` include all of the following:

1. Does not have a completed or canceled date
2. Does not have a skipped date in the future
3. Is either assigned to the `User` or unassigned and the `User` is part of the `Worklist` team
4. The `Worklist` does not have a completed or canceled date

Active `Members` are ordered by:

1. `Member` is already assigned to the `User`
2. `Team` Priority (**9999999** if not set)
3. `Member` Priority (**9999999** if not set)
4. `Member` Sequence (**9999999** if not set)
5. `Member` Due Date 
6. Order the `Member` was added to the `Worklist`

# Home Pages

Home Pages allow processors to search, select, update, create and export records.

## Search Results

The `Search Results` panel will render all matching records by using the `Search` input on the [Main Menu](#main-menu).

> Note: All options within the search results panel are subject to permissions determined by the `Role`.

1. Clicking any `Column Name` will sort the search results in ascending or descending order
2. Clicking the `New` option from the search results menu will prompt for creating a new record
3. Clicking the `Refresh` option from the search results menu will refresh the results when cached
4. The `Custom Options` menu allows for `Module` specific `Methods` as well as refining the search results by `Column Name` and/or `Filter`
5. The `Options` menu allows for filtering by `Label`, exporting the results or viewing `Help` content
6. Clicking the `Primary Link` from the search results will redirect to the [Summary Page](#Summary-Pages)
7. Clicking the `Popout` link from the search results will create a panel for the [Summary Page](#Summary-Pages)
8. Clicking the `Edit` link from the search results will toggle the update view for the corresponding record

![ProcessorContactHomeSearchResults.png](/quandis/.attachments/ProcessorContactHomeSearchResults-b88df945-aae6-41aa-80fb-cd68587fe3ba.png)

# Summary Pages

Home page [search results](#search-results) will redirect to the Summary page for a selected record.

1. Clicking the `Hide` option will show/hide the panel
2. Clicking the `Advanced` option will expand/collapse the advanced view of the panel
3. Clicking the `Edit` button will toggle the update view
4. The `Custom Options` menu allows for `Module` specific `Methods`, `History` popout and `Help` content
5. `Child Classes` and configured `Children` operate in accordance with [search results](#search-results)
6. `Processes` and configured `Process Templates` operate in accordance with [search results](#search-results)
7. Generic `Children` operate in accordance with [search results](#search-results) which include `Contacts`, `Documents`, `Ledgers`, `Messages`, `Scores` and `Tasks`

![ProcessorContactSummary.png](/quandis/.attachments/ProcessorContactSummary-0ce1eeb6-e128-4199-a095-a07333a967c2.png)
