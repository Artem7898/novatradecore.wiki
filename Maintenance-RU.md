# Сопровождение, зависимости и документация

[English](Maintenance-EN) · [Русский](Maintenance-RU) · [Home](Home)

Руководство описывает сопровождение приложения `2.0.0` на [ревизии `5a5662d`](https://github.com/Artem7898/novatradecore/commit/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a), проверенной 2026-12-09. Развёртывание и изменения БД описаны в [эксплуатации](Operations-RU).

## Политика зависимостей

`pyproject.toml` задаёт поддерживаемые диапазоны, `uv.lock` фиксирует версии, источники и хеши. Текущие поддерживаемые серии — Python 3.12 и 3.13, Django 5.2 LTS. Runtime-требования отделены от группы `dev`, устанавливаемой по умолчанию, и необязательной группы `load`. Аудит охватывает все группы и их транзитивные зависимости.

Dependabot еженедельно предлагает обновления uv, Docker и GitHub Actions. Предложение меняет приложение только после review и merge. Автоматические обновления Docker Python ограничены выбранной patch-серией; смена minor/major требует согласованных изменений manifest, Docker и CI. Не создавайте дубликаты PR, уже предложенных Dependabot.

Для отдельного Python-пакета:

```bash
uv lock --upgrade-package PACKAGE_NAME
uv sync --frozen
uv run --frozen ruff check .
uv run --frozen ruff format --check .
uv run --frozen pyright
uv run --frozen pytest --cov --cov-report=term-missing
uv run --frozen python manage.py makemigrations --check --dry-run --settings=config.settings.test
uv export --frozen --all-groups --no-emit-project --format requirements-txt --output-file /tmp/novatrade-audit-requirements.txt
uv run --frozen pip-audit --disable-pip --no-deps --require-hashes -r /tmp/novatrade-audit-requirements.txt
```

Замените `PACKAGE_NAME` именем пакета и изучите весь diff lock-файла. При согласованном major-переходе сначала измените поддерживаемый диапазон. Хеши пакетов вручную не редактируются. Быстрый тестовый режим по умолчанию не заменяет PostgreSQL/Redis CI; см. [разработку](Development-RU).

## Проверка pull requests

1. Проверьте направление из ветки изменения в `master`, release notes, затронутые ограничения и записи lock-файла.
2. Актуализируйте PR от текущего `master`. Разрешайте lock-конфликты средствами uv с сохранением имеющихся исправлений безопасности. В проверенной версии используется `filelock 4.3.3`; не возвращайте уязвимый lock `4.2.6`. Сам номер версии не заменяет актуальный аудит.
3. Получите свежие результаты обеих Python/PostgreSQL jobs, полного аудита зависимостей и сборки контейнера. Убедитесь, что Redis integration действительно выполнялась. Старый зелёный результат не проверяет сегодняшнюю базу advisory и результат интеграции.
4. Проверьте затронутое поведение: formatter/hooks для Ruff, async fixtures для pytest-asyncio, настоящие общие счётчики/readiness для redis-py и coverage artifacts для Actions.
5. Принимайте независимо проверяемые обновления по одному, проверяя CI `master`. Совместимость приложения/данных и окно развёртывания выбираются отдельно; CI не выполняет production release.

Ruff hooks имеют отдельную закреплённую версию в `.pre-commit-config.yaml`; согласовывайте её с проверенной версией Ruff из lock. Версия setup-uv action, его input `with.version` и Docker uv image — разные настройки. В этой ревизии CI устанавливает uv `0.12.23`, Docker использует uv `0.13.12`.

Major redis-py меняет Python-клиент, а не образ Redis-сервера. Major django-stubs требует проверки поддержки Django 5.2 и собственных strict-проверок Pyright. Actions закреплены полными SHA; для self-hosted runners проверяйте требования upstream к runtime и runner.

[Разбор зависимостей от 2026-12-08](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/docs/dependency-management.md) сохраняет результаты прежней проверки. Его таблица PR не является сегодняшним списком открытых предложений; актуальное состояние смотрите в [GitHub pull requests](https://github.com/Artem7898/novatradecore/pulls).

## Ошибки аудита

`security.yml` запускается по понедельникам в 06:17 UTC, то есть в 09:17 по Москве, и поддерживает ручной запуск. Откройте [Scheduled dependency audit](https://github.com/Artem7898/novatradecore/actions/workflows/security.yml), выберите **Run workflow**, нужную ревизию и проверьте завершившуюся job.

Exit code `1` от `pip-audit` со списком уязвимостей означает, что аудит выполнился и обнаружил проблему зависимости. Найдите её путь, выберите совместимую исправленную версию, обновите lock и повторите проверки. Экспорт уже содержит транзитивные пакеты; `--no-deps` отключает повторное разрешение, а не их аудит. Не скрывайте ошибку через игнорирование advisory, `continue-on-error`, `|| true` или исключение групп.

`Startup failure` до выполнения шагов — другая категория. Прочитайте annotation целиком, проверьте состояние GitHub Actions и повторите запуск; общее сообщение об unexpected error не указывает на пакет и не доказывает ошибку YAML. Если повтор дошёл до steps, исследуйте их реальные логи. Сохраните URL запуска, ревизию и текст ошибки без секретов.

## CHANGELOG и выпуски

[CHANGELOG.md](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/CHANGELOG.md) отражает проверенную историю репозитория. Добавляйте завершённые изменения под **Unreleased**; при выпуске укажите фактические версию/дату, несовместимость API, изменения настроек и требования миграции. Датированная maintenance-запись или merge PR сами по себе не создают package release или Git tag. Открытое предложение не записывается как готовая функция.

Для выпуска зафиксируйте точный commit/тег образа, состояние миграций, изменения конфигурации, результаты preflight/backup/restore, CI и smoke-проверок после развёртывания. Credentials не являются release metadata. [Runbook](Operations-RU) определяет роли, остановку writers и ограничения отката.

## Сопровождение двух языков и Wiki

Три слабых места требуют явных мер:

| Слабое место | Мера |
|---|---|
| Английская и русская версии могут расходиться | Проверяйте страницы парами; поля, лимиты, примеры и коды ошибок должны совпадать по смыслу |
| Wiki может пережить версию приложения, которую описывает | Указывайте проверенные SHA/дату и обновляйте Home, обе страницы и ссылки на код при изменении поведения |
| Коммиты Wiki отделены от PR и CI приложения | Проверяйте diff Wiki, ссылки, shell-синтаксис и JSON до push; обычный CI приложения не запускается автоматически от правки только Wiki |

Поведение определяет код. Согласовывайте `docs/`, оба README и Wiki; Wiki служит двуязычной публикацией с навигацией и не заменяет review реализации. Автоматическая синхронизация в workflows приложения не настроена.

Работа с локальной копией Wiki:

```bash
git clone https://github.com/Artem7898/novatradecore.wiki.git
cd novatradecore.wiki
git pull --ff-only
git status --short
# Измените затронутую пару английской/русской страниц и проверьте diff.
git diff --check
git diff
```

Коммитьте только проверенные страницы и отправляйте существующую отслеживаемую ветку Wiki. Если remote изменился, снова выполните pull; не перезаписывайте чужие изменения force-push. Внутренние ссылки Wiki используют slugs, например `API-EN`, а не путь `docs/api.md`. При добавлении темы обновляйте `_Sidebar.md` и Home. При переименовании сохраняйте старые входящие ссылки либо оставляйте страницу-переход.

Перед публикацией проверьте наличие EN/RU-пар, навигацию и якоря, синтаксис примеров, соответствие денежных примеров текущим схемам/расчётам и команд настройкам/Compose, отсутствие реальных секретов. Интеграционные примеры запускаются на выделенном тестовом окружении. Содержимое `.env` в Wiki не включается.

Источники: [manifest](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/pyproject.toml), [Dependabot](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/dependabot.yml), [CI](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/workflows/ci.yml), [security workflow](https://github.com/Artem7898/novatradecore/blob/5a5662d1883f706b734ddc1b87c0a0a6dd88fa8a/.github/workflows/security.yml).
