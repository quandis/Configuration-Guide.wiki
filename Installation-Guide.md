[[_TOC_]]

# Overview

Installation of Quandis Business Objects is typically done via Powershell.

Prerequisites include:

- An instance of MSSQL
- A web server running IIS

A quick overview of steps:

- Install the qbo4.Infrastructure Powershell module
  - Set a credential to access Quandis' private Nuget feed
- Download a Nuget package containing QBO `.dacpac` files
- Install or update the database
  - Create a connection string for the QBO application tier to use
- Download a Nuget package containing QBO web deployment package
- Install the web deployment package


# Prep Quandis' Powershell Module

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
Install-module qbo4.Infrastructure
Import-module qbo4.Infrastructure
```

## Configure Quandis' Nuget Feed

To access Quandis' private Nuget feed, Quandis will provide you with an access token to access our feed [hosted in Devops](https://docs.microsoft.com/en-us/azure/devops/artifacts/get-started-nuget?view=azure-devops). This requires use of Microsoft's [Azure Artifacts Credential Provider](https://github.com/microsoft/artifacts-credprovider#azure-artifacts-credential-provider).

```
iex "& { $(irm https://aka.ms/install-artifacts-credprovider.ps1) }"
set-qbocredential -uri https://pkgs.dev.azure.com/quandis -Username quandis -Password {token}
```

# Database Installation

The QBO database is installed or updated via `.dacpac` files. The following steps must be run on a machine that as network access to the target database. 

## Download the Nuget package containing `.dacpac` files

```
$packagePath = get-qbopackage qbo3.Fintech.dacpacs
```

Powershell will display the folder that the `.dacpac` files were installed to.

> If Quandis has designed custom database components for you, the name of the `.dacpac` Nuget package may be different than the standard `qbo3.Fintech.Dacpac`. 

At the end of the installation, the `.dacpac` files will be on the machine running Powershell. The `$packagePath` variable stored that location, for use in the next step.

## Publish the `.dacpac` to the target database

The `publish-qboSqlDatabase` Cmdlet will create or update a database. Parameters required include:

|Parameter|Description|
|-|-|
|database|Name of the MSSQL database being created or updated.|
|connectionString|A connection string with permissions to create or modify databases on the target MSSQL server.|
|dacpacPath|The full path to the `Fintech.dacpac` installed in the previous step.|

```
$databaseName = 'qbo'
$connection = 'Data Source=(localdb)\MSSQLLocalDB;Integrated Security=True;'
$dacpacPath = "$($packagepath)\content\Fintech.dacpac"
publish-qbosqldatabase $databaseName $connection $dacpacPath -verbose
```

> Powershell variables are used for clarity above. You can pass their values directly to `publish-qbodatabase` if you wish.

## Create a SQL user for the QBO application to use

> The following step is only required on the first installation of QBO. If you are updating an existing QBO application, please skip this step.

Database administrators are welcome to generate a dedicated connection string for the QBO application to use. For simplicity, if you wish to create a custom SQL login and associated connection string for the QBO application via `qbo4.Infrastructure`:

```
$username = "login@quandis.com"
set-qbosqluser -ConnectionString $connection -Database $databaseName -UserName $username
```

or, if you wish to specify the password:

```
$username = "login@quandis.com"
$password = "abcd!1234"
set-qbosqluser -ConnectionString $connection -Database $databaseName -UserName $username -password $password
```

This command will:

- generate a random password
- create a SQL login for `$username`
- create a SQL user in the `$database` mapped to the SQL login
- return a connection string to be used in QBO's `web.config`

Parameters required include:

|Parameter|Required|Description|
|-|-|-|
|Database|Yes|Name of the MSSQL database being created or updated.|
|ConnectionString|Yes|A connection string with permissions to create logins and users on the target MSSQL server.|
|UserName|Yes|Name of the SQL login and SQL user to be created.|
|Password|No|Password for the `username` being created. If not specified |

# Web Server Installation

The following steps should be run in Powershell from the machine hosting IIS. 

## Install IIS and Web Deploy

The following command will ensure that Windows IIS 10 components required by QBO are installed, including Microsoft WebDeploy.

```
Install-qboWebServer
```

## Download the Web Deployment Package

```
$webpackagepath = get-qbopackage qbo3.Fintech.Web
```

## Set up a website

The next step will create or update a website on IIS to host QBO.

```
$website = "Default Web Site"
$hostHeader = "qbo.acme.com"
$sslcertificate = "wildcard.acme.com"
set-qboWebsite -name $website -hostheader $hostHeader -sslcertificate $sslcertificate
```

Parameters include:

|Parameter|Required|Description|
|-|-|-|
|Site|Yes|Name of the website to install to.|
|HostHeader|No|Name of host header to bind to site.|
|SslCertificate|No|Name of SSL certificate to use for securing the site.|

## Install QBO to the website

```
$webpackage = "$($webpackagepath)\content\qbo3.Fintech.Local.zip"
$webparameters = @{"qbo.Default-Web.config Connection String" = "{connection string created when installing the QBO database above}"}

Publish-qboWebsite -PackagePath $webpackage -SiteName $website -Parameters $webparameters -verbose
```

> The `$webpackage` variable above should point to a `.zip` file downloaded as part of a nuget package. For example: 

```
C:\Users\{user name}\.nuget\qbo3.FinTech.Web\{version}\content\qbo3.Fintech.Local.zip
```

> If you are installing another package, this path may vary.

# Recap

```
# Prep Quandis' Powershell Module
Install-module qbo4.Infrastructure
Import-module qbo4.Infrastructure
set-qbocredential -uri https://pkgs.dev.azure.com/quandis -Username quandis -Password {token}

# Install the database
get-qboSqlDatabase qbo3.Fintech.Dacpac 
# - returns a path to a Nuget package with .dacpacs

$databaseName = 'qbo'
$connection = 'Data Source=(localdb)\MSSQLLocalDB;Integrated Security=True;'
$dacpacPath = 'C:\Users\{your Windows username}\.nuget\packages\qbo3.fintech.dacpacs\{version}\content\Fintech.dacpac'
publish-qbosqldatabase $databaseName $connection $dacpacPath 
# - creates or updates the database

$username = "login@quandis.com"
set-qbosqluser -ConnectionString $connection -Database $databaseName -UserName $username
# - emits a connection string to use in web.config
```


