# Overview

Successful implementation of any Quandis Business Objects (QBO) based system requires effective project planning.  Quandis recommends planning in the following steps:

- Define Management Reports (Dashboards)
- Define Workflows (Visio)
- Define Work Queues (Excel)
- Identify Systems Interfaces 
- Define Tasks (Word)
- Define Scores (Excel)
- Define Documents to be generated (Word)

# Management Reports

Define and agree upon **Key Performance Indicators** (KPIs) up front.   When upgrading from other systems, take the time to discuss KPIs that you’ve always wanted, but have never had.  It is frequently much easier to design a system based on KPIs, than to design KPIs after a system has already been created and configured.

![State Diagram](../.attachments/ProjectPlanningGuide.State.Diagram.png =300x)

Effective management reporting requires agreeing on what the life cycle of your work is.  For example, the life cycle of a mortgage might look like the diagram above.  When a mortgage goes delinquent, loss mitigation efforts might include simultaneous launching of a repayment plan and a foreclosure ('carrot and the stick').  For such a mortgage, should the PKIs count this mortgage in both the repayment plan 'bucket' and the foreclosure 'bucket', so a sum of all the buckets can be greater than the total number of loans in the portfolio? 

The answer is usually “yes and no”.  Some managers need to see a breakdown of the portfolio totaling loan counts, and other needs to see how many business processes are active at any given time.  Setting up the life cycle of the mortgage and each of the loss mitigation processes will help to answer both questions.

![Sample KPIs](../.attachments/ProjectPlanningGuide.KPIs.png =400x)

# Workflows

Define and agree upon your business processes.  Quandis recommends development of business process flowcharts using a tool such as Microsoft Visio or PowerPoint.  Workflows comprise a series of steps (shapes on a flowchart), with dependencies between them (lines on a flowchart).  The QBO Decision module supports the following types of steps:

- If/Then statements
- Tasks (for a user to complete)
- Scores (calculations)
- Decisions (child workflows)
- Document Generation (mail merge)
- System Interfaces (automated exchange with third party systems)

![Sample Workflow](../.attachments/ProjectPlanningGuide.Workflow.Diagram.png =325x)

Quandis can provide baseline workflows, but each client will need to carefully review and re-configure these workflows to suit their particular needs.

The process of creating these workflows will determine the remainder of the QBO configuration scope.  For example, the workflows will identify the Score, Tasks, and Document Generation requirements, each of which is described further below.

# Work Queues
QBO can generate a work queue for every step in a workflow.  As you decide how detailed to make a flow chart, ask your managers and users what dedicated work queues are needed.  If your management team is looking for a work queue, ensure you have a corresponding step in the workflow.  Conversely, if your management team is frustrated by the idea of navigating to 4 different work queues to achieve the same basic objective, consider collapsing your workflow from 4 steps to 1.  Of course, custom Smart Worklists can be configured in those situations where the workflow needs dictate 4 steps be used but managers want to see all 4 steps collapsed into a single work queue.

# Systems Interfaces

Identify the systems that QBO will need to interface with.   For example, most mortgage installations need to interface with a servicing system, credit bureaus, valuation providers, real estate brokers, foreclosure attorneys, and additional vendors.

Any data or service providers that are already tied into the QBO Data Services hub are technically ready to plug-and-play.  Depending on your relationship with provider, there may be paperwork drills to accomplish.  For instance, if you have pre-established pricing with the credit bureaus, Quandis will need to work with you and the credit bureaus to pull credit reports under your credentials, rather than using Quandis as a re-seller.

Quandis is frequently asked how long new integrations will take.  The programming effort to integrate with web-service-enabled vendors is usually less than a week.  We find that the process of agreeing on business requirements, executing legal contracts, and scheduling testing time with technical resources associated with all parties often takes a month or more.  Be sure to budget time for such efforts into your project plan.

# Tasks 

Quandis provide an extensive suite of data entry forms, called tasks.  However, nearly every client wants to combine forms, add or remove fields, and perform different levels of data validation.  The QBO Task module handles all such custom forms.  When planning a project, develop the form layouts your users will want to see, and Quandis can implement them, or teach your business analysts to implement them.

# Scores

The QBO Scoring module is used for “number crunching”.  Many organizations model their business analytics in Microsoft Excel or similar spreadsheet tools.  The QBO Scoring module includes an interface to Microsoft Excel, enabling us to literally plug existing Excel templates or sample spreadsheets into your solution.  Moreover, your business analysts can maintain the calculations and formulas in Excel.  

For example, mortgage companies frequently need to calculate the net present value, loss severity, or equity position prior to determining how to deal with a delinquent loan.  Each mortgage company typically calculates these numbers using different underlying assumptions.  The ability to literally plug Excel spreadsheets into the QBO Scoring module will enable your organization drastically speed up delivery time by providing samples of Excel spreadsheets you may already be using.

# Documents

QBO is capable of generating mail-merged documents in MS Word, PDF, or other formats.  Gather electronic versions of such documents, preferably in MS Word, with the data points to be merged in clearly identified, will speed configuration of automated document generation.

# Tying it all Together

Quandis Business Objects, when combined with the Quandis Data Services platform and an industry-specific solution like the Quandis Mortgage Module, make an extraordinarily powerful platform for conducting your business.  Quandis can host the solution for you at one of our SOC-2 compliant ISPs, or help you bring the solution in house.  Whether you leverage all components, or pick and choose the components you need to fill gaps in your business, QBO can be constantly molded and shaped to fit your enterprise, evolving at the speed of business.

# Project Planning Forms

## Workflow Diagrams
|Template|Flowchart Complete|Interfaces Required|Tasks Required|Scores Required|Documents Required|
|-|-|-|-|-|-|
|Collection|1/1/2008|3|9|1|2|
|Loan Mod|1/15/2008|7|2|6|5|

> Notes: for each flowchart, provide an attached document (Visio, Powerpoint, etc.)

## Interfaces

|Interface|Vendor|Vendor Contact|UAT Credentials|PROD Credentials|Sign-off|
|-|-|-|-|-|-|
|MortgageServ|FiServ||1/15/2008|1/20/2008|1/31/2008|
|Credit|Credco||1/27/2008|2/15/2008|2/17/2008|
|Pacer|Quandis||1/1/2008|1/5/2008|1/7/2008|

> Notes: for external interfaces, if the vendor does not participate in the Quandis Data Services platform, Quandis will need you to establish an initial tech conference call to "get the ball rolling". For internal interfaces, Quandis will need a technical point of contact.

## Tasks

|Task|Layout Complete|Data Validation Complete|Template Created|Task Tested|Sign-off|
|-|-|-|-|-|-|
|Borrower Financials|1/1/2008|1/5/2008|1/7/2008|1/15/2008|1/20/2008|
|Borrower Intent|1/15/2008||||||

## Scores

|Template|Spreadsheet Complete|Data Mapping Complete|Template Created|Score Tested |Sign-off|
|-|-|-|-|-|-|
|NPV|1/1/2008|1/5/2008|1/7/2008|1/15/2008|1/20/2008|
|Capitalization|1/15/2008|||||
|TIRR|2/15/2008|||||

## Documents

|Template|Word Document Complete|Data Mapping Complete|Template Created|Merge Tested|Sign-Off|
|-|-|-|-|-|-|
|Loan Mod Execution|1/1/2008|1/5/2008|1/7/2008|/1/15/2008|1/20/2008|
|Forbearance Agreement|1/15/2008|||||
|Broker Listing|2/15/2008|||||


# Time estimates

The following is a route guide to providing estimates for configuring QBO:

|Template|Time|
|-|-:|
|Documents||
|- Standard query|1 hour|
|- Custom query|4 hours|
|Tasks||
|- Simple (<= 10 questions)|1 hour|
|- Medium (10-50 questions or dependencies)|4 hours|
|- Complex (50+ questions or custom UI)|8+ hours|
|Scores||
|- Standard queries|2 hours|
|- Custom queries|4 hours|
|- Without a starting model|8+ hours|
|Interfaces||
|- Given a published API|16 hours|
|- Custom API|40+ hours|
|Workflows||
|- Simple (<=25 steps and no custom queries)|1 hour|
|- Medium (25-50 steps or custom queries)|4 hours|
|- Complete (50+ steps or custom queries)|8+ hours|

> Custom interfaces generally don't take a lot of development time, but often take a lot of paperwork / credential setup time.