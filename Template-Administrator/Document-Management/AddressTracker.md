[[_TOC_]]

# Overview

The `AddressTracker` plugin generates a child `Contact` to track a mailing.

# Prepare

Set the `Outbound Tracking` property of the `Document` and create a child `Contact` to track the mailing.

| Parameters | Type | Description |
| - | - | - |
| OrganizationCertID | String | The tracking id used for creating the tracking barcode. |

| Table | Field | Value |
| - | - | - |
| Document | Outbound Tracking | Generated tracking number |
| Contact | Type | **Tracking Mailing Address** |

# Send

Not implemented.

# Receive

Not implemented.

# GetOutboundStatus

Not implemented.

# GetReturnStatus

Not implemented.
