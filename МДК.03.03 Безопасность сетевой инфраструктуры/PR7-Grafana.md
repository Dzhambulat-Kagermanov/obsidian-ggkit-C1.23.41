# Практическая работа № 7. Настройка системы мониторинга Prometheus и Grafana

## Цель работы

Научиться настраивать сбор метрик с нескольких Linux-серверов с помощью Prometheus, подключать источник данных к Grafana и создавать дашборд для мониторинга серверов.

## Предварительная информация

- **Proxmox:** `http://proxmox.ggkit.local:8006`.
- **Тип клонирования:** полный клон (Full Clone).
- **Логин Ubuntu:** `user`.
- **Пароль Ubuntu:** `P@ssw0rd`.
- В сети работает DHCP-сервер.
- Grafana уже установлена в специальном шаблоне. Повторно устанавливать её не нужно. Prometheus и Node Exporter необходимо установить самостоятельно.

| Имя ВМ в Proxmox | Имя системы | Шаблон |
|---|---|---|
| `bsi-practicheskaya-rabota-7-monitoring` | `monitoring` | `students-ubuntu26.04-template-grafana` |
| `bsi-practicheskaya-rabota-7-server1` | `server1` | `students-ubuntu26.04-template` |
| `bsi-practicheskaya-rabota-7-server2` | `server2` | `students-ubuntu26.04-template` |

```mermaid
flowchart LR
    subgraph M[ВМ monitoring]
        N0[Node Exporter :9100]
        P[Prometheus :9090]
        G[Grafana :3000]
        N0 -->|Метрики| P
        P -->|Данные| G
    end
    subgraph S1[ВМ server1]
        N1[Node Exporter :9100]
    end
    subgraph S2[ВМ server2]
        N2[Node Exporter :9100]
    end
    N1 -->|Метрики| P
    N2 -->|Метрики| P
```

Стрелки показывают направление передачи данных. Prometheus самостоятельно запрашивает метрики у Node Exporter каждые 15 секунд (модель Pull). Grafana получает данные из Prometheus и отображает их.

## Требования к отчёту

Отчёт оформляется в **LibreOffice Writer**. Имя файла: `PR7-Имя_Фамилия.odt`.

1. Титульный лист: номер и название практической работы, ФИО и группа.
2. Вторая страница: цель работы.
3. Каждое задание — с новой страницы: выполненные действия, команды, читаемые скриншоты результатов и краткие пояснения.
4. Последняя страница: ответы на вопросы для защиты.

> [!DANGER] Куда скинуть отчёт
> ПО ОКОНЧАНИИ СКИНУТЬ В `Сеть для лабораторий/308а/С1.23.41`.

## Критерии оценки

- Подготовлены три ВМ с правильными именами.
- Prometheus собирает метрики Linux со всех трёх ВМ.
- Grafana успешно подключена к Prometheus.
- Создан и сохранён дашборд с тремя панелями.
- Отчёт содержит результаты всех заданий и пояснения.

---

# Задания

## Задание 1. Подготовка виртуальных машин

**Цель:** подготовить три ВМ для мониторинга.

Создайте три полных клона соответствующих шаблонов согласно таблице выше. Запустите ВМ и задайте имена систем.

На ВМ `monitoring`:

```bash
sudo hostnamectl set-hostname monitoring
exec bash
```

На ВМ `server1`:

```bash
sudo hostnamectl set-hostname server1
exec bash
```

На ВМ `server2`:

```bash
sudo hostnamectl set-hostname server2
exec bash
```

На каждой ВМ определите IPv4-адрес:

```bash
ip -c -br a
```

Запишите адреса всех трёх ВМ.

**В отчёт:** скриншот трёх ВМ в Proxmox и таблица с именами систем и IP-адресами.

## Задание 2. Установка и настройка Prometheus

**Цель:** организовать сбор метрик со всех трёх ВМ.

### 2.1. Установка служб

Только на ВМ `monitoring` выполните:

```bash
sudo apt update
sudo apt install -y prometheus prometheus-node-exporter
sudo systemctl enable --now prometheus prometheus-node-exporter
```

На каждой из ВМ `server1` и `server2` выполните:

```bash
sudo apt update
sudo apt install -y prometheus-node-exporter
sudo systemctl enable --now prometheus-node-exporter
```

Node Exporter предоставляет метрики операционной системы через порт `9100`.

### 2.2. Настройка источников метрик

Только на ВМ `monitoring` откройте файл:

```bash
sudo nano /etc/prometheus/prometheus.yml
```

Замените всё содержимое файла следующей конфигурацией:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node"
    static_configs:
      - targets:
          - "localhost:9100"
          - "IP_SERVER1:9100"
          - "IP_SERVER2:9100"
```

Вместо `IP_SERVER1` и `IP_SERVER2` укажите реальные IPv4-адреса ВМ. `localhost:9100` — Node Exporter на ВМ `monitoring`, а `localhost:9090` — сам Prometheus.

> [!IMPORTANT] Отступы в YAML
> В YAML отступы определяют структуру конфигурации. Неправильный отступ может привести к ошибке запуска Prometheus. Используйте только пробелы, не клавишу Tab. В данной конфигурации каждый уровень вложенности оформлен согласно примеру ниже. Считайте пробелы от начала строки, включая отступ перед дефисом списка.

| Строка | Количество пробелов в начале |
|---|---:|
| `global:` и `scrape_configs:` | 0 |
| `scrape_interval:` | 2 |
| `- job_name:` | 2 |
| `static_configs:` | 4 |
| `- targets:` | 6 |
| `- "localhost:9100"` и остальные адреса в многострочном списке | 10 |

В редакторе `nano` вводите отступы клавишей пробела. Если редактор автоматически добавил отступ, учитывайте уже имеющиеся пробелы. Все адреса в многострочном списке должны начинаться на одном уровне. Число 10 обусловлено вложенностью списка под ключом `targets`, который расположен после дефиса.

Сохраните файл: `Ctrl+O`, `Enter`. Закройте редактор: `Ctrl+X`.

Проверьте конфигурацию:

```bash
sudo promtool check config /etc/prometheus/prometheus.yml
```

Если обнаружены ошибки, исправьте их. Только после успешной проверки выполните:

```bash
sudo systemctl restart prometheus
```

### 2.3. Проверка сбора метрик

На рабочем компьютере откройте в браузере:

```text
http://<IP_monitoring>:9090/targets
```

Замените `<IP_monitoring>` на IPv4-адрес ВМ `monitoring`. Подождите до 30 секунд. Все четыре источника должны иметь состояние `UP`: три Node Exporter (группа `node`) и сам Prometheus (группа `prometheus`). Если источник имеет состояние `DOWN`, проверьте его IP-адрес, доступность сети и состояние службы Node Exporter (`systemctl status prometheus-node-exporter`, выход — `q`).

**В отчёт:** содержимое `prometheus.yml` и скриншот страницы Targets со всеми четырьмя источниками в состоянии `UP`.

## Задание 3. Запуск Grafana и подключение Prometheus

**Цель:** подключить Grafana к источнику данных.

На ВМ `monitoring` запустите уже установленную Grafana:

```bash
sudo systemctl enable --now grafana-server
systemctl status grafana-server
```

Служба должна иметь состояние `active (running)`. Для выхода нажмите `q`.

Откройте в браузере:

```text
http://<IP_monitoring>:3000
```

При стандартной первоначальной настройке логин и пароль — `admin` / `admin`. Если Grafana предложит изменить пароль, задайте новый и запомните его. Если данные входа в шаблоне изменены, уточните их у преподавателя.

1. Откройте **Connections → Data sources**.
2. Нажмите **Add new data source** и выберите **Prometheus**.
3. В поле **Prometheus server URL** укажите:

```text
http://localhost:9090
```

Grafana и Prometheus находятся на одной ВМ, поэтому используется `localhost` (адрес самой ВМ с Grafana, а не рабочего компьютера).

4. Нажмите **Save & test**. Должно появиться сообщение об успешном подключении.

**В отчёт:** скриншот успешного подключения источника данных Prometheus.

## Задание 4. Создание дашборда в Grafana

**Цель:** создать три панели для наблюдения за состоянием серверов.

### 4.1. Панель «Доступные источники метрик»

1. Откройте **Dashboards → New → New dashboard**.
2. Нажмите **Add visualization** (или **Add panel**, в зависимости от версии Grafana).
3. Выберите источник данных Prometheus.
4. Переключите редактор запроса в режим **Code** и введите:

```promql
sum(up{job="node"})
```

Метрика `up` равна `1`, если Prometheus успешно получил метрики, и `0`, если не получил. Фильтр `job="node"` выбирает только Node Exporter, а `sum()` складывает значения. При успешном сборе со всех трёх ВМ результат равен `3`.

5. Нажмите **Run queries**.
6. Настройте панель:

| Параметр | Значение |
|---|---|
| Title | Доступные источники метрик |
| Visualization | Stat |
| Query type | Instant |
| Unit | None |

7. Вернитесь к дашборду через **Back to dashboard** или **Apply**.

### 4.2. Панель «Доступная оперативная память»

Добавьте новую панель через **Add → Visualization**, выберите Prometheus и режим **Code**. Введите запрос:

```promql
node_memory_MemAvailable_bytes
```

Метрика показывает объём доступной оперативной памяти в байтах. Grafana может самостоятельно преобразовать байты в удобные единицы измерения.

| Параметр | Значение |
|---|---|
| Title | Доступная оперативная память |
| Visualization | Time series |
| Query type | Range |
| Unit | Bytes (IEC) |
| Legend (Custom) | `{{instance}}` |

Нажмите **Run queries** и вернитесь к дашборду. На графике должны отображаться три ряда данных — по одному для каждой ВМ.

### 4.3. Панель «Свободное место на диске»

Аналогичным способом создайте ещё одну панель с запросом:

```promql
node_filesystem_avail_bytes{mountpoint="/"}
```

Метрика показывает доступное место на файловой системе. Фильтр `mountpoint="/"` выбирает корневую файловую систему.

| Параметр | Значение |
|---|---|
| Title | Свободное место на диске |
| Visualization | Time series |
| Query type | Range |
| Unit | Bytes (IEC) |
| Legend (Custom) | `{{instance}}` |

Нажмите **Run queries** и вернитесь к дашборду.

### 4.4. Сохранение дашборда

1. Выберите период **Last 5 minutes**.
2. Установите автоматическое обновление каждые 15 секунд (если такого интервала нет, выберите 30 секунд).
3. Нажмите **Save dashboard** и задайте название `Мониторинг серверов`.
4. Убедитесь, что на панели Stat отображается число `3`, а на графиках присутствуют данные всех трёх ВМ. Метка `instance` содержит адрес источника; `localhost:9100` соответствует ВМ `monitoring`.

> [!INFO] Частота обновления
> Обновление дашборда не меняет частоту сбора метрик Prometheus. Prometheus продолжает собирать метрики каждые 15 секунд.

**В отчёт:** скриншот сохранённого дашборда со всеми тремя панелями и краткое пояснение каждого запроса PromQL.

---

## Вопросы для защиты

1. Для чего используются Prometheus, Node Exporter и Grafana?
2. Почему Node Exporter необходимо установить на всех трёх ВМ?
3. Что означают порты `3000`, `9090` и `9100`?
4. Почему важно соблюдать отступы в YAML?
5. Чем панель (Panel) отличается от дашборда (Dashboard)?
6. Почему запрос `sum(up{job="node"})` при успешном сборе метрик возвращает число `3`, а не `4`?
