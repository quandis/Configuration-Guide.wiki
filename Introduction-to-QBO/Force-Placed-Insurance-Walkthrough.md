An insurance company that managed forced-place flood insurance needed to track:

- Issuance of policies in accordance with regulatory guidelines, and
- Discrepancy identification and resolution to ensure their data matches their client data

# Insurance Tracking Process

The insurance tracking process comprises:

- identification of loans that require insurance
  - a Process will be created on matching loans
    - a Matrix will be used to determine which workflow to launch
- a workflow that generates documents at the appropriate time
  - a Workflow will be automatically launched by the Process
  - Workflow steps will create mail merged documents
    - Document templates will determine the contents of the document
    - a Matrix will determine which document template to use
  - Workflow steps will wait for the appropriate time
- notification of completion
  - a Workflow step will email notification upon completion

## Insurance Tracking Process Walk Through

Outline here:

1. Insurance Tracking spreadsheet upload
- Drag/Drop Spreadsheet to demonstrate Process/Save
- Watch automated processes create:
- - Process
- - Workflow
- - - Task
- - - Polling Step - Skip Step
- - - If/Then
- - - Send Message


2. Module Designer
- Walk through Module Designer to create MSPPolicy

3. Discrepancy workflow
- Batch Apply the Discrepancy workflow to some loan
- Observe the workflows from the Workflow dashboard
- Observe the tasks in the Discrepancy worklist
- Review the Discrepancy workflow if/then statement
- Review a Matrix version of the if/then statement

