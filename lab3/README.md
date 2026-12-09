# Лабораторная работа № 3 — Ansible и Caddy

Небольшой проект по автоматизации развёртывания локального веб-сервера Caddy на macOS с помощью Ansible.

## Что сделано

- настроен Ansible Core 2.22.0;
- создан локальный inventory для узла `local_server`;
- проверена связь с узлом модулем `ping`;
- собраны системные факты модулем `setup`;
- написан и запущен playbook `caddy_deploy.yml`;
- создана HTML-страница и конфигурация Caddy;
- проверены страница в браузере и журнал доступа.

## Стек

- macOS
- Homebrew
- Ansible Core 2.22.0
- Caddy 2.11.9
- Python 3.15.2

## Запуск

Перейдите в каталог лабораторной и проверьте доступность локального узла:

```bash
ansible my_servers -m ping -C local
```

Запустите playbook:

```bash
ansible-playbook caddy_deploy.yml
```

После успешного выполнения откройте в браузере:

```text
http://localhost:8080
```

Журнал запросов находится в `logs/access.log`.

## Структура проекта

```text
lab3/
├── ansible.cfg              # настройки Ansible и путь к inventory
├── inventory/
│   └── hosts                # группа my_servers и локальный узел
├── caddy_deploy.yml         # playbook развёртывания Caddy
├── logs/
│   └── access.log           # журнал HTTP-запросов
├── screenshots/             # скриншоты выполнения лабораторной
├── README.md                # краткое описание и запуск проекта
└── REPORT.md                # подробный отчёт по лабораторной
```

## Структура конфигурации Ansible

Файл `ansible.cfg` указывает inventory:

```ini
[defaults]
host_key_checking = false
inventory = inventory/hosts
```

Локальный узел объявлен в `inventory/hosts`:

```ini
[my_servers]
local_server ansible_host=localhost ansible_connection=local
```

## Результат

Playbook завершился без ошибок: `ok=8`, `changed=5`, `unreachable=0`, `failed=0`, `skipped=1`. Главная страница вернула HTTP 200 и отображается в браузере на `localhost:8080`.

## Отчёт

Подробное описание шагов и результатов, включая иллюстрации, находится в [REPORT.md](REPORT.md).
