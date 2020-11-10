[[_TOC_]]

# Overview

Tasks provides the ability to create dynamic forms for gathering data either from users or automation.

- [Choose Layout](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/Choose-Layout)
- [GUI Designer](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer)
- [Coding with XSLT](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/Coding-with-XSLT)

# Home Page

The `Task` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#home-pages).

## Search Results

The `Task` Search Results work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results).

- [Custom Options](/quandis/Configuration-Guide/wiki/Template-Administrator/Bulk-Operations#task)

# Summary Page

The ```Task``` Summary Page works in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types)
- [Custom Statuses](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-statuses)
- [Extranet](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#extranet)
- [Repeatability](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#repeatability)
- [Method](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#method)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Task` template to a new template. |
| [Choose Layout](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/Choose-Layout) | Choose a layout template for the `Task` template.  The default layout renders with `Task` questions. |
| Create a Worklist | Create a new ```Worklist``` template and bind to bind to the ```Task``` template if one is not already assigned. |
| Create Schema | Create a new schema for the ```Task``` template. |
| Clear Cache | Clear the system cache for the ```Task``` template. |
| [GUI Designer](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer) | Navigate to the GUI Designer for the ```Task``` template. |

| **Configuration Panel** | **Description** |
| - | - |
| Questions | Manage custom fields for the `Task` template.  These can be created on the fly using the panel for the `Field Popup` Behavior. |
| [State Diagram](#State-Diagram) | The State Diagram panel allows application tier enforcement of Task status changes typically used in [Form Actions](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Form-Action). |
| Workflow Steps | View [Workflow](/quandis/Configuration-Guide/wiki/Template-Administrator/Workflow) steps the `Task` template is currently bound to. |

## State Diagram

The State Diagram panel allows application tier enforcement of Task status changes typically used in [Form Actions](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Form-Action).

- Enforce initial and final statuses
- Escalate through worklists by status for approval
- `Permission` enable which statuses are available by `User` or `Role`

![TemplateTaskTemplateStateDiagram.png](/quandis/.attachments/TemplateTaskTemplateStateDiagram-f85c5099-9531-407d-981f-f18e65b10b23.png)
