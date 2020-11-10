[[_TOC_]]

# Overview

Quandis Business Objects (QBO) is a suite of software modules that make it easy for businesses to automate their processes.  Much as Microsoft (MS) Office integrated word processing, spreadsheets, slides and more into a suite of personal productivity tools, QBO offers workforce management, document management, analytics, accounting, workflow and more as a suite of corporate productivity tools.

| Module | Description |
| - | - |
| Accounting | Create and manage invoices, set up rules for automatic approval, rejections and reviews, credit card processing. |
| Buckets | Manage buckets of data with imports, workflow and delivery. |
| CRM | Import or create companies and individuals, tracking messages, tasks, documents and accounting data. |
| Document Management | Document management including the ability to generate, deliver, store, and manage documents.  |
| Import Files | Drag-and-drop files to easily construct import routines. |
| Labels | Tag records with labels to easily identify for processing. |
| Messaging | Messaging includes sending and receiving messages to email recipients with attachments. |
| Process Management | Manage the end-to-end lifecycle of business processes, including outsourcing to third parties, launching workflows, tracking tasks, documents and accounting data. |
| Reports | Schedule customizable report queries with delivery options. |
| Scoring | Create analytic models to evaluate your data, and use the results to drive workflow, merge documents, etc. |
| Task Management | Tasks provide the ability to create dynamic forms for gathering data either from users or automation. |
| Workflow | Implement flowcharts that orchestrate data flows, user tasks, document creation and delivery, analytics and systems integration. |
| Worklists | Worklists provide management of work to be completed. |

# Roles

Baseline `Roles` are included in the `Security Package` and control functional permissions to all modules.

- Users may be a `Member` of multiple `Roles`
- `Roles` can be customized using `Permissions`

| Feature | [Processor](/quandis/Configuration-Guide/wiki/Processor) | [Manager](/quandis/Configuration-Guide/wiki/Manager) | [Template Administrator](/quandis/Configuration-Guide/wiki/Template-Administrator) | [Security Administrator](/quandis/Configuration-Guide/wiki/Security-Administrator) | [Rules Administrator](/quandis/Configuration-Guide/wiki/Rules-Administrator) | [Configuration Administrator](/quandis/Configuration-Guide/wiki/Configuration-Administrator) |
| - | - | - | - | - | - | - |
| Accounting | [Yes](/quandis/Configuration-Guide/wiki/Processor#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Manager#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Accounting) | | | |
| Buckets | [Yes](/quandis/Configuration-Guide/wiki/Processor#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Manager/Buckets) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Buckets) | | | |
| CRM | [Yes](/quandis/Configuration-Guide/wiki/Processor#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Manager/CRM) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/CRM) | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/CRM-Configuration) |
| Document Management | [Yes](/quandis/Configuration-Guide/wiki/Processor/Document-Management) | [Yes](/quandis/Configuration-Guide/wiki/Manager/Document-Management) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Document-Management) | | | |
| Import Files | | [Yes](/quandis/Configuration-Guide/wiki/Manager/Import-Files) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files) | | | |
| Labels | [Yes](/quandis/Configuration-Guide/wiki/Processor#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Manager#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Labels) | | | |
| Messaging | [Yes](/quandis/Configuration-Guide/wiki/Processor/Messaging) | [Yes](/quandis/Configuration-Guide/wiki/Manager/Messaging) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Messaging) | | | |
| Process Management | [Yes](/quandis/Configuration-Guide/wiki/Processor#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Manager#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Process-Management) | | | |
| Reports | [Yes](/quandis/Configuration-Guide/wiki/Processor#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Manager#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Reports) | | | |
| Scoring | [Yes](/quandis/Configuration-Guide/wiki/Processor#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Manager/Scoring) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring) | | | |
| Task Management | [Yes](/quandis/Configuration-Guide/wiki/Processor/Worklists#members) | [Yes](/quandis/Configuration-Guide/wiki/Manager#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management) | | | |
| Workflow | | [Yes](/quandis/Configuration-Guide/wiki/Manager#home-pages) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Workflow) | | | |
| Worklists | [Yes](/quandis/Configuration-Guide/wiki/Processor/Worklists) | [Yes](/quandis/Configuration-Guide/wiki/Manager/Worklists) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Worklists) | | | |
| Bulk Operations | | [Yes](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations) | [Yes](/quandis/Configuration-Guide/wiki/Template-Administrator/Bulk-Operations) | [Yes](/quandis/Configuration-Guide/wiki/Security-Administrator/Bulk-Operations) | | |
| Manage User Accounts | | | | [Yes](/quandis/Configuration-Guide/wiki/Security-Administrator/User-Accounts) | | |
| Manage Security Roles | | | | [Yes](/quandis/Configuration-Guide/wiki/Security-Administrator/Roles) | | |
| Manage Group Access | | | | [Yes](/quandis/Configuration-Guide/wiki/Security-Administrator#Group-Access) | | |
| Restrict IP Addresses | | | | [Yes](/quandis/Configuration-Guide/wiki/Security-Administrator#IP-Addresses) | | |
| Configure Rules Matrix | | | | | [Yes](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices) | |
| Manage Linked Objects | | | | | [Yes](/quandis/Configuration-Guide/wiki/Rules-Administrator/Linked-Objects) | |
| Enforce Business Rules | | | | | [Yes](/quandis/Configuration-Guide/wiki/Rules-Administrator/Business-Rules) | |
| Configuration Overrides | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Overrides) |
| Data Performance Tuning | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Data-Tuning) |
| Logging | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Logging) |
| Module Configuration | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Module-Configuration) |
| Plugins | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Setup-Packages) |
| Queuing | | [Yes](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#batch-apply) | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Queuing) |
| Custom Routes | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Custom-Routes) |
| Custom Style Sheets | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Style-Sheets) |
| Main Menu Editor | | | | | | [Yes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Main-Menu) |

# Definitions

The following definitions apply to all QBO documentation:

| Term | Definition |
| - | - |
|QBO|Quandis Business Objects, a platform comprising document management, workflow management, analytics, customer relationship management, accountings and more.|
|Method Signature|The invocation of a specific piece QBO functionality, in the format: <br/>`{ClassName}/{Operation}?{Parameters}`<br/><br/>Examples include:<br/><br/>`Contact/Save?FirstName=Adam&LastName=Apple`<br/>`Message/Send?To=aapple@me.com&Subject=Hello`<br/>`Document/Generate?Template=Welcome Letter`
|Module|A group of related classes. For example, the Accounting module comprises the classes LedgerTemplate, Ledger, LedgerItem, etc.|
|ClassName|A class (or database table) that manipulates and stores data, and typically offers additional functionality. For example, the Message class stores messages, and can send and receive email.|
|Operation|A function offered by a class, such as Search, Save or Send (in the class of emailing messages).|
|Parameters|Key value pairs passed to a QBO method signature. For example, `Contact/Save?FirstName=Adam&LastName=Apple` has two parameters: <br/><br/> `FirstName=Adam`<br/>`LastName=Apple`<br/><br/>When specifying more than one parameter, the parameters should be separated by an ampersand `&`.|
|Home Page|A dashboard view of all records in class, typically including the ability to search for records using smart search, or by clicking on a portion of a dashboard.<br/><br/>For example the Organiztion home page:<br/> ![image.png](/quandis/.attachments/image-3a1d8c5c-78ef-4873-8229-7da50166cc42.png =400x)|
|Summary Page|A view of a single record in a class, with panels for related ancestors and descendants.<br/><br/>For example, the Organization summary page:<br/> ![image.png](/quandis/.attachments/image-a0378e5c-92c1-4f65-af4e-fb916ff202f5.png =400x)|

# Page Hierarchy

The Configuration Guide uses the following layout to present modules and features as they pertain to a `Role`.

- [Role](#Role)
  - Bulk Operations
  - [Module](#Module)
    - [Feature](#Feature)
  - [Feature](#Feature)

## Role

See [Roles](#Roles).

Overview

- [Feature](#Feature)
- [Module](#Module)

Main Menu

- Works in accordance with [Base Role](#Roles) Main Menu.

Home Pages

- Works in accordance with [Base Role](#Roles) Home Pages.

Summary Pages

- Works in accordance with [Base Role](#Roles) Summary Pages.

## Module

See [Modules](#Overview).

Overview

- [Feature](#Feature)

Home Page

- Works in accordance with [Role](#Role) Home Pages.

Summary Page

- Works in accordance with [Role](#Role) Summary Pages.
- `Custom Options`
- `Panels`

Plugins

## Feature

Works in accordance with the [Module](#Module) layout where applicable.

- Must contain an **Overview** heading
- Must contain consistent heading layout with other [Features](#Feature) of the [Module](#Module) or [Role](#Role)

