[[_TOC_]]

# Overview

The `Aspose-Xml` plugin enables Microsoft Word mail merges **without the need to write custom queries**.

# Inject Data

When generating a document the `Summary` data for the parent will be used to supply data as normalized references for use with Microsoft Word mail merge functionality.

| Example | Description |
| - | - |
| `Address` | Merges the first instance of an `Address` element. |
| `ContactItem.1.LastName` | Merges the first contact's `LastName` element. |
| `ContactItem.-.LastName` | Merges the last contact's `LastName` element. |
| `MyTask.MyQuestion` | Merges a **MyQuestion** user-defined field from a `Task` called **My Task**. |
