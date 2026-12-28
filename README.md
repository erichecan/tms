# TMS

![Transport management workflow from freight to delivery](assets/readme/tms-hero.svg)

> Connect freight operations, dispatch, pricing, and finance in one transport workflow.

TMS is a transport management system for freight and delivery operations. The repository combines frontend and backend workspaces and includes workflows for shipment handling, dispatch, customer pricing, and operational reporting.

## Repository setup

Requires Node.js and the database configuration used by the selected workspace.

```bash
npm install
npm run build
```

The root build runs the backend and frontend workspace builds. Workspace-specific commands and environment setup are documented in `apps/` and `docs/`.

## Stack

Node.js workspaces with separate frontend and backend applications, plus PostgreSQL tooling.
