[[_TOC_]]

# Overview

The `PdfEdit` plugin uses a Dataset to remove unwanted text from existing PDF documents.

# Inject Data

Specify a 'Method' for the 'Document` template that returns a dataset.

| Field | Type | Description |
| - | - | - |
| StartTextInPage | String | Starting text to be removed from the document. |
| EndTextInPage | String | Ending text to be removed from the document. |
| AttachmentID | Numeric | ID of the `Document` to be altered. |
| StartPageExclude | Boolean | Include the first page when removing text. |
| EndPageExclude | Boolean | Include the last page when removing text. |
| AttachmentTypeAppend | String | Text appended to the `Type` property of the `Document`. |
| NewAttachmentType | String | New `Type` for the `Document`. |
