[[_TOC_]]

#Overview

This tutorial discusses setting up a new File Object Repository which can be found on the Configuration page located under the Design menu.

#Usage

##Navigate to the File Objects configuration page

 Click on the "File Objects" link located to the left of the Configuration page.

![File Objects Navigate.png](/quandis/.attachments/File%20Objects%20Navigate-c4c2eb12-a30a-40fe-9fdf-3c8f8601087d.png)

##Add a File Object Repository

Click on the + icon to add a new File Object Repository.  You can also click the name of an existing File Object to edit the properties.

![File Objects Add.png](/quandis/.attachments/File%20Objects%20Add-2045b2fd-fa35-4576-82eb-5cf31f57cad0.png)

##Enter the properties of the File Object Repository

Enter the File Object Repository properties
- Give your repository a name.
- Specify a type for your repository.
- Enter the URI to the repository.  Common URI formats include:
  - S3 - https://{Name of S3 Bucket}.s3-accelerate.amazonaws.com/
  - Local - C:\inetpub\wwwroot\upload
  - UNC - \\\ServerName\SharedFolder\
- Specify whether or not your repository supports compression.
- Specify if you would like to set credentials for this repository.  By selecting yes, you can enter a Username and Password which uses basic authentication.
- Click the "Save" button to save your changes.

![File Objects Properties.png](/quandis/.attachments/File%20Objects%20Properties-33b6faa8-005c-42aa-8249-468868a1110e.png)
