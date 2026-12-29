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

## 工程方法

我做复杂系统坚持架构先行：先定边界与契约，再用类型检查、单元测试和 CI 持续验证规则；每一步都可检查，最后由人审阅实际结果。
