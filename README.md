# DO9 Monitoring — Microservices Monitoring System

A monitoring system for a hotel booking microservices application. Includes metrics collection, logging, visualization, and alerting.

## Architecture

The application consists of seven Spring Boot microservices deployed in Docker Swarm:

| Service | Purpose | Port |
|---------|---------|------|
| gateway-service | Entry point, request routing | 8087 |
| session-service | Authentication and authorization | 8081 |
| booking-service | Hotel booking, RabbitMQ statistics | 8083 |
| hotel-service | Hotel information management | 8082 |
| loyalty-service | Loyalty program | 8085 |
| payment-service | Payment processing | 8084 |
| report-service | Statistics from RabbitMQ | 8086 |

Monitoring stack:

| Service | Purpose | Port |
|---------|---------|------|
| Prometheus | Metrics collection and storage | 9090 |
| Loki | Log storage | 3100 |
| Promtail | Docker container log collection | — |
| Grafana | Metrics and logs visualization | 3000 |
| Node Exporter | System metrics (CPU, RAM, disk) | 9100 |
| cAdvisor | Container metrics | 8080 |
| Blackbox Exporter | External resource health checks | 9115 |
| Alertmanager | Alert management | 9093 |

## Features

- Business metrics via Micrometer (bookings, RabbitMQ messages, requests)
- System metrics (CPU, memory, containers)
- Centralized log collection via Loki
- Grafana dashboard with 16 panels
- Alerts with Telegram and Email notifications
- External resource health checks

## Quick Start

### Prerequisites

- Docker Engine 20.10+
- Docker Compose v2
- Docker Swarm (3 nodes: 1 manager + 2 workers)
- Vagrant + VirtualBox (for local deployment)

### Deployment

1. Clone the repository:
```bash
git clone https://github.com/your-username/do9-monitoring.git
cd do9-monitoring/src/app
```

2. Start virtual machines:
```bash
vagrant up
```

3. Connect to the manager node:
```bash
vagrant ssh manager01
```

4. Deploy the application stack:
```bash
cd /home/vagrant/app
docker stack deploy -c docker-compose.yml app
```

5. Deploy the monitoring stack:
```bash
docker stack deploy -c monitoring-stack.yml monitoring
```

6. Check status:
```bash
docker stack services app
docker stack services monitoring
```

### Access

| Service | URL | Credentials |
|---------|-----|-------------|
| Application (via nginx) | http://localhost:8087 | — |
| Prometheus | http://localhost:9090 | — |
| Grafana | http://localhost:3000 | admin / admin |
| Alertmanager | http://localhost:9093 | — |

## Metrics

### Business Metrics (Micrometer)

| Metric | Type | PromQL |
|--------|------|--------|
| Total bookings | Counter | `app_bookings_total` |
| RabbitMQ messages sent | Counter | `app_rabbitmq_messages_sent_total` |
| RabbitMQ messages processed | Counter | `app_rabbitmq_messages_processed_total` |
| Gateway requests | Counter | `rate(app_gateway_requests_total[5m])` |
| Auth requests | Counter | `rate(app_auth_requests_total[5m])` |

### System Metrics

| Metric | Source | PromQL |
|--------|--------|--------|
| Node count | node_exporter | `count(count by (nodename) (node_uname_info))` |
| CPU usage | node_exporter / cAdvisor | `rate(node_cpu_seconds_total[5m])` |
| Memory usage | node_exporter | `node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes` |

### Alerts

| Alert | Condition | Severity |
|-------|-----------|----------|
| HighCPU | CPU > 10% on any container | Warning |
| HighRAM | Used > 1 GB RAM | Critical |
| LowMemory | Available < 100 MB | Critical |

Notifications: Telegram (primary), Email (secondary).

## Technologies

- **Backend:** Java 8, Spring Boot 2.3-2.5
- **Message Broker:** RabbitMQ
- **Database:** PostgreSQL
- **Containerization:** Docker, Docker Swarm
- **Monitoring:** Prometheus, Grafana, Loki
- **Log Collection:** Promtail
- **Exporters:** Node Exporter, cAdvisor, Blackbox Exporter
- **Alerting:** Alertmanager
- **Infrastructure:** Vagrant, VirtualBox