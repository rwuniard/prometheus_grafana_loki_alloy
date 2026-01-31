# Monitoring Stack

A Docker-based monitoring and logging stack using Prometheus, Grafana, Loki, and Alloy.

## Overview

This project provides a complete observability solution for monitoring metrics and collecting logs from Docker containers.

### Components

| Service | Description | Port |
|---------|-------------|------|
| **Prometheus** | Time-series database for metrics collection and storage | 9090 |
| **Grafana** | Visualization and dashboarding platform | 4000 |
| **Loki** | Log aggregation system (like Prometheus, but for logs) | 3100 |
| **Alloy** | Telemetry collector that discovers and collects logs/metrics from Docker containers | 12345 |

## Prerequisites

- Docker Desktop (or Docker Engine with Docker Compose)
- macOS, Linux, or Windows with WSL2

## Quick Start

### 1. Create the Docker Network

```bash
docker network create monitoring-stack
```

### 2. Start the Stack

```bash
cd monitoring-stack
docker-compose up -d
```

### 3. Verify Services are Running

```bash
docker-compose ps
```

All containers should show status `Up`.

### 4. Access the Services

| Service | URL |
|---------|-----|
| Grafana | http://localhost:4000 |
| Prometheus | http://localhost:9090 |
| Loki | http://localhost:3100 |
| Alloy UI | http://localhost:12345 |

## Grafana Setup

### Login

- **URL:** http://localhost:4000
- **Username:** `admin`
- **Password:** `admin` (you'll be prompted to change it)

### Add Data Sources

#### Prometheus

1. Go to **Menu** → **Connections** → **Data sources**
2. Click **Add data source**
3. Select **Prometheus**
4. Set URL: `http://prometheus:9090`
5. Click **Save & Test**

#### Loki

1. Click **Add data source**
2. Select **Loki**
3. Set URL: `http://loki:3100`
4. Click **Save & Test**

### Import Dashboards

1. Go to **Menu** → **Dashboards** → **New** → **Import**
2. Enter a Dashboard ID and click **Load**
3. Select the appropriate data source
4. Click **Import**

**Recommended Dashboard IDs:**

| ID | Name | Data Source |
|----|------|-------------|
| 3662 | Prometheus Overview | Prometheus |
| 13639 | Loki Dashboard | Loki |

## Exploring Data

### View Logs

1. Go to **Explore** in Grafana
2. Select **Loki** as the data source
3. Try these queries:

```logql
# All logs from all containers
{container=~".+"}

# Logs from a specific container
{container="prometheus"}

# Search for errors
{container=~".+"} |= "error"

# Filter by log level (if JSON formatted)
{container=~".+"} | json | level="error"
```

### View Metrics

1. Go to **Explore** in Grafana
2. Select **Prometheus** as the data source
3. Try these queries:

```promql
# Check which targets are up
up

# Container CPU usage
rate(container_cpu_usage_seconds_total[5m])

# Memory usage
container_memory_usage_bytes
```

## Project Structure

```
monitoring/
├── README.md
├── create_docker_network.sh
├── prometheus/
│   └── prometheus.yml          # Prometheus configuration
└── monitoring-stack/
    ├── docker-compose.yml      # Docker Compose configuration
    ├── config.alloy            # Alloy collector configuration
    └── loki-config.yml         # Loki configuration
```

## Configuration Files

### prometheus.yml

Configures Prometheus scrape targets. Add your applications here to collect metrics.

```yaml
scrape_configs:
  - job_name: 'my-app'
    static_configs:
      - targets: ['my-app:8080']
```

### config.alloy

Configures Alloy to:
- Discover Docker containers automatically
- Collect logs and send to Loki
- Scrape metrics and send to Prometheus

### loki-config.yml

Configures Loki storage, retention, and ingestion settings.

## Adding Your Applications

### Automatic Log Collection

Any container running on the `monitoring-stack` network will have its logs automatically collected by Alloy.

```bash
docker run -d --network monitoring-stack --name my-app my-image
```

### Metrics Collection

To collect metrics from your application:

1. Expose a `/metrics` endpoint in your application (Prometheus format)
2. Add your application to `prometheus/prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'my-app'
    static_configs:
      - targets: ['my-app:8080']
```

3. Restart Prometheus:

```bash
docker-compose restart prometheus
```

## Common Commands

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs for all services
docker-compose logs -f

# View logs for a specific service
docker logs prometheus -f
docker logs grafana -f
docker logs loki -f
docker logs alloy -f

# Restart a specific service
docker-compose restart alloy

# Check service health
curl http://localhost:3100/ready   # Loki
curl http://localhost:9090/-/ready # Prometheus
```

## Troubleshooting

### Loki shows "ingester not ready"

This is normal during startup. Wait 15-20 seconds and try again.

### Alloy configuration errors

Check Alloy logs:
```bash
docker logs alloy
```

Validate the configuration at http://localhost:12345

### No logs appearing in Grafana

1. Verify Alloy is running: `docker-compose ps`
2. Check Alloy UI: http://localhost:12345
3. Verify Loki data source is configured correctly in Grafana
4. Try the query `{container=~".+"}` in Grafana Explore

### Cannot connect to data source

Ensure you're using the Docker service name (not `localhost`):
- Prometheus: `http://prometheus:9090`
- Loki: `http://loki:3100`

## Stopping the Stack

```bash
# Stop services (keeps data)
docker-compose down

# Stop services and remove volumes (deletes all data)
docker-compose down -v
```

## License

MIT
