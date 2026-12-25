# Run modes

Three ways to run PacketWolf from the public image `ghcr.io/zyvorai/zyvor-packetwolf`.
Pick one; the full walkthrough, with a verify step, is in [docs/install.md](../docs/install.md).

| You have | Use | Files |
|---|---|---|
| Docker or Podman on one machine, for an evaluation | Compose | [`compose/`](compose) |
| A Linux host with Podman 4.4+ and systemd, to keep it running | Quadlet (rootless) | [`quadlet/`](quadlet) |
| A Kubernetes cluster with Cilium and Hubble | The Helm chart that comes with a trial or subscription | [book a 60-day evaluation](https://zyvor.dev/poc) |

The image is Linux x86_64 and runs as a non-root user. It needs three secrets
(`JWT_SECRET`, `PACKETWOLF_ADMIN_API_KEY`, `PACKETWOLF_ADMIN_PASSWORD`) and Redis
at `redis://redis:6379`; both files here start Redis for you. The console binds
to `127.0.0.1` by default: put a TLS reverse proxy in front before exposing it.
