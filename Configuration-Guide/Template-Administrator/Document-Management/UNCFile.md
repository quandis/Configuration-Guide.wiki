[[_TOC_]]

# Overview

The `UNCFile` repository plugin allows for remotely stored documents via a UNC accessible server.

- Use [Overrides](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Overrides) to set credentials

| Property | Type | Description |
| - | - | - |
| Name | String | **Required** - Unique name for the UNC folder repository. |
| Uri | String | UNC file path used to store documents. |
| Compression | Boolean | When true, document streams are compressed when calling WriteFile, and decompressed when calling ReadFile. |
| Settings | String | Parameter string of overrides to settings in the format of **Param1=Value&Param2=Value...** |

| Setting | Type | Description |
| - | - | - |
| DeleteParentDirectory | Boolean (Default is **False**) | Delete parent directory if it is empty after deleting a file. |
| DeleteParentDirectoryDepth | Numeric (Default is **1**) | How many parent directories to delete if they are empty after deleting a file. |
| DeleteParentProtectedFolderNames | String |  A pipe delimited string of directory names to exclude when deleting parent directories. |
| LogonProvider | Numeric (Default is **0**) | Logon type [enumeration](#Enumerations). |
| LogonType | Numeric (Default is **8**) | Logon provider [enumeration](#Enumerations). |

# Enumerations

Enumerations are used for `UNCFile` to drive connectivity parameters when authenticating.

| Enumeration | LogonProvider | LogonType |
| - | - | - |
| 0 | Default |  |
| 1 | WinNT35 |  |
| 2 | WinNT40 | Interactive |
| 3 | WinNT50 | Network |
| 4 |  | Batch |
| 5 |  | Service |
| 7 |  | Unlock |
| 8 |  | NetworkClearText |
| 9 |  | NewCredentials |
