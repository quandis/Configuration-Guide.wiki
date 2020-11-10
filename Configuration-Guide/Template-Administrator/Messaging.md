[[_TOC_]]

#Overview

Messaging provides the ability to generate, send and manage messages.

# Home Page

The `Message` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#home-pages).

## Add a Message Template

Create a new `Message` template using HTML, text or an XSLT transform.  The field selector at the end of `Subject` and `Body` fields allows for merging data from the parent.

Add the following to include a download link for the first document:

```xml
<a href="{BaseUrl}/Attachment/Attachment.ashx/Download?ID={//AttachmentItem[1]/AttachmentID}">Download</a>
```

Add the following to include a download link for the most recently uploaded document with a template of **My Template**:

```xml
<a href="{BaseUrl}/Attachment/Attachment.ashx/Download?ID={//AttachmentItem[AttachmentTemplate='My Template'][last()]/AttachmentID}">Download</a>
```

Add the following to include a one time access link when the parent of the `Message` is a `Task`.

```xml
<a href="{BaseURL}/Decision/ImportForm.ashx/Summary?ID={ObjectID}&ApiKey={SecurityToken:User:Reason}">Complete Task</a>
```

> Note: You can reuse a generated `APIKey` within the same message by replacing **{SecurityToken:User:Reason}** with **{SecurityToken}** for additional links.

# Summary Page

The `Message` Summary Pages work in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages).

- [Custom Types](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#Custom-Types)
- [Custom Statuses](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#Custom-Statuses)
- [Extranet](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#Extranet)
- [Method](/quandis/Configuration-Guide/wiki/Template-Administrator/Properties#method)

| **Custom Option** | **Description** |
| - | - |
| Copy | Copy the `Message` template to a new template. |
| Compose | Compose a new message using the template. |

| **Configuration Panel** | **Description** |
| - | - |
| To | `To` works in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results) and allows for including **To** `Recipients` when a `Message` is created. |
| Cc | `Cc` works in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results) and allows for including **Cc** `Recipients` when a `Message` is created. |
| Bcc | `Bcc` works in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Template-Administrator#search-results) and allows for including **Bcc** `Recipients` when a `Message` is created. |
