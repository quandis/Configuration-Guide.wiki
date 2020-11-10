[[_TOC_]]

# Overview

The Customer Relationship Management (CRM) module manages names and addresses of individuals, companies, teams, courts, countries, states, counties and courts.  It also implements `Labels`, which allows you to categorize records simply by labeling them, and providers filtering and reporting based on these labels.  Import or create companies and individuals, tracking messages, tasks, documents and accounting data.

The module provides seamless integration with third party data sources such as:

- Google Maps, Bing, Yahoo, MapQuestion and SmartyStreets for geocoding
- Department of Defense SCRA for determining US military active duty status
- Credit bureaus for ordering credit reports
- Lexis-Nexis for pulling address history, alias searches, background checks, criminal records searches and more

The core table of the `Contact` module tracks names and addresses of individuals, be it account holders, interested parties, prospective clients, or any other “Rolodex” type information. Some of the advances tracking includes:

- Aliases: any contact may have unlimited aliases associated with the contact, including a date range during which the alias was in use (or “valid”)
- Licenses: tracking drivers licenses, passports, real estate licenses, attorney bar numbers, and other such professional certifications
- Geocoding: automatically validate any address, including looking up it’s latitude and longitude to perform proximity searching
- Social Security Numbers: encrypt stored social security numbers, control precisely which users may unmask” a SSN, and log every request for unmasking
- Language tracking: assist with call campaigns

# Home Page

The `Contact` Home Page works in accordance with [Home Pages](/quandis/Configuration-Guide/wiki/Manager#home-pages).

## Organizations

- Extends the functionality of a `Contact` by providing an `Extranet` security layer. This is ideal for setting up access for business partners such as clients and vendors.

# Summary Page

The `Contact` Summary Page works in accordance with [Summary Pages](/quandis/Configuration-Guide/wiki/Manager#summary-pages).

| **Activity Panel** | **Description** |
| - | - |
| Contact Methods | `Contact Methods` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) and allow for managing email addresses and phone numbers for a `Contact`. |
| Licenses | `Licenses` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) and allow for managing professional licenses for a `Contact`. |
| Child Contacts | `Child Contacts` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) and allow for managing `Contacts` related to a specific a `Contact`. |

## Organization

| **Panel** | **Name** | **Description** |
| - | - | - |
| Activity | Contact Methods | `Contact Methods` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) and allow for managing email addresses and phone numbers for an `Organization`. |
| Users | Users | `Users` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results). |
| Accounting | Ledgers | `Ledgers` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results). |
| Accounting | Payment Methods | `Payment Methods` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) and allow for a credit card charge or ACH transaction for an `Organization`. |
| Configuration | Configuration | Configuration overrides by `Organization` for default application settings |
| Configuration | Coverage | `Coverage` works in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results).  Any `Contact` base module may be assigned multiple “regions”. This is useful when vendors perform work based in a particular state, county, city or even ZIP code. Because the `Contact` module can geocode, QBO provides the ability to find which vendors are eligible to be assigned. |
| Configuration | Import Files | `Import Files` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results). |
| Configuration | Licenses | `Licenses` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results) and allow for managing professional licenses for an `Organization`. |
| Configuration | Worklists | `Worklists` work in accordance with [Search Results](/quandis/Configuration-Guide/wiki/Manager#search-results). |

# Plugins

## Bankruptcy Monitoring

QBO is integrated with every US Bankruptcy Court, and can conduct searches to see if a contact has filed for bankruptcy. For known bankruptcies, cases can be automatically refreshed, include docket and document information.

## Credit Reporting

QBO is integrated with all credit bureaus, and can order credit on demand, as part of a workflow, or as part of a batch scrub.

Credit data includes:

- The credit report PDF
- FICO (and other) top-level scores
- All trade line data (for use with your own analytics or our Scoring module)
 
Credit reporting requires that you establish an account with the credit bureaus, and your account setup determines whether the credit reports are “hard” or “soft” pulls.

## Geocoding

Geocoding in the process of validating an address, and determining a latitude and longitude (lat and lng) for the address. Given a lat and lng for an address, computers excel at calculating distance, driving directions, travel times, and all such nifty features found in Google Maps, Bing, or other mapping servicing.  QBO can be configured to automatically geocode contact-related information as it’s imported into QBO, or as part of a workflow, scheduled job, or even “on the fly” as a user is keying in an address.

This allows you to quickly validate address information to ensure it’s accurate; invalid or suspect addresses can be flagged for exception management as you see fit.

## Military Active Duty Status

Any contact may be seamlessly updated with a US military active duty status, via a built-in connection to the Quandis Military Search service.

If you need to know which of your customers are on (or have been on) active duty, you can perform an SCRA check:

- From a workflow (e.g. as several points in a default process)
- As part of a scheduled job (e.g. a quarterly portfolio scrub), or
- While on the phone with a borrower
