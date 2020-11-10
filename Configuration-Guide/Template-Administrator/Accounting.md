[[_TOC_]]

# Overview

The Accounting module provides the ability to track ledger requirements.

# Home Page

The `Ledger` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#home-pages).

# Summary Page

The `Accounting` Summary Pages work in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

## Ledger

The `Ledger` Summary Page works in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types)
- [Custom Statuses](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-statuses)
- [Extranet](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#extranet)
- [Repeatability](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#repeatability)
- [Method](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#method)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Ledger` template to a new template. |
| Remove Invoice Matrix | Remove binding to the `Invoice Matrix`. |

| **Configuration Panel** | **Description** |
| - | - |
| Items | `Items` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results) and allow for configuring line items within a `Ledger`. |
| Invoice Matrix | The `Invoice Matrix` works in accordance with the [Rules Engine](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices) and expects a `Measure` for **AttachmentTemplate** ([Document Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Document-Management) name) used for creating an invoice when the `Ledger` is approved. |
| Item Types | `Item Types` work in accordance with [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-types) and are used for the `Ledger Item` type list. |
| Item Statuses | `Item Statuses` work in accordance with [Custom Statuses](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#custom-statuses) and are used for the `Ledger Item` status list. |

## Ledger Item

The `Ledger Item` Summary Page works in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Repeatability](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#repeatability)

| **Custom Option** | **Description** |
| - | - |
| Remove Matrix | Remove binding to the `Matrix`. |

| **Configuration Panel** | **Description** |
| - | - |
| Matrix | The `Matrix` works in accordance with the [Rules Engine](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices) and is used for setting the properties of a `Ledger Item` when calculated. |
