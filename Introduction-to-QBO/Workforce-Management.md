# Overview

Quandis' Workforce Management suite includes tools to **_enable your workforce to work from anywhere_** encompassing the creation, management and completion of **tasks** assigned to and completed by a company's employees and their business partners.

Features include:

- [Creating Tasks](#creating-tasks) (web forms) on the fly with user-defined fields
- [Bulk Loading Tasks](#bulk-loading-tasks) via spreadsheet
- [Assign Work](#assign-work) to teams or individuals, manually or automatically via rules 
- [Route Tasks](#route-tasks) via an approval workflow
- [Extranet Security](#extranet-security) enables clients and vendors to participate directly
- [Pull Data](#pull-data) from multiple systems into tasks
- [Push Data](#push-data) entered into tasks back into multiple systems
- [Smart Worklists](#Smart-Worklists)
- [Auditing](#Auditing)

# Creating Tasks

A task is a web form a user uses to complete a unit of work. All tasks have state, due, and completions dates, and team and user assigned. Power users may add user-defined fields, including complex behaviors like document uploads, dependencies, data validation, and pulling in data from other systems via API calls.

Features include:

- Create complex, multi-panel forms with responsive design
- Include simple and complex fields, including document uploads and data-driven drop-down lists
- Include AJAX-driven child panels
- Update your tables from a form simply by following a naming convention

# Bulk Loading Tasks

Tasks can be created manually, by workflows, or by dragging-and-dropping spreadsheets (or .csv files). In fact, QBO can create tasks templates and user-defined fields by dragging and dropping any spreadsheet you have.  Stop managing by 
spreadsheet.

# Assign Work

Work can be manually assigned to teams or individuals by managers from an easy-to-use dashboard. Users can view a dashboard of work assigned to them (or to the teams they're a member of), or simply click "Get Next" to be automatically assigned 
and routed to a task.

Better yet, rules can be created to automatically assign tasks to a team and/or individual based on any data criteria you provide. Combined with our "Get Next" functionality, your managers can stop reassigning spreadsheets when users go home early, and focus on improving their department's performance.

# Route Tasks

Tasks can be routed among multiple work lists for review, approval (and of course escalation). Use a simple interface to define the possible statuses a given task can have, and the appropriate routing will be automatically enforced.

A common use case is to submit a task for review and approval. Implied in such a use case is the possibility of rejection, or requiring a submitted to re-work the task to provide amplifying information. Thus, a single form may appear to multiple work lists, for multiple people, as it transitions between statuses.

[![Video.Task.StatusRouting.png](/quandis/.attachments/Video.Task.StatusRouting.png)](https://youtu.be/-ZNKeFcexlo)

Implementing this requirement in QBO is best done by:

- Create a series of custom statuses for the task, representing the possible ‘flow’ of the task
  - e.g. Processor Review, Supervisor Review, Manager Review, Rejected, Accepted
- Create a series of state transitions, representing what role is allowed to transition from one status to the next
  - Processor Review => Supervisor Review // submit for approval
  - Processor Review => Rejected // anyone can reject a task
  - Supervisor Review => Processor Review // supervisors can kick a task back to a processors
  - Supervisor Review => Manager Review // supervisors can submit a task for manager approval, but processors cannot
  - Supervisor Review => Rejected // anyone can reject a task
  - Manager Review => Accepted // only managers can accept
  - Manager Review => Rejected // anyone can reject a task
  - Manager Review => Supervisor Review // managers can kick a task back to supervisors
- Adding a call to `RenderStatusButtons` template

This will render ‘save’ buttons labelled for each transition currently allowed, based on the current status and the user’s role

When an Import Form record is updated, QBO will:

- Raise an error if the transition is not allowed (e.g. Process Review => Approved)
- Complete any Smart Worklist Members bound to the task matching the old status
- Insert a new Smart Worklist Member bound to the task matching the new status

# Extranet Security

Include your partners in your workflow. Tasks can be assigned to third parties, and those third party will have access to precisely the data points you want them to have access to.

# Pull Data

Tasks are easily configured to pull data from other systems to present all the data 
a user needs to finish their work in a single screen. The data can come from any place, including data warehouses, via API calls, or custom interfaces into legacy systems.

# Push Data

Once a task is completed, a workflow can push data back into other systems, allow your users to focus on the nest task rather than re-keying data (with the standard 2% fat-finger error rate). 

# Smart Worklists

Every form you create will automatically have a Smart Worklist created in conjunction with it (though not all Smart Worklists need to be forms-based).

Features include:

- Matrix assignment of Team, Person and Priority enabled you to control load balancing
- Users can be preassigned work, or assigned work as they complete items
- Managers can change priorities, teams or users assigned to item individually or in bulk
- Dashboards show throughput and completion rates by team, individual and worklist

When a form is created (by a user, by a workflow, or by an API call), a work item is queued, with the team, person and priority optionally determined by a Matrix.

# Auditing

Any worklist can be audited to verify compliance with your internal policies and procedures.

For example, you may take an existing worklist, and create an auditing rules like:

- have a supervisor team audit 10% of the forms completed as part of Document Review
- have a training team audit 25% of the forms completed by employees who have been on the job for less than 6 months
- have a financial specialist team audit 50% of accounts over $1M, 25% of account between $750K-$1M, and 5% of all others

When an auditor drills down into an audit work item, they see the form they are auditing with a floating window asking them to ‘score’ the work done. These scores are created by power users.
