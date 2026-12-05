# charts

Personal collection of Helm charts, published via GitHub Pages.

**Pages URL**: https://cservinl.github.io/charts

## Usage (CLI)

```
helm repo add cservinl https://cservinl.github.io/charts
helm repo update
helm search repo cservinl
```

## Usage (Rancher UI)

Apps → Repositories → Create:
- Name: `cservinl` (or your preferred alias)
- Index URL: `https://cservinl.github.io/charts`

Charts will then be browsable/installable under Apps → Charts.

## Charts

- **home-assistant** — minimal Home Assistant chart, no forced dependencies (no Postgres/CNPG requirement, no bundled zigbee2mqtt/nats).
- **matter-server** — Matter.js Server, a companion WebSocket service for Home Assistant's Matter integration. Drop-in replacement for the deprecated `python-matter-server` (no longer maintained).
- **node-red** — Node-RED, flow-based event/automation glue.
- **openclaw** — OpenClaw multi-agent gateway (home automation + per-campaign marketing agents), adapted from OpenClaw's official Kubernetes manifests.
- **knime-runner** — headless KNIME batch-executor, run on-demand as a Job (ECS-Fargate-style: prepared image + params, runs to completion, results on a shared PVC).
- **pihole** — Pi-hole DNS/ad-blocking, with the `forge-ca`/TLS + LAN DNS pattern every other service here reuses.
- **llama-server** — thin chart (Service + EndpointSlice, no selector) exposing the host-native llama.cpp process to the cluster.
- **prismarium** — Prismarium research workspace for any cluster: ClusterIP by default, optional ingress, embeddings from an endpoint you give it.
- **prismarium-dev** — the forge cluster's own Prismarium deployment (host name, certificate issuer and node ports fixed).

## Releasing

Publishing is automated via `.github/workflows/release.yml` (`helm/chart-releaser-action`) — bump the chart's `version` in its `Chart.yaml` and push to `main`; it packages, creates a GitHub Release, and updates `index.yaml` on the `gh-pages` branch automatically.
