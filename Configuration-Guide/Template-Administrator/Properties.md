[[_TOC_]]

# Overview

Module templates share common functionality to ensure compliance.

# Custom Types

Render custom types based on the template specified for a new record.

- Enable from the `Edit` view of qualifying templates.
- Maintain from the Summary page of qualifying templates.

# Custom Statuses

Render custom statuses for a new record based on the template.

- Enable from the `Edit` view of qualifying templates.
- Maintain from the Summary page of qualifying templates.

# Extranet

Control access to a new record.

- **None -** All users have access to the record.
- **Parent Enabled -** Limited to users with access to the parent
- **Record Enabled -** Limited to users with access to the record

# Repeatability

Control how many times a template can be used for a `Parent`.

- **One per parent -** Only one record is used when saving data
- **One active per parent -** Only one active record is used when saving data
- **Many per parent -** A new record will be created when saving data

# Method

Specify a `Method` to generate data for the template.

- **Class Name -** Module containing the operation
- **Operation -** Operation used for returning data
- **Parameters -** Additional parameters used for the method