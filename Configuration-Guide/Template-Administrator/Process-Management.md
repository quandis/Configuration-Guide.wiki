[[_TOC_]]

# Overview

Power users can define process templates that drive powerful behaviors, including:

- Define a workflow to be launched when a process is created
- Define a ledger to be created to track the costs associated with the process
- Define a group of vendors eligible to work (be assigned to) the process
- Define a group of users eligible to work on the process

Rules that may seem simple at first can quickly grow complicated, and process templates help manage this complexity. For example, assume you wish to launch a foreclosure workflow whenever a foreclosure process is created. If you have state-specific foreclosure workflows, the process template can be used to leverage a matrix to decide which workflow to launch (based on state and any other data points you choose).

## Referral Tasks

Frequently, a `Process` is intended to be a child of something else, such as an `Organization` or `Property`. When defining a `Process` template, the `Applies To` property is used to identify the appropriate parent.

If you want to enable users to add a `Process` and it's parent simultaneously, you must create a `Task` to facilitate entry of the parent properties:

| **Property** | **Description** |
| - | - |
| Applies To | The `Task` template's `Applies To` must be `Process` or a `Sibling`. |
| Type | The `Task` template's `Type` column must be **Referral**. |

For example, to add a `Contract Negotiation` process while creating it's parent `Organization` record at the same time, create a `Task Template` as follows:

- `Template`: `New Company and Contract`
- `ParentObject`: `Process`
- `Type`: `Referral`

Use the [GUI Designer](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer) to create `Questions` within the `Task` that bind to the parent fields.

# Home Page

The `Process` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#home-pages).

# Summary Page

The `Process` Summary Page works in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types)
- [Custom Statuses](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-statuses)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Process` template to a new template. |
| Form Designer | Navigate to the Form Designer, that works in accordance with [GUI Designer](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer), for the `Process` template. |

| **Configuration Panel** | **Description** |
| - | - |
| Workflow Matrix | `Workflow Matrix` must have an `Ouput` named `DecisionTemplate` in order to automatically create a `Workflow` based on a [Rules Engine](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices). |
| Ledger Matrix | `Ledger Matrix` must have an `Ouput` named `LedgerTemplate` in order to automatically create a `Ledger` based on a [Rules Engine](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices). |
| State Diagram | Works in accordance with [Task State Diagram](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management#State-Diagram) and allows application tier enforcement of `Status` changes when a `Process` is saved. |
| Custom Open Reasons | Works in accordance with [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types) and limits the `Open Reason` drop down list for a `Process`. |
| Custom Close Reasons | Works in accordance with [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types) and limits the `Close Reason` drop down list for a `Process`. |

# Plugins

Process Management includes plugins for commonly used `Process` objects.

## Mortgage Siblings

Set the `Sibling` property to determine the `Process` based object to use for the template.

| **Sibling** | **Description** |
| - | - |
| Auction | Extends the `Process` table with Auction specific properties. |
| Bankruptcy | Extends the `Process` table with Bankruptcy specific properties. |
| Bid At Sale | Extends the `Process` table with Bid At Sale specific properties. |
| Cash For Keys | Extends the `Process` table with Cash For Keys specific properties. |
| Closing | Extends the `Process` table with Closing specific properties. |
| Deed In Lieu | Extends the `Process` table with Deed In Lieu specific properties. |
| Deficiency | Extends the `Process` table with Deficiency specific properties. |
| Eviction | Extends the `Process` table with Eviction specific properties. |
| Foreclosure | Extends the `Process` table with Foreclosure specific properties. |
| Litigation | Extends the `Process` table with Litigation specific properties. |
| Loan Modification | Extends the `Process` table with Loan Modification specific properties. |
| Note Sale | Extends the `Process` table with Note Sale specific properties. |
| Property Inspection | Extends the `Process` table with Property Inspection specific properties. |
| REO | Extends the `Process` table with REO specific properties. |
| Short Sale | Extends the `Process` table with Short Sale specific properties. |
| Suit On Note | Extends the `Process` table with Suit On Note specific properties. |
| Title | Extends the `Process` table with Title specific properties. |
| Valuation | Extends the `Process` table with Valuation specific properties. |
