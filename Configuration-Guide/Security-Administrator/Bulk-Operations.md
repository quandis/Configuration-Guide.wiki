[[_TOC_]]

# Overview

Bulk operations are available by default for the Security Administrator role.  These operations appear in `Options` menus and `Custom Options` menus.

# Options Menu

The Options menu work in accordance with the [Manager Options Menu](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#Options-Menu).

# Custom Options Menu

The Custom Options Menu allows for `Module` specific `Methods`.

## User Accounts

| **Operation** | **Description** |
| - | - |
| Lock | Set the `Lockout` date and writes to the `Security Log` for the selected user accounts.  |
| Unlock | Clear the `Lockout` date and writes to the `Security Log` for the selected user accounts. |
| Activate | Set the `Active` flag to true and writes to the `Security Log` for the selected user accounts. |
| Deactivate | Set the `Active` flag to false and writes to the `Security Log` for the selected user accounts. |
| Reset Password | Send a `Password Reset Message` to the selected user accounts where the `Active` flag is set to true.
| Add Role | Add a `Role` to the selected user accounts.  |
| Remove Role | Remove a `Role` from the selected user accounts. |

![SecurityAdministratorUserAccountSearch.png](/quandis/.attachments/SecurityAdministratorUserAccountSearch-cac9b253-9236-4765-82fe-9e8a3b03627e.png)

## Group Access

| **Operation** | **Description** |
| - | - |
| Grant Access | Grant select, insert, update or delete access to the selected `Role`, `Organization` or `User Account` for the selected records. |
| Grant Access (Include Related) | Grant select, insert, update or delete access, to the selected `Role`, `Organization` or `User Account`, for the selected records and `Ancestors`. |
| Revoke Access | Remove access to the selected `Role`, `Organization` or `User Account` for the selected records. |
