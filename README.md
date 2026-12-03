# Ansible Monitoring Stack

Автоматизированное развёртывание стека мониторинга: **Prometheus** + **Grafana** + **node_exporter**.

## Структура проекта

```
ansible/
├── ansible.cfg                    # Конфигурация Ansible
├── inventory/
│   ├── hosts.yml                  # Инвентарь: группы хостов
│   ├── group_vars/
│   │   ├── all.yml                # Общие переменные (версии, порты, пути)
│   │   └── vault.yml              # Зашифрованные секреты (Ansible Vault), не в репозитории
│   └── host_vars/
│       ├── deploy.yml             # Адрес хоста deploy, не в репозитории
│       ├── worker-1.yml           # Адрес хоста worker-1, не в репозитории
│       └── worker-2.yml           # Адрес хоста worker-2, не в репозитории
├── playbooks/
│   └── site.yml                   # Главный playbook
└── roles/
    ├── common/                    # Базовая настройка серверов
    │   ├── defaults/main.yml
    │   └── tasks/main.yml
    ├── node_exporter/             # Установка node_exporter
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   ├── templates/
    │   │   └── node_exporter.service.j2
    │   └── handlers/main.yml
    ├── prometheus/                # Установка Prometheus
    │   ├── defaults/main.yml
    │   ├── tasks/main.yml
    │   ├── templates/
    │   │   ├── prometheus.yml.j2
    │   │   └── prometheus.service.j2
    │   └── handlers/main.yml
    └── grafana/                   # Установка Grafana
        ├── defaults/main.yml
        ├── tasks/main.yml
        ├── templates/
        │   ├── datasource.yml.j2
        │   └── dashboard-provider.yml.j2
        ├── files/
        │   └── node-exporter.json # Dashboard JSON
        └── handlers/main.yml
```

## Требования

- Ansible 2.9+
- Python 3.8+
- Целевые хосты: Ubuntu 20.04/22.04
- SSH-доступ ко всем хостам

## Быстрый старт

### 1. Настройка инвентаря

Файлы `inventory/host_vars/*.yml` не входят в репозиторий (они в `.gitignore`), создайте по одному на каждый хост из `inventory/hosts.yml`:

```yaml
# inventory/host_vars/deploy.yml
ansible_host: 10.0.0.10
```

Такие же файлы нужны для `worker-1` и `worker-2`: по этим адресам Prometheus собирает метрики `node_exporter`, а Grafana подключается к `deploy`.

### 2. Настройка секретов

Создайте и зашифруйте файл с секретами:

```bash
ansible-vault create inventory/group_vars/vault.yml
```

Добавьте переменные:
```yaml
vault_grafana_password: <ваш_пароль>
```

### 3. Проверка подключения

```bash
ansible -m ping all --ask-vault-pass
```

### 4. Запуск playbook

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

Время выполнения: 3–5 минут.

## Проверка

### node_exporter

```bash
curl -s http://<host_ip>:9100/metrics | head
```

### Prometheus

Откройте в браузере: `http://<prometheus_host>:9090/targets`

Статус всех таргетов должен быть **UP**.

### Grafana

Откройте в браузере: `http://<grafana_host>:3000`

- Логин: `admin`
- Пароль: значение `vault_grafana_password` из `vault.yml`

Дашборд **Node Exporter Full** доступен автоматически.

## Конфигурация

### Переменные

| Переменная | Значение по умолчанию | Описание |
|------------|----------------------|----------|
| `node_exporter_version` | `1.8.2` | Версия node_exporter |
| `prometheus_version` | `2.54.1` | Версия Prometheus |
| `grafana_version` | `13.1.0` | Версия Grafana |
| `node_exporter_port` | `9100` | Порт node_exporter |
| `prometheus_port` | `9090` | Порт Prometheus |
| `grafana_port` | `3000` | Порт Grafana |
| `prometheus_scrape_interval` | `15s` | Интервал сбора метрик |

Переменные можно переопределить в `inventory/group_vars/all.yml`.

### Роли

| Роль | Описание |
|------|----------|
| `common` | Базовая настройка: обновление пакетов, установка утилит, настройка timezone |
| `node_exporter` | Установка и настройка node_exporter на всех monitored-хостах |
| `prometheus` | Установка Prometheus, конфигурация scrape-таргетов |
| `grafana` | Установка Grafana, provisioning datasource и dashboard |

