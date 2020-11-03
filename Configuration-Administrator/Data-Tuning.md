# Data Retention

Unless otherwise specified in a contract, QBO systems shall be configured to implement the following data retention (purge) policies.

|Tables|Purged|Comments|
|-|-|-|
|*History|90 days after creation.|History tables serve as an audit trail around changes being made. They typically have no utility after a week.|
|*Log|90 days after creation.|Log tables serve as instrumentation for various QBO modules. They typically have no utility after a week.|
|Parent|7 years after last activity.|Parent tables such as Property, Process (without a parent), shall be purged 7 years after no activity, defined as editing a parent record, or adding/editing a descendant record.|
|Generic|Upon purge of parent.|Generic tables such as Message, Attachment, Contact, and Decision shall be purged when their parent record is purged.|
|*Template|Upon purge of all instance records.|Template tables define the behavior of instance tables, such as Attachment, Decision, and Message. They shall be retained as long as any instance records (see Generic above) are retained.| 

