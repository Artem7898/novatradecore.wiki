# NovaTradeCore Wiki

**English / Русский** · Application version / Версия приложения: **2.0.0** · Documentation checked / Документация проверена: **2026-12-09**

NovaTradeCore accepts normalized trade events, validates financial values, persists events idempotently and assigns deterministic risk scores. It uses Django 5.2 LTS, Python 3.12/3.13, PostgreSQL and production Redis admission control. The application version is `2.0.0`; the HTTP route version is `v1`.

NovaTradeCore принимает нормализованные события сделок, проверяет денежные значения, сохраняет события идемпотентно и рассчитывает детерминированную оценку риска. Используются Django 5.2 LTS, Python 3.12/3.13, PostgreSQL и Redis для production-квоты запросов. Версия приложения — `2.0.0`, версия HTTP-маршрута — `v1`.

## Choose a guide / Выберите руководство

| Topic / Тема | English | Русский |
|---|---|---|
| Capabilities, use cases and limits / Возможности, сценарии и ограничения | [Features](Features-EN) | [Возможности](Features-RU) |
| First local run / Первый локальный запуск | [Getting started](Getting-Started-EN) | [Начало работы](Getting-Started-RU) |
| Components, transactions and data / Компоненты, транзакции и данные | [Architecture](Architecture-EN) | [Архитектура](Architecture-RU) |
| Routes, input, responses and retries / Маршруты, запросы, ответы и повторы | [API reference](API-EN) | [Справочник API](API-RU) |
| Settings, credentials and security / Настройки, секреты и защита | [Configuration](Configuration-EN) | [Конфигурация](Configuration-RU) |
| Environment, tests and CI / Окружение, тесты и CI | [Development](Development-EN) | [Разработка](Development-RU) |
| Deployment, migration and diagnostics / Развёртывание, миграции и диагностика | [Operations](Operations-EN) | [Эксплуатация](Operations-RU) |
| Updates, releases and Wiki maintenance / Обновления, выпуски и сопровождение Wiki | [Maintenance](Maintenance-EN) | [Сопровождение](Maintenance-RU) |

## Reading paths / Порядок чтения

- **Evaluate the application:** Features → Architecture → API. Check the three current limitations and the financial meaning of `notional` before integrating.
- **Develop locally:** Getting started → Configuration → Development. Use the frozen dependency environment and distinguish SQLite checks from PostgreSQL/Redis integration tests.
- **Operate a deployment:** Configuration → Operations → Maintenance. Prepare database roles, TLS, backup/restore and a maintenance window before changing an existing database.
- **Оценить приложение:** Возможности → Архитектура → API. До интеграции проверьте три текущих ограничения и финансовый смысл `notional`.
- **Разрабатывать локально:** Начало работы → Конфигурация → Разработка. Используйте зафиксированные зависимости и различайте SQLite-проверки и интеграцию PostgreSQL/Redis.
- **Эксплуатировать сервис:** Конфигурация → Эксплуатация → Сопровождение. До обновления существующей БД подготовьте роли, TLS, backup/restore и окно обслуживания.

## Documentation baseline / Основа документации

The guides describe [source commit `5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a). Code links are pinned to that revision; command examples assume the repository root unless stated otherwise. The deployed commit and current `master` may differ. English and Russian pages describe the same behavior.

Руководства описывают [ревизию `5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a). Ссылки на код закреплены на этой версии; команды выполняются из корня репозитория, если не указано иное. Развёрнутая версия и текущий `master` могут отличаться. Английские и русские страницы описывают одно поведение.

[Repository / Репозиторий](https://github.com/Artem7898/novatradecore) · [English README](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/README.md) · [README на русском](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/README_RU.md) · [Changelog / История изменений](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/CHANGELOG.md)

**License / Лицензия:** Proprietary, all rights reserved / все права защищены. Author / Автор: Artem Alimpiev / Артем Алимпиев, [ORCID](https://orcid.org/0009-0007-6740-7242). Use and redistribution require the rights holder's permission / использование и распространение требуют разрешения правообладателя.
