# Speedtest Exporter

<p align="center">
  <img src="./assets/speedtest.png" width="90"/>
  <img src="./assets/prometheus.png" width="83"/>
  <br>
</p>
<p align="center">A Prometheus exporter for monitoring internet speed with <a href="https://speedtest.net">speedtest.net</a>.</p>

<p align="center">
  <a href="https://github.com/veerendra2/speedtest_exporter/actions/workflows/ci.yml"><img src="https://github.com/veerendra2/speedtest_exporter/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/veerendra2/speedtest_exporter/actions/workflows/release.yml"><img src="https://github.com/veerendra2/speedtest_exporter/actions/workflows/release.yml/badge.svg" alt="Release"></a>
  <a href="https://github.com/veerendra2/speedtest_exporter/releases/latest"><img src="https://img.shields.io/github/v/release/veerendra2/speedtest_exporter" alt="Latest Release"></a>
  <a href="https://github.com/veerendra2/speedtest_exporter/blob/main/LICENSE"><img src="https://img.shields.io/github/license/veerendra2/speedtest_exporter" alt="License"></a>
  <a href="https://github.com/veerendra2/speedtest_exporter/stargazers"><img src="https://img.shields.io/github/stars/veerendra2/speedtest_exporter" alt="GitHub stars"></a>
  <a href="https://github.com/veerendra2/speedtest_exporter/network/members"><img src="https://img.shields.io/github/forks/veerendra2/speedtest_exporter" alt="GitHub forks"></a>
  <a href="https://ghcr.io/veerendra2/speedtest_exporter"><img src="https://img.shields.io/badge/ghcr.io-amd64%20%7C%20arm64-blue?style=flat&logo=docker&logoColor=white" alt="Docker"></a>
</p>

## Features

- Uses the [multi-target exporter pattern](https://prometheus.io/docs/guides/multi-target-exporter/): every scrape runs one probe against one speedtest.net server, so one exporter can measure several servers
- Supports specific speedtest.net server selection (uses [speedtest.net API](https://www.speedtest.net/api/js/servers) via [speedtest-go](https://github.com/showwin/speedtest-go.git))
- Auto-selects nearest server when not specified or if requested server is unavailable
- Includes geographical metadata (user/server location)

## Deployment

### Usage

```bash
Usage: speedtest_exporter [flags]

A Prometheus exporter for monitoring internet speed with speedtest.net

Flags:
  -h, --help                    Show context-sensitive help.
      --address=":8080"         The address where the server should listen on ($ADDRESS).
      --max-connections=4       Number of parallel TCP streams for bandwidth test ($MAX_CONNECTIONS)
      --log-format="console"    Set the output format of the logs. Must be "console" or "json" ($LOG_FORMAT).
      --log-level=INFO          Set the log level. Must be "DEBUG", "INFO", "WARN" or "ERROR" ($LOG_LEVEL).
      --log-add-source          Whether to add source file and line number to log records ($LOG_ADD_SOURCE).
      --version                 Print version information and exit
```

### Using Docker

> Uses distroless base image (`gcr.io/distroless/static:nonroot`) for minimal attack surface and smaller image size. Multi-arch support for `linux/amd64` and `linux/arm64`.

```bash
docker run -d -p 8080:8080 ghcr.io/veerendra2/speedtest_exporter:latest
```

#### Docker Compose

```yaml
---
name: speedtest_exporter
services:
  speedtest_exporter:
    image: ghcr.io/veerendra2/speedtest_exporter:latest
    container_name: speedtest_exporter
    ports:
      - "8080:8080"
    restart: unless-stopped
    hostname: speedtest_exporter
```

## Endpoints

| Endpoint                       | What it does                                                        |
| ------------------------------ | ------------------------------------------------------------------- |
| `/probe?target=<name>`         | Runs one speedtest and returns its metrics. Add `&server_id=1234` to pick a server for this scrape. |
| `/metrics`                     | The exporter's own metrics (Go runtime, process). Never runs a speedtest. |

`target` is a name you choose; it becomes the `target` label on every metric
from that probe, so one exporter can measure several servers side by side.

> **Upgrading from an earlier version:** speedtests no longer run on `/metrics`.
> An existing scrape job still gets HTTP 200 there but collects no speedtest
> results. Point it at `metrics_path: /probe` (see
> [Prometheus Configuration](#prometheus-configuration)). Also changed: every
> metric now has a `target` label, the global `SERVER_ID` setting is replaced
> by the per-scrape `server_id` parameter, and the scrape duration metric is
> now `speedtest_probe_duration_seconds` (was `speedtest_scrape_duration_seconds`).

## Exported Metrics

```text
# HELP speedtest_download_speed_bps Download speed in bits per second.
# TYPE speedtest_download_speed_bps gauge
speedtest_download_speed_bps{target="nearest"} 2.64761758619317e+08

# HELP speedtest_latency_seconds Network latency to the speedtest server in seconds.
# TYPE speedtest_latency_seconds gauge
speedtest_latency_seconds{target="nearest"} 0.028449016

# HELP speedtest_probe_duration_seconds Total time taken to complete the speedtest.
# TYPE speedtest_probe_duration_seconds gauge
speedtest_probe_duration_seconds{target="nearest"} 23.171728333

# HELP speedtest_status Whether the speedtest was successful (-1 = partial success, 0 = failure, 1 = success).
# TYPE speedtest_status gauge
speedtest_status{distance="121.286353",server_country="Germany",server_id="17982",server_lat="51.9066",server_lon="12.5416",server_name="osts-01.wittenberg-net.de.prod.hosts.ooklaserver.net:8080",target="nearest",user_ip="[REDACTED]",user_isp="Vodafone Germany",user_lat="REDACTED",user_lon="REDACTED"} 1

# HELP speedtest_upload_speed_bps Upload speed in bits per second.
# TYPE speedtest_upload_speed_bps gauge
speedtest_upload_speed_bps{target="nearest"} 5.175917158818312e+07
```

`speedtest_status` is the one to alert on: `1` = all three tests passed, `-1` = partial, `0` = failed.

## Grafana Dashboard

Pre-built Grafana dashboards are available for both VictoriaMetrics and Prometheus data sources:

| Data Source Type | Dashboard JSON                                                                                |
| ---------------- | --------------------------------------------------------------------------------------------- |
| Prometheus       | [speedtest-exporter-prometheus.json](./assets/speedtest-exporter-prometheus.json)             |
| VictoriaMetrics  | [speedtest-exporter-victoriametrics.json](./assets/speedtest-exporter-victoriametrics.json)   |

Both dashboards have a datasource picker at the top, so they work with any
Grafana that has a Prometheus or VictoriaMetrics datasource. If a panel says
"Datasource not found", pick your datasource from that dropdown.

![grafana-dashboard-screenshot.png](./assets/grafana-dashboard-screenshot.png)

## Prometheus Configuration

```yaml
scrape_configs:
  - job_name: "speedtest"
    metrics_path: /probe
    scrape_interval: 1h
    scrape_timeout: 150s
    params:
      target: ["nearest"] # becomes the target label
    static_configs:
      - targets: ["speedtest_exporter:8080"]
    relabel_configs:
      - source_labels: [__param_target]
        target_label: instance
```

`instance` is relabelled from `target` because every probe comes from the same
exporter address; without it all targets share one `instance`.

### Measuring several servers

Add one scrape config per target, each with its own `job_name` and its own
`server_id`:

```yaml
scrape_configs:
  - job_name: "speedtest_nearest"
    metrics_path: /probe
    scrape_interval: 1h
    scrape_timeout: 150s
    params:
      target: ["nearest"]
    static_configs:
      - targets: ["speedtest_exporter:8080"]
    relabel_configs:
      - source_labels: [__param_target]
        target_label: instance

  - job_name: "speedtest_berlin"
    metrics_path: /probe
    scrape_interval: 1h
    scrape_timeout: 150s
    params:
      target: ["berlin"]
      server_id: ["17982"]
    static_configs:
      - targets: ["speedtest_exporter:8080"]
    relabel_configs:
      - source_labels: [__param_target]
        target_label: instance
```

**Notes:**

- Server selection is per scrape, via `server_id` in the query string. There is
  no global setting — that is what makes one exporter serve several servers.
  Omit `server_id` for the nearest server. If the requested server cannot be
  found the probe fails (`speedtest_status 0`) instead of measuring another
  server under the same `target`.
- Probes are serialised — one speedtest at a time, because two at once measure
  each other. A probe that has to wait more than 30 seconds gets HTTP 503
  rather than a wrong number. Stagger your scrapes so they do not overlap.
- A probe is bounded by 2 minutes, so keep `scrape_timeout` above that (150s).
- `/probe` runs a real speedtest and is unauthenticated: do not expose it to
  untrusted networks.

## Resource Usage

CPU and memory usage over a 30-day window (Docker, hourly scrapes):

![CPU and Memory Usage Screenshot](./assets/speedtest-exporter-cpu-memory-usage.png)

## Development

### Build & Test

#### Using Taskfile

_Install Taskfile: [Installation Guide](https://taskfile.dev/docs/installation)_

```bash
# Available tasks
task --list
task: Available tasks for this project:
* all:                   Run comprehensive checks: format, lint, security and test
* build:                 Build the application binary for the current platform
* build-docker:          Build Docker image
* build-platforms:       Build the application binaries for multiple platforms and architectures
* dev:                   Runs the development stack: exporter, VictoriaMetrics and Grafana
* fmt:                   Formats all Go source files
* install:               Install required tools and dependencies
* lint:                  Run static analysis and code linting using golangci-lint
* run:                   Runs the main application
* security:              Run security vulnerability scan
* test:                  Runs all tests in the project      (aliases: tests)
* vet:                   Examines Go source code and reports suspicious constructs
```

#### Using GoReleaser

_Install GoReleaser: [Installation Guide](https://goreleaser.com/install/)_

```bash
# Build locally
goreleaser release --snapshot --clean
...
```

#### Dev Stack

Exporter, VictoriaMetrics, Prometheus and Grafana with both dashboards already
provisioned:

```bash
task dev
```

See [development/README.md](./development/README.md) for URLs and details.

---

> _Inspired by [danopstech/speedtest_exporter](https://github.com/danopstech/speedtest_exporter) which is no longer actively maintained._
