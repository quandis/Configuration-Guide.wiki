[[_TOC_]]

# Overview

The Messaging module works in accordance with [Processor Messaging](/quandis/Configuration-Guide/wiki/Processor/Messaging).

# Home Page

The `Message` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Manager#home-pages).

## Search Results

The `Message` Search Results work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results).

> Note: Include an `AttachmentID` parameter, when sending an email using [Batch Apply](/quandis/Configuration-Guide/wiki/Manager/Bulk-Operations#batch-apply), to include the corresponding documents as email attachments.

## Send Messages

Easily send messages using a MS Excel file.

### Create a Message Template

Create a new ```Message Template``` by selecting HTML or Text from the ```New``` option within the ```Message Templates``` panel.

> Substitute values from the [batch](#Upload-a-Batch) by encompassing the column name with { and } (e.g. {FirstName}) for subject and message.
> To, Bcc and Cc will be used if included as column names.

1. Specify a name for the new ```Message Template```
2. Enter a subject for the message
3. Enter the body of the message

![ManagerSendMessagesNewTemplate.png](/quandis/.attachments/ManagerSendMessagesNewTemplate-7f9e6dba-6ef3-419b-a5c0-85495f425691.png)

### Upload a spreadsheet

1. Select a ```Message Template```
2. Drag-and-drop a valid MS Excel file to the ```Information Banner``` near the top of the screen
3. Click the ```Primary Link``` from the [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) to render a popout panel and view the sent messages

![ManagerSendMessagesUploadBatch.png](/quandis/.attachments/ManagerSendMessagesUploadBatch-0ecbdf0b-04c1-48e7-a060-d7a9fb8ac306.png)
