<div align="center">

# PacketWolf

[![Image: ghcr.io](https://img.shields.io/badge/image-ghcr.io%2Fzyvorai%2Fzyvor--packetwolf-0071e3?style=flat-square&labelColor=1d1d1f&logo=docker&logoColor=white)](https://github.com/orgs/zyvorai/packages/container/package/zyvor-packetwolf)
[![Release](https://img.shields.io/github/v/release/zyvorai/zyvor-packetwolf-site?style=flat-square&color=0071e3&labelColor=1d1d1f&label=release)](https://github.com/zyvorai/zyvor-packetwolf-site/releases)
[![Platform: Linux x86_64](https://img.shields.io/badge/platform-linux%20x86__64-0071e3?style=flat-square&labelColor=1d1d1f)](#requirements)
[![Cilium](https://img.shields.io/badge/cilium-first-ff9f0a?style=flat-square&labelColor=1d1d1f)](#requirements)
[![License: Zyvor Production v2.0](https://img.shields.io/badge/License-Zyvor%20Production%20v2.0-0071e3)](LICENSE)

[![Book a demo](https://img.shields.io/badge/Book_a_demo-0071e3?style=for-the-badge)](https://zyvor.dev/schedule?utm_source=github&utm_medium=packetwolf&utm_campaign=readme_hero)
[![60-day evaluation](https://img.shields.io/badge/60--day_evaluation-000000?style=for-the-badge)](https://zyvor.dev/poc?utm_source=github&utm_medium=packetwolf&utm_campaign=readme_hero)
[![Run the image](https://img.shields.io/badge/Run_the_image_in_a_minute-ff9f0a?style=for-the-badge)](#run-it)

<img src="assets/hero-dark.jpg" alt="PacketWolf: know which process made the call. Fix it before it pages you." width="100%">

### Know which process made the call. Fix it before it pages you.

**Kernel-native network intelligence for Kubernetes.** PacketWolf ties every connection to the process behind it, learns your traffic into Cilium policy, explains an incident across kernel, DNS, network and Kubernetes in one view, and proposes the fix.

**Process-to-socket attribution** · **AutoPolicy for Cilium** · **Cross-layer root cause** · **Healer proposals, with chaos and replay records to document validation** · **Read-only MCP server for AI agents (opt-in)**

[**Run it**](#run-it) · [**Console**](#the-console) · [**Security**](#security-model) · [**What you get**](#what-you-get) · [**New**](#new-in-200) · [**Docs**](#documentation) · [**Requirements**](#requirements) · [**Plans**](#plans-and-licence) · [**Talk to Zyvor**](https://zyvor.dev/?utm_source=github&utm_medium=packetwolf&utm_campaign=readme_hero)

</div>

[Client overview (PDF)](docs/PacketWolf-Client-Overview.pdf)

---

> **This repository publishes binaries and documentation only.** There is no product source code here. The container image is built from the product and published to GitHub Container Registry; the site and this page describe it.

## Why PacketWolf

| When this happens… | PacketWolf gives you… |
|---|---|
| Tools show pod-to-pod traffic, not which process opened the socket | Kernel attribution: *which process* made *which call* |
| Network policies are guesswork | AutoPolicy learns real traffic and suggests Cilium rules |
| An incident spans DNS, the network, the kernel and Kubernetes | `packetwolf explain <service>`: one cross-layer root cause |
| Several clusters, one opaque network | A single pane for topology and policy across clusters |
| Podman and Docker containers are invisible to cluster tools | A node agent that surfaces non-Kubernetes containers |
| Firefighting is reactive | A healer that proposes fixes, with chaos and replay records to document the validation |

## The console

One web console for flows, topology, policy, approvals and audit. It has light and dark themes, a search palette (`Cmd/Ctrl+K`) and a phone layout. Pages show a dash or *not available* when data is missing, never an invented zero.

**New in 2.0.0: the live flows Console.** Every flow as one colored line, newest first, drops in red, streaming as it happens. It stays dark in both themes, and it also opens full screen at `/embed/flows`.

<img src="assets/screens/console-desktop-dark.jpg" alt="PacketWolf live flows Console: a terminal-style window streaming colored flow lines, dropped flows highlighted in red, with a LIVE indicator." width="100%">

| Light | Dark |
|---|---|
| <img src="assets/screens/servicemap-desktop-light.jpg" alt="Service Map, light"> | <img src="assets/screens/servicemap-desktop-dark.jpg" alt="Service Map, dark"> |
| <img src="assets/screens/approvals-desktop-light.jpg" alt="Policy Approvals, light"> | <img src="assets/screens/approvals-desktop-dark.jpg" alt="Policy Approvals, dark"> |
| <img src="assets/screens/users-desktop-light.jpg" alt="User Accounts with namespace scopes, light"> | <img src="assets/screens/users-desktop-dark.jpg" alt="User Accounts with namespace scopes, dark"> |
| <img src="assets/screens/flows-desktop-light.jpg" alt="Flow Monitor, light"> | <img src="assets/screens/flows-desktop-dark.jpg" alt="Flow Monitor, dark"> |

On a phone: <img src="assets/screens/flows-phone-light.jpg" alt="Flow Monitor on a phone" width="180"> <img src="assets/screens/approvals-phone-dark.jpg" alt="Policy Approvals on a phone, dark" width="180"> <img src="assets/screens/palette-phone-light.jpg" alt="Search palette on a phone" width="180">

*Screenshots are taken from the current build against synthetic sample data (invented namespaces and workloads).*

## Security model

Deny by default; decided on the server, not in the browser. Full summary: [docs/security.md](docs/security.md).

| | |
|---|---|
| **Roles and capabilities** | Viewer and partner read; operator simulates and applies low-impact containment; approver approves; security-admin simulates, contains, approves and has break-glass; admin does everything |
| **Namespace-scoped accounts** | Limit an account to named namespaces. A flow is visible when its source or destination is in scope; cluster-level data is refused. The namespace list wins over the role |
| **Approvals** | One person submits a Cilium policy, another approves it after reviewing the diff. Both are recorded and the policy is validated again before it is applied |
| **Audit** | Time, actor, action, target and outcome, kept 30 days. Record-only actions are marked `recorded` |
| **Sessions** | Server-side sign-out, an absolute session lifetime, role and scope changes that reach tokens already issued, lockout on repeated failures |
| **Defaults** | No default password or key, cluster-network trust off, guarded `kubectl`, webhooks that refuse private addresses unless allowed |

**Not claimed:** node cordon and drain (opt-in at install) and the Tetragon views have been tested against mocks, not a live cluster; capture, mirror, chaos and replay entries are records only.

## What you get

<img src="assets/social-card.jpg" alt="Observe, attribute, learn, explain, heal: the five steps PacketWolf covers" width="100%">

A web console, a CLI (`packetwolf`), a terminal UI and a REST API in one image. The console has a Table view and a Live flows Console view for flows, and the Zyra copilot's tools are available to AI agents over the opt-in MCP server.

| Area | Pages and capabilities |
|---|---|
| **Overview** | Cluster health for Cilium, Hubble and PacketWolf itself; events; nodes; endpoints; containers (including non-Kubernetes ones); Cilium status |
| **Observability** | Live flow monitor (Table or Console view) with verdicts, drops and L7 context; service map; heatmap; dependencies; latency; SLOs; DNS monitor; bandwidth; metrics; network changes |
| **Security** | Policy editors (visual and rule builder) with approvals and baselines; ingress, egress and pod security; anomaly detection; workload containment; runtime security; encryption and WireGuard; mutual auth; compliance; audit log |
| **Intelligence** | Kernel Intel (process-to-pod attribution), AutoPolicy, healer, root cause, war room, graph explorer, forecasting, troubleshooting, the Zyra network copilot |
| **Operations** | Canary; chaos, replay, packet capture and mirror records (record-only); multi-cluster and Cluster Mesh; BGP peering; node drain; BPF Attachments |
| **Networking** | Load balancer, ingress, egress gateway, service mesh, kube-proxy replacement, IPAM, cost analytics |
| **eBPF data** | Conntrack table, policy map, IP cache, load-balancer map, drop analytics |
| **System** | Settings, users, roles and namespace scopes, SSO (OIDC, SAML, LDAP), API access, a generated OpenAPI spec of every route |

About 90 pages and 60 embeddable panels in the console's navigation. Full list: [docs/pages.md](docs/pages.md).

## Kernel intelligence: which process made the call

Cilium and Hubble show which pods talked. PacketWolf's node agent adds *who inside the node*: it joins every socket to the process, container and pod that owns it, so a flow no longer ends at an IP address.

| | |
|---|---|
| **Process attribution** | Resolves socket to process to container to pod from procfs (`/proc/net/tcp`, `/proc/PID/fd`, `/proc/PID/cgroup`). Recognizes Docker, containerd and CRI-O containers. |
| **Connection lifecycle** | Watches each attributed TCP connection change state: SYN_SENT, ESTABLISHED, FIN_WAIT, closed. |
| **DNS consumers** | Shows which processes and pods are talking to port 53. |
| **Behavioral fingerprints** | A CPU, I/O and memory profile per process (from `/proc/PID/status`, `io` and `stat`), and drift away from it. |
| **Cross-layer explanation** | `packetwolf explain <service>` joins kernel, flow, DNS and policy state into one root-cause explanation. The same engine feeds the incidents view in the terminal UI. |

Use it from the CLI (`packetwolf kernel connections`, `dns`, `fingerprints`, `capability`), the REST API (`/api/v1/kernel/*`) or the **Kernel Intel** page in the console.

**Boundaries:** it reads procfs only, so it needs no eBPF privileges. It never reads command lines, environment variables or payloads. Linux nodes only, through the node agent. **Not claimed:** optional eBPF syscall and latency tracers exist in the code but are not part of the console or of what is described here.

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

The migration guide ("Upgrading to the renamed release") ships with the release notes.

## Added in 2026.10.26.1

| | |
|---|---|
| **BPF Attachments** | Lists the eBPF programs PacketWolf expects to be attached, whether each really is, and flags drift, so a silent loss of a hook after a NIC or kernel change is visible. On a Cilium cluster it also lists Cilium's own datapath programs: the core ones are expected, the rest are shown as observed. Read-only. |
| **Network changes** | Records which link, address, route or neighbour changed on a node, and when, and derives findings such as *default route removed*, *uplink down* and *MTU changed*. Linux only. |
| **Per-second metrics** | One-second resolution rates for flows, API requests, 5xx responses and node network counters, kept for the last 15 minutes. Unavailable sources say so; nothing is invented. |
| **Node isolation (shadow)** | A dry run of isolating a node: which pods would be evicted, which services would lose endpoints, what the healer would do, and the blast radius. It changes nothing in the cluster. |
| **MCP server** | `POST /api/mcp` exposes 18 read-only tools (Zyra tools were added in 2.0.0, see above) to AI agents (Claude Code, Claude Desktop and other MCP clients). **Off by default.** Uses the same authentication as the REST API and is stricter about who may call it. |

## Run it

The image runs the API and the web console on port 9191. For an evaluation on one machine:

```bash
docker run -d --name packetwolf -p 9191:9191 \
  -e JWT_SECRET="$(openssl rand -hex 32)" \
  -e PACKETWOLF_ADMIN_API_KEY="$(openssl rand -hex 24)" \
  -e PACKETWOLF_ADMIN_PASSWORD='choose-a-strong-password' \
  ghcr.io/zyvorai/zyvor-packetwolf:latest
```

Give it about 20 seconds to start, then open `http://localhost:9191` and sign in as `admin` with the password you set. `GET /health` reports `degraded` until Kubernetes and Hubble are reachable. Without a Kubernetes cluster and Cilium behind it, pages that depend on cluster data show their empty states; the console itself, sign-in and the pages that read the host work.

Files for running it under Compose or as a systemd service are in [deploy/](deploy); the walkthrough is [docs/install.md](docs/install.md).

To turn on the MCP server, add `-e PACKETWOLF_MCP_ENABLED=true` and see [docs/mcp.md](docs/mcp.md).

**In a cluster.** The full experience needs the API to reach Kubernetes and Hubble. The Helm chart and the install guide come with a trial or subscription. The chart generates a random admin password and API key on first install, trusts no caller by default and bundles a pinned `kubectl`; behind an ingress, set `api.trustedProxies` to the proxy's CIDR so lockouts and rate limits see real client addresses. Deployment packages: [book a 60-day evaluation](https://zyvor.dev/poc?utm_source=github&utm_medium=packetwolf&utm_campaign=readme_run).

## Documentation

- [Feature guide (PDF, 29 pages)](downloads/PacketWolf-Feature-Guide.pdf): access, first workflows, the security model and every capability, with screenshots
- [Install and operate](docs/install.md): Compose and rootless Podman (Quadlet) files, verify, upgrade, uninstall
- [Security summary](docs/security.md)
- [Page index](docs/pages.md)
- [MCP server](docs/mcp.md)

## Requirements

| | |
|---|---|
| **Platform** | Linux x86_64 image. An arm64 image is not published yet. |
| **Cluster** | Kubernetes with Cilium and Hubble for the full feature set. PacketWolf is Cilium-first. |
| **Kernel** | eBPF features (attribution, BPF Attachments, Network changes) need a Linux host with BPF available to the agent; elsewhere they report *unavailable* and never show invented data. |
| **Secrets** | `JWT_SECRET` (32+ characters), `PACKETWOLF_ADMIN_API_KEY` and `PACKETWOLF_ADMIN_PASSWORD` are required. Nothing ships with a default password or key. |

## Plans and licence

PacketWolf is proprietary software distributed in binary form under the [PacketWolf licence](LICENSE).

| Plan | What you get | Elsewhere (USD, excl. tax) | India (INR, incl. 18% GST) |
|---|---|---|---|
| **Professional** | Entry edition, updates and upgrades, business-hours support | USD 29 per managed core per year | INR 2,874 per managed core per year |
| **Enterprise** | Advanced edition, updates and upgrades, priority support | USD 49 per managed core per year | INR 4,857 per managed core per year |
| **Premium** | Contracted scope with 24x7 critical intake | Quote | Quote |

Priced per managed core with an annual minimum of USD 3,000 (INR 297,360 incl. GST in India); the minimum is an annual contract value and applies after discounts. Volume: 256-499 cores -10%, 500-999 -15%, 1,000 and above -20%; multi-year: 2 years -5%, 3 years -10%; discounts capped at 25% together.

Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking where a buy page exists; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact [sales@zyvor.dev](mailto:sales@zyvor.dev).

Trial: a 30-day trial key comes with the deployment package; no data is lost when it ends. Buy / get a quote: [zyvor.dev/buy](https://zyvor.dev/buy).

## Verify what you pulled

```bash
docker pull ghcr.io/zyvorai/zyvor-packetwolf:latest
docker image inspect ghcr.io/zyvorai/zyvor-packetwolf:latest --format '{{index .RepoDigests 0}}'
```

Release notes list the digest of each published tag.

## Part of the Zyvor platform

[**Netra**](https://github.com/zyvorai/zyvor-netra) is the standalone, CNI-independent eBPF companion with leased emergency control. PacketWolf is the Cilium-first flagship; the two are counterparts, not a wired pipeline. See [zyvor.dev](https://zyvor.dev).

<div align="center">

© 2026 ZyvorAI Labs Private Limited · [zyvor.dev](https://zyvor.dev) · [info@zyvor.dev](mailto:info@zyvor.dev)

</div>

## License

Source-available under the [Zyvor Production Licence v2.0](LICENSE) (SPDX `LicenseRef-Zyvor-Production-2.0`). Copyright © 2026 Zyvor AI Labs Private Limited.

**Free, with no order** ([PacketWolf Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. Other use needs a paid Order.
