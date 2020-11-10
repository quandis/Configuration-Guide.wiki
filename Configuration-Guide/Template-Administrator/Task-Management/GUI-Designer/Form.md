[[_TOC_]]

# Overview

Advanced editing of `Task` form's attributes and `Behaviors`.

![TemplateTaskGUIDesignerFormProperties.png](/quandis/.attachments/TemplateTaskGUIDesignerFormProperties-b2b52357-c835-46ab-bcaf-b01203bc8d81.png)

# ID

The "id" attribute of the `form` element.  The default value is "FormEdit" but could be altered for use with custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript).

```<form id="FormEdit"...```

# Title

The "title" attribute of the 'form' element.  The default value is a custom `Mapped Value` which points to the name of the `Task`.

Enter simple text for the title of the form (e.g. New Form).

```<form id="FormEdit" title="New Form"...```

Select a [Mapped Value](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#mapped-value) for the title of the form using the "Field Selection" popup.

![GUIFieldPopupTitle.png](/quandis/.attachments/GUIFieldPopupTitle-56621237-7180-46e4-84a8-f1356bece55e.png)

`<form id="FormEdit" title="{//ImportFormItem[ImportFormID = $ImportFormID]/ImportForm}"...`

Use [XSLT Extensions](/quandis/Configuration-Guide/wiki/Template-Administrator/XSLT-Extensions) to format a [Mapped Value](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#mapped-value) for the title of the form.

`<form id="FormEdit" title="{concat(//ImportFormItem[ImportFormID = $ImportFormID]/ImportForm, ' - ', format:today())}"...`

# Class

The "class" attribute of the `form` element.  The default value is "grid form-horizontal" but could be altered for use with custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript).

```<form id="FormEdit" title="New Form" class="grid form-horizontal"...```

# Field Watch

Advanced behavior which executes a custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript) function when a form field event is raised.

- Field(s) - List of fields to monitor for an event to be raised
- Event - Event raised, from any selected field, to cause execution of a custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript) function
- Method - Custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript) function executed when any selected field's event is raised
