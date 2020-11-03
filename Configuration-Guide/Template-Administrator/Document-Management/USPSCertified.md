[[_TOC_]]

# Overview

The `USPSCertified` plugin generates certified mailing numbers prior to a mail merge, so you can use the certified mailing number as part of the merge data. This allows legal documents to inject the certified mailing number anywhere in the document, without the need to coordinate “exact print coordinates” with a mailing vendor.

# Prepare

Set the `Outbound Tracking` property of the `Document` and create a child `Contact` for the certified mailing.

| Parameters | Type | Description |
| - | - | - |
| MailerID | String | The USPS account number used for creating the tracking barcode. |

| Table | Field | Value |
| - | - | - |
| Document | Outbound Tracking | Generated tracking number |
| Contact | Outbound Bar Code Key | Generated bar code |
| Contact | Outbound Tracking Key | `Output Tracking ID` |
| Contact | Type | **Certified Mailing Address** |

# Send

Not implemented.

# Receive

Not implemented.

# GetOutboundStatus

Not implemented.

# GetReturnStatus

Not implemented.
