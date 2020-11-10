[[_TOC_]]

# Overview

Enforce `Business Rules` at the application tier using custom plugins.

# Home Page

The `Business Rule` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Rules-Administrator#home-pages).

# Summary Page

The `Business Rule` Summary Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Rules-Administrator#summary-pages).

| Custom Option | Description |
| - | - |
| Purge Cache | Calls the **PurgeCache** method for the assigned `Validator Plugin` and removes the `Business Rule` from `CacheConfiguration`. |

# Plugins

Business Rules include plugins for commonly used functionality and third parties.

## Rule Validation

Set the `Validator Plugin` property for the `BusinessRule` to determine which plugin should be used to enforce validation.

| Validator Plugin | Description |
| - | - |
| [RuleValidator](/quandis/Configuration-Guide/wiki/Rules-Administrator/Business-Rules/RuleValidator) | Set the `Validator` property to a valid XSLT file to perform validation against an XML document. |


