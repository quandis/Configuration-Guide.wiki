[[_TOC_]]

# Overview

The `LocalFile` repository plugin allows for locally stored documents on the web or application server.

| Property | Type | Description |
| - | - | - |
| Name | String | **Required** - Unique name for the local folder repository. |
| Uri | String | Local file path used to store documents. |
| Compression | Boolean | When true, document streams are compressed when calling WriteFile, and decompressed when calling ReadFile. |
| Settings | String | Parameter string of overrides to settings in the format of **Param1=Value&Param2=Value...** |

| Setting | Type | Description |
| - | - | - |
| DeleteParentDirectory | Boolean (Default is **False**) | Delete parent directory if it is empty after deleting a file. |
| DeleteParentDirectoryDepth | Numeric (Default is **1**) | How many parent directories to delete if they are empty after deleting a file. |
| DeleteParentProtectedFolderNames | String |  A pipe delimited string of directory names to exclude when deleting parent directories. |
