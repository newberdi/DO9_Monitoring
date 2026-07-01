# DO9 Monitoring — Мониторинг микросервисного приложения

Проект по настройке системы мониторинга для микросервисного приложения бронирования отелей. Включает сбор метрик, логирование, визуализацию и алертинг.

## Архитектура

Приложение состоит из семи микросервисов на Spring Boot, развернутых в Docker Swarm:

| Сервис | Назначение | Порт |
|--------|-----------|------|
| gateway-service | Точка входа, маршрутизация запросов | 8087 |
| session-service | Аутентификация и авторизация | 8081 |
| booking-service | Бронирование отелей, отправка статистики в RabbitMQ | 8083 |
| hotel-service | Управление информацией об отелях | 8082 |
| loyalty-service | Программа лояльности | 8085 |
| payment-service | Обработка платежей | 8084 |
| report-service | Получение статистики из RabbitMQ | 8086 |

Стек мониторинга:

| Сервис            | Назначение                            | Порт |
| -------------------| ---------------------------------------| ------|
| Prometheus        | Сбор и хранение метрик                | 9090 |
| Loki              | Хранение логов                        | 3100 |
| Promtail          | Сбор логов Docker-контейнеров         | —    |
| Grafana           | Визуализация метрик и логов           | 3000 |
| Node Exporter     | Системные метрики (CPU, RAM, диск)    | 9100 |
| cAdvisor          | Метрики контейнеров                   | 8080 |
| Blackbox Exporter | Проверка доступности внешних ресурсов | 9115 |
| Alertmanager      | Управление алертами                   | 9093 |

## Возможности

- Сбор бизнес-метрик через Micrometer (бронирования, сообщения RabbitMQ, запросы)
- Сбор системных метрик (CPU, память, контейнеры)
- Централизованный сбор логов через Loki
- Дашборд Grafana с 16 панелями
- Алерты с уведомлениями в Telegram и Email
- Проверка доступности внешних ресурсов

## Быстрый старт

### Требования

- Docker Engine 20.10+
- Docker Compose v2
- Docker Swarm (3 ноды: 1 manager + 2 worker)
- Vagrant + VirtualBox (для локального развертывания)

### Развертывание

1. Клонировать репозиторий:
```bash
git clone https://github.com/your-username/do9-monitoring.git
cd do9-monitoring/src/app
```

2. Запустить виртуальные машины:
```bash
vagrant up
```

3. Подключиться к manager-ноде:
```bash
vagrant ssh manager01
```

4. Запустить основной стек приложения:
```bash
cd /home/vagrant/app
docker stack deploy -c docker-compose.yml app
```

5. Запустить стек мониторинга:
```bash
docker stack deploy -c monitoring-stack.yml monitoring
```

6. Проверить статус:
```bash
docker stack services app
docker stack services monitoring
```

### Доступ к сервисам

| Сервис | URL | Логин |
|--------|-----|-------|
| Приложение (через nginx) | http://localhost:8087 | — |
| Prometheus | http://localhost:9090 | — |
| Grafana | http://localhost:3000 | admin / admin |
| Alertmanager | http://localhost:9093 | — |

## Метрики

### Бизнес-метрики (Micrometer)

| Метрика | Тип | PromQL |
|---------|-----|--------|
| Количество бронирований | Counter | `app_bookings_total` |
| Отправленные сообщения в RabbitMQ | Counter | `app_rabbitmq_messages_sent_total` |
| Обработанные сообщения RabbitMQ | Counter | `app_rabbitmq_messages_processed_total` |
| Запросы к Gateway | Counter | `rate(app_gateway_requests_total[5m])` |
| Запросы авторизации | Counter | `rate(app_auth_requests_total[5m])` |

### Системные метрики

| Метрика              | Источник                 | PromQL                                                        |
| ----------------------| --------------------------| ---------------------------------------------------------------|
| Количество нод       | node_exporter            | `count(count by (nodename) (node_uname_info))`                |
| Использование CPU    | node_exporter / cAdvisor | `rate(node_cpu_seconds_total[5m])`                            |
| Использование памяти | node_exporter            | `node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes` |

### Алерты

| Алерт     | Условие                       | Severity |
| -----------| -------------------------------| ----------|
| HighCPU   | CPU > 10% на любом контейнере | Warning  |
| HighRAM   | Занято > 1 ГБ RAM             | Critical |
| LowMemory | Доступно < 100 МБ             | Critical |

Уведомления: Telegram (основной), Email (резервный).

## Технологии

- **Backend:** Java 8, Spring Boot 2.3-2.5
- **Брокер сообщений:** RabbitMQ
- **База данных:** PostgreSQL
- **Контейнеризация:** Docker, Docker Swarm
- **Мониторинг:** Prometheus, Grafana, Loki
- **Сбор логов:** Promtail
- **Экспортеры:** Node Exporter, cAdvisor, Blackbox Exporter
- **Алертинг:** Alertmanager
- **Инфраструктура:** Vagrant, VirtualBox