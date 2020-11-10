[[_TOC_]]

# Overview

The Scoring module supports creating **analytic models** to evaluate your data, and use the results to drive workflow, merge documents, etc.

- [Auditing](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring/Auditing)

# Home Page

The `Score` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#home-pages).

# Summary Page

The `Score` Summary Pages work in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Method](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#method)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Score` template to a new template. |

| **Configuration Panel** | **Description** |
| - | - |
| Items | `Items` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results) and are used to calculate a `Score`. |

# Plugins

Scoring contains pre-packaged plugins commonly used for calculating data.

## Score Engine

Set the `Score Engine` for a `Score` template to set the engine to be used with calculating the `Score`.

| **Score Engine** | **Description** |
| - | - |
| [ExcelEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring/ExcelEngine) | Perform analytics leveraging Microsoft Excel spreadsheets to perform calculations. |
| [MatrixEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring/MatrixEngine) | Perform analytics leveraging the [Rules Engine](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices). |
| [TextParsingEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring/TextParsingEngine) | Perform analytics leveraging Optical Character Recognition (OCR) against a document. |
| [XsltEngine](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring/XsltEngine) | Perform analytics transforming XML with an XSLT transform. |
