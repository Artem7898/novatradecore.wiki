# Первый запуск

[English](Getting-Started-EN) · [Русский](Getting-Started-RU) · [Home](Home)

Руководство запускает development-окружение и отправляет первую сделку. Для production используйте [конфигурацию](Configuration-RU) и [эксплуатацию](Operations-RU), включая отдельные роли БД, TLS, резервное копирование и процедуру миграций.

Снимок исходников: [`5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a), документация подготовлена 2026-12-09. Объявленная версия приложения — `2.0.0`.

## Требования

- Git, Docker с Compose v2 и GNU Make.
- Python **3.12 или 3.13**, доступный как `python`, для локальных вспомогательных команд. Проект поддерживает `>=3.12,<3.14`.
- [uv](https://docs.astral.sh/uv/) для native Python-проверок; Docker quickstart устанавливает зависимости приложения внутри образа. CI выбирает uv `0.12.23`, а Docker builder сейчас получает uv из образа `0.13.12`.

Выберите локальное окружение со свободным портом `127.0.0.1:8000` и достаточными ресурсами для Docker, PostgreSQL и Redis. Если managed-окружение резервирует этот порт, перед запуском замените host port Compose и URL запросов на доступный порт.

## Запуск development-стека

```bash
git clone https://github.com/Artem7898/novatradecore.git
cd novatradecore
make init
make up
```

`make init` создаёт независимые случайные секреты в приватной `.env` с правами `0600` и сервисного клиента `local-ingestor`. Секреты не печатаются, существующий файл не перезаписывается. В существующей `.env` уже должны быть корректные настройки; пустые credentials в `.env.example` служат шаблоном, а не готовыми общими паролями.

`make up` поднимает PostgreSQL и Redis, собирает web image, явно выполняет `migrate` и `collectstatic`, затем запускает приложение. Development Compose подключает каталоги исходников `config/` и `trades/` read-only и включает reload Uvicorn. Порты PostgreSQL и Redis доступны только внутри Compose; API привязан к loopback хоста.

```bash
docker compose ps
curl --fail http://127.0.0.1:8000/health/live/
curl --fail http://127.0.0.1:8000/health/ready/
```

Обе успешные проверки возвращают `{"status":"ok"}`. Liveness проверяет процесс приложения; readiness — БД и настроенный кэш. В development используется кэш процесса, хотя стек запускает Redis. Production явно включает общий Redis backend.

## Отправка первой сделки

Этот Bash-пример читает токен `local-ingestor` внутри работающего web-контейнера и записывает его в приватный временный файл заголовка. Credential не попадает в аргументы curl и вывод примера. Выполняйте код из каталога репозитория после `make up`; не включайте shell tracing и не публикуйте временный файл.

```bash
(
  set -eu
  umask 077
  header_file=$(mktemp)
  trap 'rm -f "$header_file"' EXIT
  docker compose exec -T web python - <<'PY' > "$header_file"
import django
django.setup()
from django.conf import settings
print("Authorization: Bearer " + settings.INGEST_API_TOKENS["local-ingestor"])
PY
  curl --fail-with-body --silent --show-error \
    --header @"$header_file" \
    --header 'Content-Type: application/json' \
    --data '{"symbol":"SOL/USDT","side":"BUY","price":"150.250000000","quantity":"10.500000000","exchange_id":"binance","trade_id":"wiki-example-001"}' \
    --write-out '\nHTTP %{http_code}\n' \
    http://127.0.0.1:8000/api/v1/trades/ingest/
)
```

Если существующая конфигурация использует другое имя клиента, выберите его в Python lookup. Для другого deployment безопасно получите предназначенный ему токен и используйте пример с переменной окружения в [API](API-RU).

Первая успешная доставка возвращает `201` и JSON-запись с серверным UUID, временем создания, суммами, `notional`, `quote_currency` и `risk`. Здесь точная стоимость — `1577.625` USDT, риск — ноль; количество завершающих нулей может отличаться между представлениями. Десятичные поля ответа передаются строками.

Повторите пример без изменений: вернётся `200` с той же записью. Сохранение прежнего `(exchange_id, trade_id)` при изменении symbol, side, числовых price или quantity даёт `409`. Новому исходному событию нужен собственный идентификатор источника. Не меняйте идентификатор только ради обхода конфликта.

Все ограничения ввода и ошибки приведены в [API](API-RU). Запрос без корректного Bearer-токена возвращает `401`; исчерпание квоты — `429` с `Retry-After`. Денежные значения должны быть десятичными строками, а не JSON numbers.

## Просмотр сделок в admin

Создайте администратора отдельно:

```bash
docker compose run --rm web python manage.py createsuperuser
```

Откройте `http://127.0.0.1:8000/admin/` и войдите с этой учётной записью Django. Сделки доступны для просмотра, фильтрации и поиска; создание, изменение и удаление через admin запрещены. Сервисный токен не является логином admin.

## Локальные проверки

```bash
uv sync --frozen
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen pyright
uv run --frozen pytest --cov --cov-report=term-missing
uv run --frozen python manage.py makemigrations --check --dry-run --settings=config.settings.test
```

По умолчанию тесты используют изолированную SQLite в памяти и локальный cache; PostgreSQL/Redis integration tests требуют настоящих выделенных сервисов. Сетевые имена development Compose не являются адресами хоста, а порты БД не опубликованы для native pytest. [Руководство разработчика](Development-RU) описывает воспроизведение PostgreSQL/Redis-окружения и обоих интерпретаторов CI.

## Остановка и диагностика

```bash
docker compose logs --tail=100 web
make down
```

`make down` останавливает контейнеры, сохраняя тома БД. Для повторного запуска с существующей `.env` используйте `make up`; повторный `make init` сохраняет файл и сообщает, что он уже существует.

| Симптом | Проверка |
|---|---|
| При старте не хватает пароля | Создайте development `.env` через `make init`, если файла нет; при существующем файле проверьте его настройки |
| Запрос с хоста не подключается | Проверьте `docker compose ps`, логи web и доступность выбранного host port |
| Liveness успешен, readiness нет | Проверьте БД и настроенный кэш из сети приложения |
| Первая сделка получает `401` | Проверьте наличие выбранного настроенного клиента и передачу Bearer-заголовка |
| Сделка получает `422` | Сверьте десятичные строки, регистр symbol/side, идентификаторы и лишние поля с контрактом API |
| После смены пароля в `.env` существующая БД отвергает его | PostgreSQL-роли не переинициализируются вместе с томом; меняйте credentials БД проверенной процедурой |

Не включайте `.env`, credentials и полные дампы окружения в Git, журналы, issues и PR. Для этого quickstart не требуется удалять production-данные или тома. Следующие темы: [возможности](Features-RU), [архитектура](Architecture-RU), [конфигурация](Configuration-RU), [эксплуатация](Operations-RU).

Источники: [Makefile](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/Makefile), [development Compose](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/docker-compose.yml), [генератор окружения](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/scripts/init_env.py), [метаданные проекта](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/pyproject.toml).
