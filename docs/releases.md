# PacketWolf build notes

## New in 2.0.0

> **What the public image contains (checked 2026-12-20).** `ghcr.io/zyvorai/zyvor-packetwolf:latest` is the same image as `2026.10.26.1`, built 2026-10-26; there is no `2.0.x` tag yet. Inspecting it shows the live flows Console view, the MCP server and the kernel API, but still the 1.x names: `NETPRED_*` variables and a `/network/zeus` route. So the 2.0.0 rename, the `PACKETWOLF_HUBBLE_TRANSPORT` setting and the Zyra MCP tools below describe the 2.0.0 build, not what `docker run` gives you today. `GET /health` on the public image reports `version` `1.0.0`.

| | |
|---|---|
| **Renamed (breaking)** | See [Upgrading from 1.x](#upgrading-from-1x). |
| **Zyra tools over MCP** | The read-only MCP server (`POST /api/mcp`) now also exposes 53 `zyra_*` read-only tools generated from Zyra's registry, in addition to the existing tools. `forensic_pack`, `rbac_ai`, `tenant_ai` and `enterprise_audit` are admin-only; four preview/pilot tools are excluded; cluster-wide credentials only. Still **off by default** (`PACKETWOLF_MCP_ENABLED=true`). |
| **Live flows Console view** | A terminal-style window with colored flow lines, newest first, and a LIVE or POLLING status. Switch with the Table/Console toggle on the Flows page, or open it full screen at `/embed/flows`. It stays dark in both light and dark themes. |
| **Newest flows** | Flow lists, tiles and stats now read the newest flows from Hubble; before, they could show data about a minute old. |
| **Hubble over gRPC** | The API reads Hubble Relay over gRPC, including the live WebSocket stream, with no `hubble` subprocess per request. `PACKETWOLF_HUBBLE_TRANSPORT=auto\|grpc\|cli` (default `auto` falls back to the CLI). Relay TLS/mTLS is configurable with `PACKETWOLF_HUBBLE_TLS=true` (or an `https://` address) plus `_CA`, `_SERVER_NAME`, `_CERT` and `_KEY`. **Not claimed:** the TLS handshake has not been tested against a real TLS Relay. |
| **Console polish** | The header and sign-in use the PacketWolf wolf mark; the verdict filter now also applies to live flows; Anomalies rows are keyboard accessible; Compliance reads "Audited n of N". |

### Upgrading from 1.x

2.0.0 renames the product surface, **with no aliases**:

- Zeus is now **Zyra** (AI copilot): REST `/api/v1/network/zyra/*`, env `PACKETWOLF_ZYRA_*`.
- NetPredator is now **PacketWolf**; the CLI binary `netpred` is now `packetwolf` (for example `packetwolf explain <service>`).
- Environment variables `NETPRED_*` are now `PACKETWOLF_*`.
- The CRD kind is `PacketWolfAutoPolicy`, and all 9 CRDs share one API group, `packetwolf.zyvor.dev`.

## Added in 2026.10.26.1

| | |
|---|---|
| **BPF Attachments** | Lists the eBPF programs PacketWolf expects to be attached, whether each really is, and flags drift, so a silent loss of a hook after a NIC or kernel change is visible. On a Cilium cluster it also lists Cilium's own datapath programs: the core ones are expected, the rest are shown as observed. Read-only. |
| **Network changes** | Records which link, address, route or neighbour changed on a node, and when, and derives findings such as *default route removed*, *uplink down* and *MTU changed*. Linux only. |
| **Per-second metrics** | One-second resolution rates for flows, API requests, 5xx responses and node network counters, kept for the last 15 minutes. Unavailable sources say so; nothing is invented. |
| **Node isolation (shadow)** | A dry run of isolating a node: which pods would be evicted, which services would lose endpoints, what the healer would do, and the blast radius. It changes nothing in the cluster. |
| **MCP server** | `POST /api/mcp` exposes 18 read-only tools (Zyra tools were added in 2.0.0, see above) to AI agents (Claude Code, Claude Desktop and other MCP clients). **Off by default.** Uses the same authentication as the REST API and is stricter about who may call it. |
