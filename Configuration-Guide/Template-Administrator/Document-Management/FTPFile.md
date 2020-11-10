[[_TOC_]]

# Overview

The `FTPFile` repository plugin allows for storing documents on a remotely accessible FTP, SFTP or FTPS server.

- Use [Overrides](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Overrides) to set credentials

| Property | Type | Description |
| - | - | - |
| Name | String | **Required** - Unique name for the FTP folder repository. |
| Uri | String | URL of the FTP, FTPS or SFTP server. |

> Note: The default port number is 22.  Append the port number to the Uri in order to utilize a different port number (e.g. ftp.myserver.com:28).