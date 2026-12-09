# Reboot Retail Equipment Support

Reboot is a ServiceNow project for reporting equipment faults, guiding store staff through troubleshooting, and dispatching technicians when a repair is needed.

## Current project baseline

- **Store Associate** — Report a fault, reply to a clarification request, and follow approved troubleshooting guidance.
- **Equipment Technician** — View dispatch tasks and linked cases, and record repair notes in the completion dialog.
- **Support Admin** — Review equipment cases, monitor dispatch tasks, and browse the equipment directory.

Project testing verified portal clarification, self-service resolution, automatic dispatch, cold-storage alarm routing, and technician visibility of linked tasks.

See [the baseline inventory](BASELINE.md) for the reviewed ServiceNow configuration and sample equipment, fault cases, and dispatch tasks.

## Verification still open

- Check that technician closeout updates the task and linked case.
- Confirm the native comment workflow for store associates.
- Verify direct portal sign-in for both non-admin roles.
- Confirm how standard task priority should align with dispatch priority.
