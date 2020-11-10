[[_TOC_]]

# Overview

Form Action buttons enforce validation and escalation of `Task` completion.

![TemplateTaskGUIDesignerFormActionProperties.png](/quandis/.attachments/TemplateTaskGUIDesignerFormActionProperties-45109d94-d849-465e-a793-f30778e333a6.png)

# Button Layout

Button Layout dictates the types of buttons rendered on the `Task` form.

## Default

The Default button layout provides "Save" and "Cancel" buttons used for [Completing Tasks](/quandis/Configuration-Guide/wiki/Processor/Worklists#save).  All form validation must pass before the "Save" button is enabled.

## Full Page

The Full Page button layout works in accordance with [Default](#default).  The "Save" button will redirect to the parent's [Summary Page](/quandis/Configuration-Guide/wiki/Template-Administrator#summary-pages) and the "Cancel" button will redirect to the referring page.

## Pause / Submit

The Pause / Submit button layout works in accordance with [Default](#default).  Additionally, there is a "Pause" button to save work in progress without completing the task.

## Status

The Status button layout renders button for all statuses configured within the `Task` template [State Diagram](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management#state-diagram).  Only statuses flagged with a "Final State" will enforce form validation.  Additionally, there is a "Pause" button to save work in progress without escalating the task.

## Status Validate

The Status Validate button layout works in accordance with [Status](#status).  All Status buttons enforce form validation.

## Task

The Task button layout works in accordance with [Default](#default).  The "Save" button calls the [JavaScript](/quandis/Configuration-Guide/wiki/Template-Administrator/Task-Management/GUI-Designer#JavaScript) function "Save()" when submitting to enforce standard `Task` functionality.
