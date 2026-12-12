<div align="center">

<img src="../../assets/icons/asup.dashboards.svg" width="80" alt="">

# Dashboards

**Dashboards fed by aSup's tools, your data and HTTP, with alerts and probes.**

`asup.dashboards` · Linux and Windows (x86_64) · ≈ 32 MB (Linux), 22 MB (Windows) · an add-on of [aSup](../../README.md)

</div>

<p align="center"><img src="../../assets/screenshots/asup.dashboards.webp" alt="Dashboards: daily readers, platforms, genres and most read books of a reading app" width="900"></p>

## What it adds

- **Dashboards view and tabs**: panels on a 24-column grid, drawn from aSup's read-only tools (servers, databases, clusters, brokers), datasets, files and HTTP.
- **Alerts and probes** that watch your data.
- **Templates**, for example application errors (Sentry, GlitchTip) and observability (Prometheus, Loki, Grafana, Alertmanager, Tempo, Jaeger, Traefik, nginx, Apache, Caddy).
- **aSup Dashboards** also runs on its own, with SQLite, CSV, JSON and HTTP panels.

## For your agents

The `asup_dashboards` server: your agents build and change dashboards and their panels for you.

## Install

The aSup installer adds it with every other add-on. Otherwise, open the **Extensions** view in aSup
and click **Install** on it. It is installed once for the whole PC, and each profile turns it on or
off.

## Good to know

- Dashboards are `.asupdash` files. Without the add-on, the Dashboards module is off.
