# Reboot PDI V2 baseline

Captured from the project portal and scoped application on December 9, 2026 (Philippine time).

| File | Contents |
| --- | --- |
| `reboot-scoped-baseline.xml` | 180 reviewed configuration updates from the ServiceNow scoped application, including business rules, tables, portal records, and roles. |
| `sample-equipment.csv` | 11 demo equipment records from Store Equipment Directory. |
| `sample-fault-cases.csv` | 21 demo fault cases from Equipment Fault Cases. |
| `sample-dispatch-tasks.csv` | 7 demo tasks from Technician Dispatch Queue, with parent case numbers where the portal displays them. |

The scoped export had demo data enabled but contained configuration and seed scripts without rows from the three demo tables. The CSVs capture the visible business fields from those tables for review and demonstration. Their identifiers are display numbers. To load them elsewhere, map equipment and case references before importing into ServiceNow.

The public XML omits the demo-user provisioning script. Instance-specific Global configuration, user assignments, and related test records outside the scoped app need separate review. The XML has been parsed and reviewed for publication. A full restore on another instance has not been tested.
