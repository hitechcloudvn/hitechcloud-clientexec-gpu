# HiTechCloud Cloud GPU for ClientExec

[Tiếng Việt](README.vi.md) · [hitechcloud-clientexec-core](https://github.com/hitechcloudvn/hitechcloud-clientexec-core)

ClientExec server plugin **`hitechcloudgpu`** that resells HiTechCloud Cloud GPU (GPU Instance, NVIDIA B300/DGX B200/DGX H100/DGX Spark, GPU Clusters, AI Platform) from [my.hitechcloud.vn](https://my.hitechcloud.vn) through the public User API.

## Requirements

ClientExec 6.x, PHP 8.1+, a my.hitechcloud.vn account with a personal access token (`hbuat_…`) and enough account credit.

## Install

1. Download `hitechcloud-clientexec-gpu-vX.Y.Z.zip` from [Releases](../../releases) and extract it into `plugins/server/` (you get `plugins/server/hitechcloudgpu/` with dependencies in `vendor/`).
2. Settings → Products → Servers → add a server with plugin **HiTechCloud Cloud GPU**: token, OTE sandbox first, pay with credit. In each product, open the plugin settings and set the HiTechCloud product id and cycle. There is no automatic product import for ClientExec (no documented API for plugins to create products).

## Function mapping

| ClientExec | HiTechCloud User API |
|---|---|
| Server settings | API token (encrypted), OTE sandbox yes/no, pay with credit; *Test connection* = `GET /details` |
| Package settings | HiTechCloud product id, HiTechCloud billing cycle (1/3/6 months, 1/2/3 years), config options JSON, suspension mode |
| Create | `POST /order/{id}` + `POST /invoice/{id}/credit`; the upstream id is stored in *Server Acct Properties* first, so a failed payment never leads to a second order (use *PayUpstreamInvoice* after topping up) |
| Suspend / UnSuspend | Suspends / unsuspends every VM of the service (`POST /service/{id}/vms/{vm}/suspend|unsuspend`). |
| Delete | `POST /service/{id}/cancel` `immediate=true` (skipped if already cancelled) |
| Package change (upgrade) | `POST /service/{id}/upgrade` + credit payment |
| RenewUpstream (admin action) | `POST /service/{id}/renew` + credit payment — ClientExec has no renewal hook for server plugins, so run this action when the customer renews (or automate it) |
| PayUpstreamInvoice (admin action) | `POST /invoice/{id}/credit` |

## Limitations (honest)

Operations the User API does not offer **fail with a clear error** instead of pretending to succeed. The upstream service is billed to your HiTechCloud account when it is created.

## Tested

This plugin was **not** run inside a real ClientExec installation: ClientExec is commercial software and no licence was available for testing. What was verified: the HiTechCloud calls it makes, run on OTE (27/12/2026, sandbox account): order of product 3201 + credit payment, details, renewal + credit payment, suspension per group, cancellation; the ClientExec glue is covered by unit tests with ClientExec stubbed and a mock HTTP handler, in CI. Please try it on a staging ClientExec with the OTE sandbox first.

## License

MIT
