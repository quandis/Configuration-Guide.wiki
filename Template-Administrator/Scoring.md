[[_TOC_]]

# Overview

The Scoring module supports creating **analytic models** to evaluate your data, and use the results to drive workflow, merge documents, etc.

- [Auditing](/Configuration-Guide/Template-Administrator/Scoring/Auditing)

# Home Page

The `Score` Home Page works in accordance with [Home Pages](/Configuration-Guide/Template-Administrator#home-pages).

# Summary Page

The `Score` Summary Pages work in accordance with [Summary Pages](/Configuration-Guide/Template-Administrator#summary-pages).

- [Method](/Configuration-Guide/Template-Administrator/Properties#method)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Score` template to a new template. |

| **Configuration Panel** | **Description** |
| - | - |
| Items | `Items` work in accordance with [Search Results](/Configuration-Guide/Template-Administrator#search-results) and are used to calculate a `Score`. |

# Plugins

Scoring contains pre-packaged plugins commonly used for calculating data.

## Score Engine

Set the `Score Engine` for a `Score` template to set the engine to be used with calculating the `Score`.

| **Score Engine** | **Description** |
| - | - |
| [ExcelEngine](/Configuration-Guide/Template-Administrator/Scoring/ExcelEngine) | Perform analytics leveraging Microsoft Excel spreadsheets to perform calculations. |
| [MatrixEngine](/Configuration-Guide/Template-Administrator/Scoring/MatrixEngine) | Perform analytics leveraging the [Rules Engine](/Configuration-Guide/Rules-Administrator/Matrices). |
| [TextParsingEngine](/Configuration-Guide/Template-Administrator/Scoring/TextParsingEngine) | Perform analytics leveraging Optical Character Recognition (OCR) against a document. |
| [XsltEngine](/Configuration-Guide/Template-Administrator/Scoring/XsltEngine) | Perform analytics transforming XML with an XSLT transform. |
