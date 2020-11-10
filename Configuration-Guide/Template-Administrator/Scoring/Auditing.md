[[_TOC_]]

# Overview

Auditing is a subset of `Scoring`, typically performed manually by a user. The most common use case is to score the quality of work performed by a user after [completing a Task](/quandis/Configuration-Guide/wiki/Processor/Worklists#members).

For example:

- 10% of Foreclosure Referral forms may be audited for regulatory compliance
- 100% of BPO forms may be audited for quality control
- 25% of the work performed by a new employee may be audited by a supervisor

The steps required to set up an audit include:

- Create a [Task Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management) for users to complete (e.g. Foreclosure Referral)
  - This will automatically create a [Worklist Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Worklists) matching the name of the `Task` template (e.g. Foreclosure Referral)
- From the [Worklists Home Page](/quandis/Configuration-Guide/wiki/Template-Administrator/Worklists#home-page), search for and select the worklist to be audited
- From the [Worklist Summary Page](/quandis/Configuration-Guide/wiki/Template-Administrator/Worklists#summary-page):
  - Select the Audit panel
  - Leave the Matrix dropdown set to 'Create a Matrix'
  - Click the Save button
  - This will create a new [Matrix](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices), with some pre-populated `Dimensions` (see below)
- Create a [Score Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring), with the same name as the `Worklist` template, that contains the data points to be collected during the audit
- From the [Current Worklists Dashboard](/quandis/Configuration-Guide/wiki/Manager/Worklists#Current):
  - Choose **By Worklist** from the `Custom Options Menu`
  - Select the templates to be audited
  - Choose **Audit** from the `Custom Options Menu`
    - This will scan every completed worklist item, and determine if the items match a row in the Audit Matrix
    - For each row of the Audit Matrix, a subset of matching items will be added to an auditing `Worklist`

Based on the setup above, we have:

- [Task Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management)
  - Foreclosure Referral
- [Worklist Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Worklists)
  - Foreclosure Referral
  - Audit: Foreclosure Referral
- [Matrix](/quandis/Configuration-Guide/wiki/Rules-Administrator/Matrices)
  - Audit: Foreclosure Referral
- [Score Template](/quandis/Configuration-Guide/wiki/Template-Administrator/Scoring)
  - Audit: Foreclosure Referral

# Worklists

The Audit Worklist will route the auditor to the same URL that a user used to edit the data being audited, but will include an `&Audit={Audit ScoreID}` parameter.

The target URL is responsible for implementing the `Audit` behavior, as follows:

```
<div class="btn-group" data-behavior="Audit" data-audit-options="{'data': {'Object': '<some object>', 'ObjectID': '<some object id>'} }">
   ...
</div>
```

Upon detection of an **Audit** parameter in the URL, this behavior will render the Audit UI.

## Rules Engine

The Audit Matrix can group worklist items by an number of data points and audit a subset of that group.

> Note: The most import output of the Audit Matrix is **Template** and is the name of the auditing `Worklist` template to use.

For example, if you are auditing a 'Foreclosure Referral' worklist with 100 items in it, the system will create a new `Worklist` template called 'Audit: Foreclosure Referral Worklist'.

When choosing how many worklist items to audit, you may define a percentage, minimum and maximum.

For example, assume you have 100 items in a worklist:

- Setting Percent to 20 will cause 20% * 100 = 20 items to be audited
- Setting Minimum to 5 would make no difference in this case
- Setting Minimum to 25 would cause 25 items to be audited (since 25 > 20% * 100 = 20)
- Setting Maximum to 50 would make no difference in this case
- Setting Maximum to 15 would cause 15 items to be audited (since 15 < 20% * 100 = 20)

## Scoring

The Audit Score determines the questions an auditor will see when navigating to a page to be audited. Each `Item` defined in the `Score` template will be rendered as a question to be answered by an auditor.

A Scoring dashboard displays all scores performed by template, including roll-up statistics on the values entered by auditors for each score.

# Troubleshooting

An audit is launched by calling `SmartWorklist/Audit?ID={some SmartWorklistIDs}`. This calls the `SmartWorklist/Audit` method, which does several things:

* Executes the `SmartWorklist/AuditCheck` statement, which returns all `SmartWorklistMembers` that have been completed, but have not already been marked for an audit
* For each `SmartWorklistMember`, the `SmartWorklistMember/Audit` methods is called, which:
  * Calls `Matrix/Lookup` for the `SmartWorklistMember` to determine if the member is eligible to be audited. 
  * If the matrix returns a row, the `SmartWorklistMember.AuditMeasureID` will be used to store which matrix 'row' was returned. 
  * If the Matrix lookup returns no rows, `SmartWorklistMember.AuditMeasureID` is set to 0, indicating that the member is not eligible for auditing.

At this point, all completed `SmartWorklistMembers` in the `SmartWorklist` we are auditing will have `SmartWorklistMember.AuditMeasureID` set to 0 (not eligible) or some `MatrixMeasureID` (indicating the 'type' of audit to be performed). Keep in mind that audits are usually performed on a subset of work completed; we next must calculate that subset.

The `SmartWorklist/Audit` method will next call the `SmartWorklist/Audit` statement, which calculates which of the eligible `SmartWorklistMembers` to actually audit.  The `Audit` statement is pretty slick, doing the following:

* For each distinct `MatrixMeasure`, count how many `SmartWorklistMembers` are associated with the 'row'
* Ensure a `SmartWorklistTemplate exists matching the Matrix row's `Template` column
  * The `MemberUrl` for this template should be the same as the `SmartWorklistTemplate being audited, with `&Audit={Template}` added to the end
* Ensure a `SmartWorklist` exists matching the Matrix row's `Template` column
* Inserts enough `SmartWorklistMembers` into the audit `SmartWorklist` to ensure we meet the `Percentage`, `Minimum` and `Maximum` values specified by the Audit Matrix

If the auditing is not working as expected, key points to check include:

* Does the `SmartWorklistTemplate` being audited have an Audit Matrix defined?  If not, create one in accordance with the instructions above
* Does the Audit Matrix have a `Template` output (measure)? This template value needs to match the name of both the `SmartWorklistTemplate` that tracks the audits, as well as the `ScoreTemplate` used to enter the auditing data.
  * If there is no `SmartWorklistTemplate` matching the Audit Matrix's Template column, that's okay; one will be created on the fly by the `SmartWorklist/Audit` statement
  * If there is no `ScoreTemplate` matching the Audit Matrix's Template column name, **that's not okay**; we cannot predict what data points are to be audit; you need to create one!
  * If you want to change the name of the `ScoreTemplate` being used, you can: you must:
    * Ensure a `SmartWorklistTemplate` exists matching the Audit Matrix `Template` name, and
    * Set that `SmartWorklistTemplate.MemberUrl` to include `&Audit={your custom Score Template name here}`
