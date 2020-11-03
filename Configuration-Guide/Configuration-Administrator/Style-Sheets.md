[[_TOC_]]

# Overview

Manage style sheets references for use with custom [Processes](/Configuration-Guide/Template-Administrator/Process-Management) and [Tasks](/Configuration-Guide/Template-Administrator/Task-Management).

# Home Page

The `Style Sheets` Home Page works in accordance with [Home Pages](/Configuration-Guide/Configuration-Administrator#home-pages).

## Add a Style Sheet

Specify a name and a path reference for a new Style Sheet file location.

| Path | Example | Description |
| - | - | - |
| **FileObject**`://`**Path** | Local://MyStyleSheets | Use a [File Object](/Configuration-Guide/Template-Administrator/Document-Management#Imaging), followed by `://`, to reference a style sheet path. |
| `/`**Path** | /MyStyleSheets | Prefix with a leading `/` to use a relative path within the website. |
| **Path** | MyStylesheets | Use a relative path for the website that exists within the **styles** folder. |

