[[_TOC_]]

#Overview

Fields make up the discrete elements on a `Task` form grouped by rows.

![TemplateTaskGUIDesignerFieldProperties.png](/quandis/.attachments/TemplateTaskGUIDesignerFieldProperties-d26c61a6-8de2-4d34-ad81-6bdf9e4e16df.png)

# Type

The type of field used to render within a row on a form.

```html
<input type="hidden"...
```

# Name

Applies to `Input` `Checkbox` `Dropdown` `Hidden` `Radio Buttons` `Read Only` `Text Area` `Upload` `Upload Matrix`

The "name" attribute of the `field` element.

Select a [Mapped Value](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#mapped-value) for the name, label, id and mapped value of the field using the "Field Selection" popup.

- Select "New Question" to create a [Question](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management#Questions) which creates a new mapping field for the `Task` template 

![GUIFieldPopupName.png](/quandis/.attachments/GUIFieldPopupName-71a97a7a-4c72-4195-ba5b-84a9ef275a7e.png)

```html
<input name="NewField"...
```

# Label

Applies to `Input` `Checkbox` `Dropdown` `Radio Buttons` `Read Only` `Section Header` `Text Area` `Upload`

The label used to identify the field when the form is rendered. See [Name](#name) for using the "Field Selection" popup to pre-populate.

![TemplateTaskGUIDesignerFieldLabel.png](/quandis/.attachments/TemplateTaskGUIDesignerFieldLabel-84fdad4d-63ff-48c4-8338-812ff02bccdc.png)

# ID

Applies to `Input` `Checkbox` `Dropdown` `Hidden` `Read Only` `Section Header` `Text Area` `Upload`

The "id" attribute of the `field` element.  See [Name](#name) for using the "Field Selection" popup to pre-populate or alter for use with custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript).

```html
<input id="NewField"...
```

# Mapped Value

Applies to `Input` `Checkbox` `Dropdown` `Hidden` `Radio Buttons` `Read Only` `Text Area`

The [Mapped Value](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#mapped-value) of the `field` element.  See [Name](#name) for using the "Field Selection" popup to pre-populate.

Use [XSLT Extensions](/quandis/Configuration-Guide/wiki/Template-Administrator/XSLT-Extensions) to format a [Mapped Value](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#mapped-value) for the value of the field.

```html
<input value="{concat(//ImportFormItem[ImportFormID = $ImportFormID]/ImportForm, ' - ', format:today())}"...`
```

# Default Value

Applies to `Checkbox`

The `field` element will be checked by default if the text returned from the [Mapped Value](#mapped-value) matches the "Default Value".

```html
<input type=checkbox>
  <xsl:if test="$ImportForm//NewField='abc'">
    <xsl:attribute name="checked">true</xsl:attribute>
  </xsl:if>
</input>
```

# Format

Applies to `Input`

Various formatting and validation options for `Date` `Numeric` `Phone` `SSN` `ZIP Code`.

```html
<input class="qbo-date"...
```

# Placeholder

Applies to `Input` `Text Area`

Embedded text within a `field` element typically used to represent a default value or formatting of the expected text and only rendered when there is no value entered.

![TemplateTaskGUIDesignerFieldPlaceholder.png](/quandis/.attachments/TemplateTaskGUIDesignerFieldPlaceholder-1a9af2f6-f431-464f-af70-50be40b30a93.png)

# Rows

Applies to `Text Area`

The number of rows to render for a `field` element for multi-line text.

```html
<texarea rows="10"...
```

# Require

Applies to `Input` `Checkbox` `Dropdown` `Radio Buttons` `Text Area` `Upload` `Upload Matrix`

Dictates whether a value for the `field` element is required during form validation.

```html
<input class="required"...
```

# Justify

Applies to `Input` `Dropdown` `Upload` `Upload Matrix`

Allows for a `field` element to be justified with a reason if a requirement is not met.

# Clean

Applies to `Input` `Text Area`

Removes invalid characters from a `field` element when a value is changed.

# Dropdown

Applies to `Dropdown`

Drives the list of options within a dropdown menu.

## Dropdown Type

The type of list used to render the options within a dropdown menu.

State

- Provides a dropdown list of available States

ObjectType

- Provides a dropdown list of available `Types` based on the Object provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}'` to render `Types` for the parent of the `Task` template

CustomType

- Provides a dropdown list of available `Custom Types` based on the Object provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}'` to render `Custom Types` for the parent of the `Task` template

CustomTypeExtended

- Provides a dropdown list of available `Custom Types` based on the Object and Field provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}', 'Field': 'MyColumn'` to render `Custom Types` for a parent field of the `Task` template

ObjectStatus

- Provides a dropdown list of available `Statuses` based on the Object provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}'` to render `Statuses` for the parent of the `Task` template

CustomStatus

- Provides a dropdown list of available `Custom Statuses` based on the Object provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}'` to render `Custom Statuses` for the parent of the `Task` template

Matrix

- Provides a dropdown list of available [Matrices](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'SourceObject': '{$Object}'` to render [Matrices](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices) for the parent of the `Task` template

OperationList

- Provides a dropdown list of `Operations` based on a `Module` provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Module': '{$Object}'` to render `Operations` for the parent of the `Task` template
- Include [parameters](#parameters) formatted as `'Module': '{$Object}', 'StatementsOnly': 'true'` to render `Statements` for the parent of the `Task` template
- Include [parameters](#parameters) formatted as `'Module': '{$Object}', 'ReturnType': 'DataSet'` to render `Operations` for the parent of the `Task` template where the return type is 'DataSet'

QueueList

- Provides a dropdown list of available [Queues](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Queuing) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'QueueGroup': '{$Object}'` to render [Queues](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Queuing) for the parent of the `Task` template

LoggingSourceList

- Provides a dropdown list of available `Logging Sources`

Schedule

- Provides a dropdown list of available [Schedules](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Scheduling/Schedules) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}'` to render [Schedules](/quandis/Configuration-Guide/wiki/Configuration-Administrator/Scheduling/Schedules) for the parent of the `Task` template

RuleValidatorList

- Provides a dropdown list of configured `Rule Validators`

CollectionMemberList

- Provides a dropdown list of available [Label](/quandis/Configuration-Guide/wiki/Template-Administrator/Labels) members based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Collection': 'My Label', 'SourceObject': '{$Object}'` to render [Label](/quandis/Configuration-Guide/wiki/Template-Administrator/Labels) members for the parent of the `Task` template and the [Label](/quandis/Configuration-Guide/wiki/Template-Administrator/Labels) of 'My Label'

SystemRoleList

- Provides a dropdown list of available [Roles](/quandis/Configuration-Guide/wiki/Security-Administrator/Roles) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Status': 'Active'` to render [Roles](/quandis/Configuration-Guide/wiki/Security-Administrator/Roles) where the [Role](/quandis/Configuration-Guide/wiki/Security-Administrator/Roles) `Status` is set to 'Active'

PersonList

- Provides a dropdown list of available [Users](/quandis/Configuration-Guide/wiki/Security-Administrator/User-Accounts) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Active': '1'` to render [Users](/quandis/Configuration-Guide/wiki/Security-Administrator/User-Accounts) where the [User](/quandis/Configuration-Guide/wiki/Security-Administrator/User-Accounts) is active

AttachmentTemplate

- Provides a dropdown list of available [Document Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Document-Management) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'AppliesTo': '{$Object}'` to render [Document Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Document-Management) for the parent of the `Task` template

FileObject

- Provides a dropdown list of configured `File Objects`

AttachmentGenerator

- Provides a dropdown list of configured `Generators`

DeliveryService

- Provides a dropdown list of configured `Delivery Services`

ImportFormTemplate

- Provides a dropdown list of available [Task Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'ParentObject': '{$Object}'` to render [Task Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management) for the parent of the `Task` template

DecisionTemplate

- Provides a dropdown list of available [Workflow Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Workflow) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}'` to render [Workflow Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Workflow) for the parent of the `Task` template

ImportFileTemplate

- Provides a dropdown list of available [Import File Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'AppliesTo': '{$Object}'` to render [Import File Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Import-Files) for the parent of the `Task` template

ImportValidatorList

- Provides a dropdown list of configured `Import Validators`

MessageTemplate

- Provides a dropdown list of available [Message Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Messaging) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'ParentObject': '{$Object}'` to render [Message Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Messaging) for the parent of the `Task` template

ProcessTemplate

- Provides a dropdown list of available [Process Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Process-Management) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'ParentObject': '{$Object}'` to render [Process Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Process-Management) for the parent of the `Task` template

LedgerTemplate

- Provides a dropdown list of available [Ledger Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Accounting) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'AppliesTo': '{$Object}'` to render [Ledger Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Accounting) for the parent of the `Task` template

ScoreEngine

- Provides a dropdown list of configured `Score Engines`

ScoreTemplate

- Provides a dropdown list of available [Score Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring) based on filtering provided in the [parameters](#parameters)
- Include [parameters](#parameters) formatted as `'Object': '{$Object}'` to render [Score Templates](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring) for the parent of the `Task` template

Enumeration

- Create a list of options for the dropdown menu.  Use a carriage return to separate the options in the list.

Advanced

- **URL -** Enter a relative URL to retrieve the dropdown options
- **Text -** Enter the JSON key for the text of the dropdown option
- **Value -** Enter the JSON key for the value of the dropdown option
- **Evaluator -** JSON path to each option within the results

## Parameters

Parameters are provided as a comma delimited list of name value pairs.

```html
'Parameter1': 'abc', 'Object': '{$Object}', 'ObjectID': '{$ObjectID}', 'Output': 'Json'
```

# Enumeration

Applies to `Dropdown` `Radio Buttons`

Create a list of options to appear in the dropdown menu or as radio buttons on a form.  Use a carriage return to separate the options in the list.

# Matrix

Applies to `Upload Matrix`

Use the [Rules Engine](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices) to determine what documents are required for upload.

# Template

Applies to `Upload`

Use [Document Management](/quandis/Configuration-Guide/wiki/Template-Administrator/Document-Management) to determine what document is required for upload.

# Dependency

Applies to `Input` `Checkbox` `Dropdown` `Radio Buttons` `Read Only` `Section Header` `Text Area` `Upload` `Upload Matrix`

Enforce rules validation as the form questions are being answered.  As the dependency condition changes the `field` elements will be enabled or disabled accordingly.

## Field ID

Specify `field` element requirements for controlling the view of the `field` element.

- Requires the `field` with an [ID](#id) of `NewField1` to be populated

```html
NewField1
```

- Requires the field with an ID of 'NewField1' to be populated with a value of '1'

```html
NewField1=1
```

- Requires the fields with an ID of 'NewField1' and/or 'NewField2' to be populated

```html
NewField1,NewField2
```

- Requires the field with an ID of 'NewField1' to be populated and/or the field 'NewField2' to be populated with a value of '1'

```html
NewField1,NewField2=1
```

- Requires the field with an ID of 'NewField1' to be populated and/or the field 'NewField2' to NOT be populated with a value of '1'

```html
NewField1,NewField2!=1
```

## Condition

Dictate whether all conditions (AND) should be met or at least one (OR) for the [Field ID](#field-id).

# Validation

Applies to `Input` `Dropdown`

Enforce rules validation when the form is completed.

## Validator

The type of validator to use when enforcing form validation.

IsEmpty

- Returns true if the value of the `field` element is not set

length

- Returns true if the value of the `field` element is the same length as the [JSON](#json) property
- Include [JSON](#json) formatted as `{{'length': '5'}}` to return true when the value of the `field` element is 5 characters

minLength

- Returns true if the value of the `field` element is greater than or equal to the length of the [JSON](#json) property
- Include [JSON](#json) formatted as `{{'length': '5'}}` to return true when the value of the `field` element is at least 5 characters

maxLength

- Returns true if the value of the `field` element is less than or equal to the length of the [JSON](#json) property
- Include [JSON](#json) formatted as `{{'length': '5'}}` to return true when the value of the `field` element has no more than 5 characters

validate-integer

- Returns true if the value of the `field` element is an integer or is empty

validate-numeric

- Returns true if the value of the `field` element is numeric or is empty

validate-digits

- Returns true if the value of the `field` element contains only digits or is empty

validate-alpha

- Returns true if the value of the `field` element contains only alpha characters or is empty

validate-alphanum

- Returns true if the value of the `field` element contains only alpha numeric characters or is empty

validate-date

- Returns true if the value of the `field` element contains a valid date or is empty

validate-url

- Returns true if the value of the `field` element contains a valid URL or is empty

validate-currency-dollar

- Returns true if the value of the `field` element contains a valid US dollar amount or is empty

validate-one-required

- Returns true if one of the checkbox `field` elements is checked
- Include [JSON](#json) formatted as `{{'validate-one-required': 'NewField1'}}` to return true when the value of the `field` element with an [ID](#id) of 'NewField1', or any siblings, is checked

validate-currency-yuan

- Returns true if the value of the `field` element contains a valid yuan amount or is empty

validate-enforce-oncheck

- Returns true
- Include [JSON](#json) formatted as `{{'enforceChildrenOf': 'FormEdit'}}` to enforce values for the `field` elements within the `form` element with an [ID](#id) of 'FormEdit'

validate-ignore-oncheck

- Returns true
- Include [JSON](#json) formatted as `{{'ignoreChildrenOf': 'FormEdit'}}` to reset the value of the `field` elements within the `form` element with an [ID](#id) of 'FormEdit'

validate-nospace

- Returns true if the value of the `field` element does not contain a space

validate-toggle-oncheck

- Returns true
- Include [JSON](#json) formatted as `{{'toToggleChildrenOf': 'FormEdit'}}` to toggle the enforcement of values for the `field` elements within the `form` element with an [ID](#id) of 'FormEdit'

validate-reqchk-bynode

- Returns true if one of the checkbox `field` elements is checked
- Include [JSON](#json) formatted as `{{'nodeId': 'NewField1'}}` to return true when one of the the `field` elements within a `form` element with an [ID](#id) of 'NewField1' is checked

validate-required-check

- Returns true if the `field` element is checked

validate-reqchk-byname

- Returns true if one of the checkbox `field` elements on the form is checked

validate-match

- Returns true if the value of the `field` element matches the value of another `field` element
- Include [JSON](#json) formatted as `{{'matchInput': 'NewField1'}}` to return true when the value matches the value of another `field` element with an [ID](#id) of 'NewField1'

validate-after-date

- Returns true if the value of the `field` element is greater than or equal to the value of another `field` element
- Include [JSON](#json) formatted as `{{'afterElement': 'NewField1'}}` to return true when the value is greater than or equal to the value of another `field` element with an [ID](#id) of 'NewField1'

validate-before-date

- Returns true if the value of the `field` element is less than or equal to the value of another `field` element
- Include [JSON](#json) formatted as `{{'afterElement': 'NewField1'}}` to return true when the value is less than or equal to the value of another `field` element with an [ID](#id) of 'NewField1'

validate-custom-required

- Returns true if the value of the `field` element is not equal to the value of the [JSON](#json)
- Include [JSON](#json) formatted as `{{'emptyValue': 'abc'}}` to return true when the value is not equal to 'abc'

validate-same-month

- Returns true if the value of the `field` element has the same month as the value of another `field` element
- Include [JSON](#json) formatted as `{{'sameMonthAs': '10'}}` to return true when the date value is in the month of October

validate-cc-num

- Returns true if the value of the `field` element is a valid credit card number

equality-validator

- Returns true if the value of the `field` element is equal to the value of the [JSON](#json)
- Include [JSON](#json) formatted as `{{'value': 'abc'}}` to return true when the value is equal to 'abc'
- Include [JSON](#json) formatted as `{{'valueElement': 'NewField1'}}` to return true when the value is equal to the value of another `field` element with an [ID](#id) of 'NewField1'

range-validator-quantity

- Returns true if the value of the `field` element is within the range of the value of the [JSON](#json)
- Include [JSON](#json) formatted as `{{'value': '10', 'rangequantity': '2'}}` to return true when the value is between 8 and 12
- Include [JSON](#json) formatted as `{{'valueElement': 'NewField1', 'rangequantity': '2'}}` to return true when the value is within the range of the value of another `field` element with an [ID](#id) of 'NewField1' and +-2

range-validator-percent

- Returns true if the value of the `field` element is within the percentage range of the value of the [JSON](#json)
- Include [JSON](#json) formatted as `{{'value': '10', 'rangequantity': '2'}}` to return true when the value is between 8 and 12
- Include [JSON](#json) formatted as `{{'valueElement': 'NewField1', 'rangequantity': '2'}}` to return true when the value is within the percentage range of the value of another `field` element with an [ID](#id) of 'NewField1' and +-2%

lessthan-validator

- Returns true if the numeric value of the `field` element is less than or equal to the numeric value of another `field` element
- Include [JSON](#json) formatted as `{{'value': '25'}}` to return true when the numeric value is less than or equal to 25
- Include [JSON](#json) formatted as `{{'valueElement': 'NewField1'}}` to return true when the numeric value is less than or equal to the value of another `field` element with an [ID](#id) of 'NewField1'

greaterthan-validator

- Returns true if the numeric value of the `field` element is greater than or equal to the numeric value of another `field` element
- Include [JSON](#json) formatted as `{{'value': '25'}}` to return true when the numeric value is greater than or equal to 25
- Include [JSON](#json) formatted as `{{'valueElement': 'NewField1'}}` to return true when the numeric value is greater than or equal to the value of another `field` element with an [ID](#id) of 'NewField1'

matches

- Returns true if the value of the `field` element matches the value of another `field` element
- Include [JSON](#json) formatted as `{{'pattern': 'NewField1'}}` to return true when the value matches the value of another `field` element with an [ID](#id) of 'NewField1'

validate-regex

- Returns true if the value of the `field` element validates against a regular expression
- Include [JSON](#json) formatted as `{{'pattern': '[A-Z][a-z]*'}}` to return true when the value begins with an uppercase character and is followed by lowercase characters
- Include [JSON](#json) formatted as `{{'pattern': '[A-Z][a-z]*', 'strip': ' '}}` to return true when the value is stripped of spaces and then begins with an uppercase character and is followed by lowercase characters

exists

- Returns true if the value of the `field` element exists
- Include [JSON](#json) formatted as `{{'url': '{format:replace(data:moduleUrl($Object), '/Summary', '/Search')}?Output=Json', 'data': '{$Object}ID={{value}}', 'root': '{$Object}'}}` to return true when the parent of the `Task` template exists for the value

not-exists

- Returns true if the value of the `field` element does not exist
- Include [JSON](#json) formatted as `{{'url': '{format:replace(data:moduleUrl($Object), '/Summary', '/Search')}?Output=Json', 'data': '{$Object}ID={{value}}', 'root': '{$Object}'}}` to return true when the parent of the `Task` template does not exist for the value

minlength-validator

- Returns true if the value of the `field` element is greater than or equal to the length of the [JSON](#json) property
- Include [JSON](#json) formatted as `{{'min': '5'}}` to return true when the value of the `field` element is at least 5 characters

maxlength-validator

- Returns true if the value of the `field` element is less than or equal to the length of the [JSON](#json) property
- Include [JSON](#json) formatted as `{{'max': '5'}}` to return true when the value of the `field` element has no more than 5 characters

contains

- Returns true if the value of the `field` element is contained in the [JSON](#json) property
- Include [JSON](#json) formatted as `{{'target': document.id('NewField1')}}` to return true when the value of the `field` element contains the value of the `field` element with an [ID](#id) of 'NewField1'
- Include [JSON](#json) formatted as `{{'source': document.id('NewField1')}}` to return true when the value of the `field` element with an [ID](#id) of 'NewField1' contains the value of the `field` element

not-contains

- Returns true if the value of the `field` element is not contained in the [JSON](#json) property
- Include [JSON](#json) formatted as `{{'target': 'NewField1'}}` to return true when the value of the `field` element does not contain the value of the `field` element with an [ID](#id) of 'NewField1'
- Include [JSON](#json) formatted as `{{'source': 'NewField1'}}` to return true when the value of the `field` element with an [ID](#id) of 'NewField1' does not contain the value of the `field` element

## JSON

The JSON parameters passed into the [Validator](#validator) `Behavior`.

```html
{{'Parameter1': 'abc', 'Object': '{$Object}', 'ID': '{$ObjectID}'}}
```

# JavaScript

Applies to `Input` `Checkbox` `Dropdown` `Text Area`

> Note: The following rules apply when using **inline** JavaScript:
> 1. Use `{{` or `}}` for containers as `{` and `}` are reserved for field replacement
> 2. Use `&amp;` in place of `&`

## On Change

Execute custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript) when changing the value of a `field` element

- Change the value of another `field` element, with an [ID](#id) of 'NewField1', to 'def' when the value of a `field` element is set to 'abc'

```html
if (this.value == 'abc') document.id('NewField1').value = 'def';
```

- Refresh the dropdown list of another `field` element, with an [ID](#id) of 'NewField1', based on the value selected from a `field` element

```html
document.id('NewField1').retrieve('qbo.Dropdown').refresh({{ 'NewField2': this.value }});
```

## On Blur

Execute custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript) when changing focus from a `field` element to another `form` element

- Call a custom [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#javascript) function named 'newFunction(myParam)' when tabbing off of a `field` element or changing focus to another `form` element

```html
newFunction(this.value);
```

# Form Layout

1. Add a new field to a row within a form
2. Drag-and-drop a field onto another field to change the order in which the fields appear in the row on the form
3. Delete an existing field from the form

![TemplateTaskGUIDesignerFieldAddMoveDelete.png](/quandis/.attachments/TemplateTaskGUIDesignerFieldAddMoveDelete-baf9fc1a-a364-461a-9872-d1f0cd58729e.png)
