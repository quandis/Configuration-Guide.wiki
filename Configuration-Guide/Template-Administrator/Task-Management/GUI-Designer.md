[[_TOC_]]

# Overview

The Task Management module comes with a powerful GUI designer which can be used by a power user to design a Task Template from the custom options menu found within the [Summary Page](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management#summary-page).

# Form

The Form tab allows for customizing the layout and properties of elements within the form.  Select the form, form actions, row or field to make changes.

- [Form](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Form)
- [Form Action](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Form-Action)
- [Row](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Row)
- [Field](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Field)

_Ensure 'Save' is clicked when you are done editing the element before selecting a new one, otherwise your changes will be lost._

![image.png](/quandis/.attachments/image-f25228d2-cf97-45a9-b12e-e3f35f4da2c1.png)

# JavaScript

The JavaScript tab allows a poweruser to edit the underlying custom JavaScript for the Task Template.

Common uses include:

- [Field Watch](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Form#field-watch)

![image.png](/quandis/.attachments/image-d9686e68-e850-4f21-8f33-8e9fda5c3bb8.png)

# XSLT

The XSLT tab allows the viewing of the underlying XSLT files that make up the Task Template's design.

These files are generated automatically upon Task Template creation. In a typical scenario modifying of these files is unnecessary. However, when designing a form, it is helpful to be able to understand the 'whole picture' of the underlying implementation for design and debugging purposes.

![image.png](/quandis/.attachments/image-61349b0d-7855-4a6f-9504-30c39eae0601.png)

# Preview

The Preview tab can be used to render the current design of the form.

The initial panel will allow you to enter an ID to use as test data for the preview.  The ID relates to the Task Template's `Applies To` property (otherwise known as the parent).

![image.png](/quandis/.attachments/image-7d9293bf-ab4d-48da-8a82-ff151ac3620f.png)

## Mapped Value

The SummaryXml method for [Preview](#preview) will render the parent xml for use with mapping custom values such as [Form Title](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer/Form#title).  For more information on creating mapped values from xml please visit [www.w3schools.com](https://www.w3schools.com/xml/xpath_syntax.asp).
