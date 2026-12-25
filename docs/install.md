# Install and operate PacketWolf

How to run the public image, check that it works, and keep it running. For a
Kubernetes install with the Helm chart, see [Kubernetes](#kubernetes).

## Requirements

| | |
|---|---|
| Image | `ghcr.io/zyvorai/zyvor-packetwolf`, Linux x86_64 only (no arm64 image yet) |
| Runtime | Docker, or Podman 4.4+ with systemd for the Quadlet files |
| Redis | The image looks for `redis://redis:6379`; the files in [`deploy/`](../deploy) start one |
| Secrets | `JWT_SECRET` (32+ characters), `PACKETWOLF_ADMIN_API_KEY`, `PACKETWOLF_ADMIN_PASSWORD`. No defaults exist |
| Port | 9191 (console, REST API and health endpoints) |
| Cluster | Optional for an evaluation; Cilium and Hubble are needed for flow data |

Published tags at the time of writing: `latest`, `2026.10.26`, `2026.10.26.1`.
Pin a tag for anything you keep; `latest` moves. The tags list is the source of
truth, not this page.

## Choose a run mode

| You have | Use |
|---|---|
| One machine, a quick look | [Compose](#compose-evaluation) |
| A Linux host you want it to survive reboots on | [Quadlet](#quadlet-rootless-podman-with-systemd) |
| A Kubernetes cluster with Cilium | [Kubernetes](#kubernetes) |

## Compose (evaluation)

```bash
cd deploy/compose
cp packetwolf.env.example packetwolf.env
# fill in the three secrets (commands are in the file), then:
chmod 600 packetwolf.env
docker compose up -d        # or: podman compose up -d
```

> Status: **not run end to end.** The Redis `user:` line is the fix found while
> testing the Quadlet files below (the Redis image's root entrypoint fails when
> all capabilities are dropped); the same file has only been syntax-checked.

## Quadlet (rootless Podman with systemd)

```bash
mkdir -p ~/.config/containers/systemd ~/.config/packetwolf
cp deploy/quadlet/* ~/.config/containers/systemd/
cp deploy/compose/packetwolf.env.example ~/.config/packetwolf/packetwolf.env
chmod 600 ~/.config/packetwolf/packetwolf.env       # fill in the three secrets
systemctl --user daemon-reload
systemctl --user start packetwolf
loginctl enable-linger "$USER"                      # keep it up after logout
```

The first start pulls about 83 MiB for PacketWolf plus Redis. Pulls and
startup took about a minute on a busy host.

## Verify

```bash
curl -s http://127.0.0.1:9191/health
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9191/ready    # 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:9191/api/v1/flows   # 401 without a credential
```

Expected on a machine with no Kubernetes behind it (observed on image
`2026.10.26.1`):

```json
{"health_mode":"standard","status":"degraded","subsystems":{"cache":"ok","hubble_relay":"unavailable","kubernetes":"unavailable"}, ...}
```

`degraded` is correct there: the cache is `ok` and the cluster pieces are
unavailable. Open `http://127.0.0.1:9191`, sign in as `admin` with the password
you set. Without a cluster, pages that need cluster data show empty states.

What was observed on the tested Quadlet install: the sign-in page loaded with no
browser console errors; the process runs as the image's non-root user
(`uid=1000 cilium`) with a read-only root filesystem and all capabilities
dropped. Signing in and the pages behind it were **not** exercised.

## Settings you will want

| Variable | Why |
|---|---|
| `ALLOWED_ORIGINS` | The log warns that CORS defaults to localhost origins. Set it to the URL users open when you put a proxy in front |
| `PACKETWOLF_MCP_ENABLED=true` | Turns on the read-only MCP server; see [mcp.md](mcp.md) |
| `HUBBLE_ADDRESS` | Hubble Relay address; the image default is the in-cluster `hubble-relay.kube-system.svc.cluster.local:80` |
| `RUST_LOG` | Log level, default `info` |

The port binds to `127.0.0.1` in the files here. To reach it from other
machines, put a TLS reverse proxy in front instead of publishing the port.

## Upgrade and roll back

1. Pick the new tag from the registry tag list.
2. Change the `Image=` line (Quadlet) or `PACKETWOLF_TAG` (Compose).
3. Restart: `systemctl --user restart packetwolf`, or `docker compose up -d`.
4. Check `/health` again. To roll back, set the previous tag and restart.

State lives in the `packetwolf-data` volume (`/var/lib/packetwolf`) and Redis in
`packetwolf-redis`. Back them up before an upgrade:

```bash
podman volume export packetwolf-data > packetwolf-data.tar     # Docker: use a helper container
```

> Upgrading across the 1.x to 2.0 rename is breaking (variables `NETPRED_*` became
> `PACKETWOLF_*`). See [upgrading from 1.x](releases.md#upgrading-from-1x). No 2.0 tag
> is published on the public image yet, so this applies once one is.

## Uninstall

```bash
systemctl --user stop packetwolf packetwolf-redis
rm ~/.config/containers/systemd/packetwolf* ~/.config/packetwolf -r
systemctl --user daemon-reload
podman volume rm systemd-packetwolf-data systemd-packetwolf-redis   # deletes your data
```

Check the volume names with `podman volume ls` first; removing them is permanent.

## Kubernetes

The Helm chart and the cluster install guide come with a 30-day trial or a
subscription ([book a PoC](https://zyvor.dev/poc)). The chart generates the admin
password and API key on first install, trusts no caller by default, and needs
`api.trustedProxies` set when behind an ingress. Nothing here replaces it.

## Troubleshooting

| You see | Cause and fix |
|---|---|
| Redis unit exits with status 127 | The Redis image's entrypoint needs capabilities that were dropped. Run it as `999:999` (already set in these files) |
| `/health` is `degraded` | Expected without Kubernetes and Hubble; check `subsystems` for what is unreachable |
| Sign-in fails on a fresh install | Use user `admin` and the value of `PACKETWOLF_ADMIN_PASSWORD` |
| Browser blocks API calls behind a proxy | Set `ALLOWED_ORIGINS` to the public URL |
