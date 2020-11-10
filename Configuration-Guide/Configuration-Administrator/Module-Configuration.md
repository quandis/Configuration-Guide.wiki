# Overview

The Module Configuration page allows power users to customize the behavior of standard QBO modules. Navigate to the Configuration page via:

`Design > Configuration > Modules`

and select a module to configure.  The configuration page includes three panels:
- Dropdown: defines various drop-down lists used by the class' edit page.
- Templates: displays the templates that apply to the class.
- Advanced: enables custom queries, filters, events and other behavior.

Specifically:

|Dropdown Panel|Description|
|-|-|
|Status|Drives the Status drop-down list in standard edit pages.|
|Types|Drives the Type drop-down list in standard edit pages.<br/>Some classes include multiple type properties, which will appear as additional drop down tabs to the right of the standard Type tab.|
|Labels|Define the labels associated with the model.|
|State Diagram|Define the allow state transitions allowed for a class.|

|Templates Panel|Description|
|-|-|
|Documents|Mail merge document templates that apply to a class.|
|Ledgers|Accounting templates that apply to a class.|
|Messages|Canned message templates that apply to a class.|
|Workflows|Workflow templates (flow charts) that apply to a class.|
|Worklists|Worklist templates associated with the module that apply to a class.|


|Advanced Panel|Description|
|-|-|
|Statements|Custom queries for a class.|
|Filters|Data filters.|
|Methods|Built-in methods supported by a class.|
|Method Listeners|Triggers defined on method signatures.|
|Services|Method signatures mapped to third-party plugins.|
|Search terms|Customized search terms for smart searches
|Dimensions|Custom dimensions usable from dashboards
|Dictionary|Definitions for each column for a class

# Status Enumeration

QBO classes contain a Status property, and the UI renders a drop down list of statuses defined in the `ObjectStatus` class, comprising the following properties:

|Property|Required|Description|
|-|-|-|
|Status|Yes|The value to store in a class Status property|
|Label|No|The value to display in a drop down list. If empty, Status is used.|
|InitialState|No|Indicates a starting status for a target object.|
|HoldState|No|A status that indicates an object is on hold.|
|FinalState|No|A status that indicates an object is no longer active.|
|Description|No|A power user description of the intended use of a status.|
|Object|Yes|The class that the status applies to.|
|ObjectType|No|Reserved for future use.|
|DefaultSort|No|Reserved for future use.|
|Sequence|No|An integer representing the order the status should be displayed in.|
|CssClass|No|When specified, the style applied to the UI when a row contains an object in the matching status.|

![PowerUser.Status.Edit.png](/quandis/.attachments/PowerUser.Status.Edit-a051127d-532d-4405-b6d1-9b6d15ab1451.png =400x)


# Type Enumeration

QBO classes contain a {ClassName}Type property, and the UI renders a drop down list of types defined in the `ObjectType` class, comprising the following properties:

|Property|Required|Description|
|-|-|-|
|Type|Yes|The value to store in a class {Table}Type property|
|Label|No|The value to display in a drop down list. If empty, Status is used.|
|Description|No|A power user description of the intended use of a status.|
|Object|Yes|The class that the status applies to.|
|Sequence|No|An integer representing the order the status should be displayed in.|
|CssClass|No|When specified, the style applied to the UI when a row contains an object in the matching status.|

![PowerUser.Type.Edit.png](/quandis/.attachments/PowerUser.Type.Edit-cd11153c-f575-49a2-b099-77bbc50bbdb0.png =400x)

# Labels (a.k.a. Collections)

Objects frequently fall into many categories at once, for which a single `Type` is insufficent. For example:

- Contacts may be simultaneously be a customer, sales prospect, and opt out of marketing campaigns.
- Organizations may simultaneously be an bank, commodities broker, and trading desk
- Accounts may be simultaneously high risk and in litigation

Power users may define an unlimited number of possible labels for a class, and authorized end users may apply these labels to objects as they see fit.  The Collection class comprises the following properties:

|Property|Required|Description|
|-|-|-|
|Label|Yes|Name of the label that users might which to apply to an object.|
|Template|No|Template-driven behavior for the label.|
|Source|Yes|The class to which the label applies.|
|Status|No|Power-user defined.|
|Type|No|Power-user defined.|

![PowerUser.Label.Edit.png](/quandis/.attachments/PowerUser.Label.Edit-25b5b742-cb73-4643-a247-9172c5581f79.png)

Once a label has been defined by a power user, end users may apply the label to one or more objects via search panels:

![PowerUser.Label.Apply.png](/quandis/.attachments/PowerUser.Label.Apply-b3adc882-4de0-4714-a76e-c9310237d217.png)

