## Мониторинг

### Part 1. Получение метрик и логов

#### 1. Docker Swarm из первого проекта

![vagrantfile](images/image_01.png)


#### 2. Написать при помощи библиотеки Micrometer сборщики метрик приложения

**Micrometer** — это библиотека для сбора метрик из Java-приложения.

Определяем к каким сервисам относится и какой файл менять:

| Метрика | Сервис | Файл |
|---------|--------|------|
| Количество отправленных сообщений в RabbitMQ | booking-service | `QueueProducer.java` |
| Количество обработанных сообщений в RabbitMQ | report-service | `QueueConsumer.java` |
| Количество бронирований | booking-service | `BookingController.java` |
| Количество полученных запросов на gateway | gateway-service | `GatewayController.java` |
| Количество полученных запросов на авторизацию пользователей | session-service | `SessionController.java` |

**Добавили в каждый сервис:**

1. **В `pom.xml`** — две зависимости:
   - `micrometer-registry-prometheus` — отдаёт метрики в формате Prometheus
   - `spring-boot-starter-actuator` — показывает состояние приложения (health, метрики, инфо)

2. **В `application.properties`**:

```properties
management.endpoints.web.exposure.include=health,info,prometheus,metrics
management.endpoint.prometheus.enabled=true
management.metrics.export.prometheus.enabled=true
```

Spring Boot включает эндпоинт `/actuator/prometheus`, по которому Prometheus забирает метрики.

3. **Метрики — счётчики (Counter)**

Для каждого сервиса создали `MetricsConfig.java`, где счётчики объявлены как Bean'ы.

| Сервис | Метрика | Что считает |
|--------|---------|-------------|
| booking-service | `app.bookings.total` | Каждый раз, когда кто-то бронирует отель |
| booking-service | `app.rabbitmq.messages.sent` | Каждый раз, когда сообщение уходит в RabbitMQ |
| report-service | `app.rabbitmq.messages.processed` | Каждый раз, когда сообщение получено из RabbitMQ |
| gateway-service | `app.gateway.requests.total` | Каждый HTTP-запрос к gateway |
| session-service | `app.auth.requests.total` | Каждый запрос на авторизацию/регистрацию |

**Как это работает в коде:**

```java
// 1. Запрашиваем счётчик у Spring Boot
@Autowired
private Counter authRequests;
// 2. В нужном месте увеличиваем на 1
authRequests.increment();
```

При запущенном приложении по адресу `http://localhost:8081/actuator/prometheus` видны метрики:

![prometheus](images/image_04.png)

Эти цифры **Prometheus Server** забирает каждые 15 секунд и складывает в свою базу, а **Grafana** потом нарисует красивые графики.

**Пересобираем образы и пушим на Docker Hub:**

![hub do9](images/image_05.png)

#### 3. Добавить логи приложения с помощью Loki

Настраиваем Loki. Используем [конфиг для Docker](https://github.com/grafana/loki/blob/main/cmd/loki/loki-docker-config.yaml).

<details>
  <summary>Подробно про каждую переменную</summary>
  
  ```yaml
  server:
    http_listen_port: 3100
    grpc_listen_port: 9096
  ```
  Docker: явно указываем порты. **gRPC** — протокол для общения между сервисами в кластерном режиме. По умолчанию 9095.
  
  ```yaml
  query_range:
    results_cache:
      cache:
        embedded_cache:
          enabled: true
          max_size_mb: 100
  ```
  Кеширует повторяющиеся запросы от Grafana (100 МБ в памяти).
  
  ### Блок `common` — общие настройки хранения
  
  ```yaml
  common:
    instance_addr: 127.0.0.1
    path_prefix: /loki
    storage:
      filesystem:
        chunks_directory: /loki/chunks
        rules_directory: /loki/rules
    replication_factor: 1
    ring:
      kvstore:
        store: inmemory
  ```
  
  - `instance_addr: 127.0.0.1` — адрес экземпляра в кластере
  - `path_prefix: /loki` — базовая директория для всех файлов
  - `storage: filesystem` — локальное хранение (для разработки)
  - `chunks_directory` — сжатые логи за период
  - `replication_factor: 1` — одна копия данных
  - `ring: kvstore: inmemory` — координация между экземплярами в памяти
  
  ### Блок `schema_config`
  
  ```yaml
  schema_config:
    configs:
      - from: 2020-10-24
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: index_
          period: 24h
  ```
  
  - `store: tsdb` — новый быстрый тип индекса
  - `schema: v13` — актуальная версия схемы индексации
  - `period: 24h` — новый индексный файл каждые 24 часа
  
  ### Блок `ingester`
  
  ```yaml
  ingester:
    wal:
      enabled: true
      dir: /loki/wal
  ```
  **WAL (Write-Ahead Log)** — журнал предзаписи. Если Loki упадёт, логи не потеряются.
  
  ### Блок `limits_config`
  
  ```yaml
  limits_config:
    reject_old_samples: true
    reject_old_samples_max_age: 168h
    ingestion_rate_mb: 10
    ingestion_burst_size_mb: 20
  ```
  
  - `reject_old_samples` — отклонять логи старше недели
  - `ingestion_rate_mb: 10` — макс. скорость приёма 10 МБ/с
  - `ingestion_burst_size_mb: 20` — временное превышение до 20 МБ/с
</details>

Для сбора логов с контейнеров и отправки в Loki настраиваем [Promtail](app/loki/promtail-config.yml).

#### 4. Создаём [новый стек](app/monitoring-stack.yml) для Docker Swarm с сервисами Prometheus Server, Loki, node_exporter, blackbox_exporter, cAdvisor.

**Таблица сервисов мониторинга:**

| Сервис | Роль | Что собирает | Откуда берёт данные | Куда отправляет | Кому нужно |
|--------|------|-------------|---------------------|-----------------|------------|
| **Prometheus** | Центральный сборщик метрик | Метрики всех сервисов | Скрейпит HTTP-эндпоинты `/metrics` | Хранит в TSDB | Grafana |
| **Loki** | Центральное хранилище логов | Логи всех сервисов | Принимает push от Promtail | Хранит в чанках | Grafana |
| **Promtail** | Агент сбора логов | Логи Docker-контейнеров | Читает JSON-файлы логов на диске | Отправляет в Loki | Loki |
| **Node Exporter** | Экспортер системных метрик | CPU, RAM, диск, сеть | Читает `/proc`, `/sys`, `/` хоста | Отдаёт `/metrics` | Prometheus |
| **cAdvisor** | Экспортер метрик контейнеров | CPU, RAM, I/O контейнеров | Читает cgroups, Docker API | Отдаёт `/metrics` | Prometheus |
| **Blackbox Exporter** | Проверка доступности извне | HTTP статусы, TCP, DNS, ICMP | Сам делает запросы | Отдаёт `/metrics` | Prometheus |

Проверяем получение метрик на порту 9090:

![prometheus page](images/image_06.png)


### Part 2. Визуализация

#### 1. Развернуть Grafana как новый сервис в стеке мониторинга

![grafana page](images/image_07.png)

#### 2. Добавить в [Grafana дашборд](app/grafana/dashboards/monitoring-dashboard.json) метрики

| Метрика | PromQL / LogQL запрос | Тип панели |
|---------|------------------------|------------|
| Количество нод | `count(count by (nodename) (node_uname_info))` | Stat |
| Количество контейнеров | `count(container_last_seen{name=~".+"})` | Stat |
| Количество стеков | `count(count by (container_label_com_docker_stack_namespace) (container_last_seen{container_label_com_docker_stack_namespace!=""}))` | Stat |
| Количество CPU | `count(node_cpu_seconds_total{mode="idle"})` | Stat |
| Использование CPU по сервисам | `rate(container_cpu_usage_seconds_total{name=~".+"}[5m]) * 100` | Time Series |
| Использование CPU по ядрам и узлам | `100 - (avg by (instance, cpu) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)` | Time Series |
| Затраченная RAM | `node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes` | Time Series |
| Доступная память | `node_memory_MemAvailable_bytes` | Time Series |
| Занятая память | `node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes` | Time Series |
| Доступность google.com | `probe_success{instance="http://www.google.com"}` | Stat |
| Отправленные сообщения в RabbitMQ | `app_rabbitmq_messages_sent_total` | Stat |
| Обработанные сообщения в RabbitMQ | `app_rabbitmq_messages_processed_total` | Stat |
| Количество бронирований | `app_bookings_total` | Stat |
| Запросы на Gateway | `rate(app_gateway_requests_total[5m])` | Time Series |
| Запросы на авторизацию | `rate(app_auth_requests_total[5m])` | Time Series |
| Логи приложения | `{container=~".+"}` | Logs |

![dashboard 1](images/image_08.png)

![dashboard 2](images/image_09.png)

![dashboard 3](images/image_10.png)


### Part 3. Отслеживание критических событий

#### 1. Развернуть Alertmanager как новый сервис в стеке мониторинга

![alert manager](images/image_11.1.png)

Указываем Prometheus где лежат правила алертов и кому отправлять:

![alert prom](images/image_11.2.png)

Добавляем Alertmanager сервис, который принимает алерты от Prometheus и сможет потом рассылать уведомления, но пока ставим заглушку:

![alert prom](images/image_11.3.png)

#### 2. Добавляем критические события

- Доступная память меньше 100 МБ
- Затраченная RAM больше 1 ГБ
- Использование CPU по сервису превышает 10%

![alert config](images/image_12.png)

Состояние порта:

![alert port](images/image_13.png)

Проверяем алерты:

```bash
docker run -d --name stress-cpu -ti alpine sh -c "apk add stress-ng && stress-ng --cpu 2 --timeout 120s"
```

![alert result](images/image_14.png)

#### 3. Настроить оповещения через email и Telegram

**Яндекс:**
1. Зайти на `mail.yandex.ru`
2. Настройки → Безопасность → Пароли приложений
3. Создать пароль для `Alertmanager`

**Telegram:**
1. Найти `@BotFather` → `/newbot` → задать имя → получить **BOT_TOKEN**
2. Зайти на `https://api.telegram.org/bot<BOT_TOKEN>/getUpdates`
3. Отправить боту любое сообщение → получить **CHAT_ID**
4. Подставить в конфиг `BOT_TOKEN` и `CHAT_ID`

**Нагружаем ноды c помощью stress:**

```bash
docker run -d --name stress-cpu -ti alpine sh -c "apk add stress-ng && stress-ng --cpu 2 --timeout 120s"
docker run -d --name stress-ram -ti alpine sh -c "apk add stress-ng && stress-ng --vm 1 --vm-bytes 1500M --timeout 60s"
docker run -d --name stress-mem -ti alpine sh -c "apk add stress-ng && stress-ng --vm 2 --vm-bytes 3500M --timeout 120s"
```

Или через Postman:

![postman 100](images/image_15.png)

**Проверяем дашборд:**

![stress grafana 1](images/image_16.png)

![stress grafana 2](images/image_17.png)

**Результат на почте:**

![alerts mail](images/image_18.png)

![alerts mail full](images/image_19.png)

**Результат в Telegram:**

![alerts tg](images/image_20.png)
