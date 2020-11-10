[[_TOC_]]

# Overview

The Configuration Administrator role is designed for users that maintain advanced configuration.

| Feature | Description |
| - | - |
| [CRM Configuration](/quandis/Configuration-Guide/wiki/Configuration-Administrator/CRM-Configuration) | Manage [States](/quandis/Configuration-Guide/wiki/Configuration-Administrator/CRM-Configuration#States) and [ZIP Codes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/CRM-Configuration#ZIP-Codes) for use by [Managers](/quandis/Configuration-Guide/wiki/Manager/CRM). |
| [Custom Routes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Custom-Routes) | Configure custom endpoints, with default parameters, to call a `Method Signature`. |
| [Data Tuning](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Data-Tuning) | Configure auditing, retention and entity relationships. |
| [Logging](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Logging) | Manage logging sources and the listeners responsible for message handling. |
| [Main Menu](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Main-Menu) | Configure the `Main Menu` to render `Permission` driven drop-downs, fly-outs, home page references or [Custom Routes](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Custom-Routes). |
| [Module Configuration](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Module-Configuration) | Manage `Types`, `Statuses`, `Templates`, `Operation` configuration or create new modules using the [Module Designer](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Module-Configuration/Module-Designer). |
| [Overrides](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Overrides) | Manage `Credentials` and third party plugins for `File Objects`, `Generators`, `Mail` and `Delivery`. |
| [Queuing](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Queuing) | Configure the queuing infrastructure, with [Calendars](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Queuing/Calendars) and [Schedules](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Queuing/Schedules), for use with processing `Method Signatures`. |
| [Setup Packages](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Setup-Packages) | Configure use of third party `Plugins` from NuGet repositories. |
| [Style Sheets](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Style-Sheets) | Manage style sheets references for use with custom [Processes](/quandis/Configuration-Guide/wiki/Template-Administrator/Process-Management) and [Tasks](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management). |

# Main Menu

The Main Menu provides permission driven links to template managed [Home Pages](#Home-Pages).

1. The `Configuration` menu option will redirect to the `Configuration` Home Page by default
2. The `Menu Designer` menu option will toggle the [Main Menu Designer](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Main-Menu)
3. Double clicking the `Recycle Application` menu option will reload the configuration on web and application servers
4. The `Sign out` menu option is used to sign out of the system
5. The `Search` input on the main menu allows for finding matching records based on configured `Search Terms` and `Filters`
6. The `Notifications` menu option will render any configured notifications for the current page

![ConfigurationMainMenu.png](/quandis/.attachments/ConfigurationMainMenu-f7f4e8ae-462f-446d-909e-c286e742fe2d.png)

# Home Pages

Home Pages work in accordance with [Manager Home Pages](/quandis/Configuration-Guide/wiki/Manager#home-pages).

## Search Results

Search Results work in accordance with [Manager Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results).

# Summary Pages

Summary Pages work in accordance with [Manager Summary Pages](/quandis/Configuration-Guide/wiki/Manager#summary-pages).

