# Corporate IS — Lab 4

Лабораторная работа №4: **Docker для разработки и git-flow**.

Учебная корпоративная система учёта сотрудников отдела продаж (Django + Django REST Framework + PostgreSQL). Начиная с этой лабораторной Django и PostgreSQL запускаются вместе одной командой `docker compose up`, а разработка ведётся по git-flow с проверкой кода через `ruff` и `pre-commit`.

## Стек

- Python 3.13 в контейнере (`python:3.13-slim`); Python 3.15.2 на хосте — для IDE и pre-commit
- Django 6.1.4, Django REST Framework 3.18.3
- `django-environ` 0.14.0, `django-filter` 26.2, `psycopg2-binary` 2.9.13
- PostgreSQL 16, Docker Compose
- `django-debug-toolbar` 9.0.0 (только dev)
- `ruff` 0.17.1, `pre-commit` 4.7.0

## Что реализовано в лабораторной №4

- `Dockerfile` собирает образ на `python:3.13-slim`: зависимости ставятся отдельным слоем до копирования кода; приложение работает от непривилегированного пользователя `app` (uid 1000).
- `.dockerignore` не пускает в образ `.git`, `venv`, `.env`, `__pycache__`, `media/`, `staticfiles/` и кэш ruff.
- `docker-compose.yml` описывает `db` (Postgres 16 с `healthcheck` по `pg_isready`) и `web` (Django). `web` ждёт `db` со статусом `healthy`; код подключён bind mount-ом `.:/app`; данные БД — в named volume `pgdata`.
- Секреты и параметры БД вынесены в `.env`; в `docker-compose.yml` остались только подстановки `${...}`. Внутри `web` `DATABASE_URL` переопределён на хост `db`.
- Зависимости разделены: `requirements/base.txt` (приложение) и `requirements/dev.txt` (debug toolbar, ruff, pre-commit). Старого `requirements.txt` больше нет.
- `django-debug-toolbar` работает внутри контейнера: `INTERNAL_IPS` в `dev.py` дополняется адресами шлюза docker-сети.
- Настроены `pyproject.toml` (ruff: E, F, I, B, DJ, длина строки 100) и `.pre-commit-config.yaml`; весь код отформатирован.
- Ветка `develop` — ветка по умолчанию; `main` и `develop` защищены: только PR, merge commits, без force push. Работа шла в `feature/docker-dev` и влита в `develop` merge-коммитом.
- Сохранены наработки лабораторных №1–3: модели `Department`/`Employee`, REST API `employees`/`departments`, кастомный `accounts.User` с `phone` и `employee`, `LOGGING`, `select_related('department')` и поле `department_name`.
- Данные и пользователи из лабораторных №1–3 сохранены: 13 сотрудников, 2 отдела, учётные записи `admin` и `manager` (пароли не изменились).

## Структура проекта

```text
corporate-is-lab4/
├── config/
│   ├── settings/
│   │   ├── base.py          # общие настройки, БД из окружения, LOGGING
│   │   ├── dev.py           # DEBUG=True, debug toolbar, INTERNAL_IPS для Docker
│   │   └── prod.py          # продакшен-настройки безопасности
│   ├── asgi.py, wsgi.py, urls.py
│   └── __init__.py
├── accounts/                # кастомный пользователь accounts.User
├── employees/               # сотрудники, отделы, DRF API
├── requirements/
│   ├── base.txt             # Django, DRF, django-environ, psycopg2, django-filter
│   └── dev.txt              # -r base.txt + debug toolbar, ruff, pre-commit
├── Dockerfile
├── .dockerignore
├── docker-compose.yml
├── .env.example             # все переменные окружения, без реальных секретов
├── .gitattributes
├── .gitignore
├── .pre-commit-config.yaml
├── pyproject.toml
├── manage.py
├── README.md
└── venv/                    # локальное окружение хоста, в Git не входит
```

## Быстрый запуск в Docker

Нужен только Git и Docker Desktop / Docker Engine с Docker Compose v2. Python на хосте для запуска сайта не нужен.

```powershell
git clone https://github.com/kullerbiller23/corporate-is-lab4.git
cd corporate-is-lab4
Copy-Item .env.example .env
# заполнить в .env SECRET_KEY и пароли (в Linux/macOS: cp .env.example .env)
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

Сайт и API:

- <http://localhost:8000/admin/> — административная панель;
- <http://localhost:8000/api/employees/> — сотрудники;
- <http://localhost:8000/api/departments/> — отделы;
- <http://localhost:8000/api/> — корень browsable API.

Для существующего volume с данными лаб №1–3 `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` должны совпадать с прежними (`corporate_is`, `corporate_is`, `corporate_is_password`). Postgres читает эти переменные только при первой инициализации пустого volume. В этом проекте данные лабораторий №1–3 уже перенесены в volume `pgdata`, поэтому старые пользователи и записи доступны без повторного `loaddata`.

### Переменные `.env`

| Переменная | Назначение |
|---|---|
| `SECRET_KEY` | секретный ключ Django; должен быть длинной случайной строкой |
| `ALLOWED_HOSTS` | разрешённые хосты для prod-настроек |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | создание/подключение к БД; используются и compose, и Django |
| `POSTGRES_HOST_PORT` | порт Postgres на хосте (по умолчанию 5432); проброшен только на 127.0.0.1 |
| `DATABASE_URL` | подключение с хоста (`...@localhost:5432/...`); внутри контейнера `web` переопределяется на `db:5432` |
| `DB_CONN_MAX_AGE` | время жизни соединения с БД (по умолчанию 60) |
| `LOG_LEVEL` | уровень логгера `employees` (по умолчанию INFO) |
| `CSRF_TRUSTED_ORIGINS` | доверенные origin для CSRF (prod) |

Проверить итоговую конфигурацию compose без запуска:

```powershell
docker compose config
```

В `DATABASE_URL` сервиса `web` должен быть хост `db` (не `localhost`). Если 5432 на хосте занят другим Postgres, поменяйте `POSTGRES_HOST_PORT` в `.env` и порт в хостовом `DATABASE_URL`.

## Повседневная работа в контейнерах

С этого момента Django запускается только в контейнере; Python на хосте нужен только для IDE и git-хуков.

```powershell
docker compose up -d --build             # собрать образ и запустить db + web
docker compose ps                        # db — healthy, web — Up
docker compose logs -f web               # логи Django; Ctrl+C выходит из просмотра, контейнер работает
docker compose exec web python manage.py migrate
docker compose exec web python manage.py makemigrations
docker compose exec web python manage.py shell
docker compose exec web python manage.py test
docker compose exec db psql -U corporate_is -d corporate_is
```

- Исходный код смонтирован в `/app`, поэтому правки в IDE сразу видны в контейнере; runserver сам перезапускается (`.../employees/views.py changed, reloading`).
- После изменения зависимостей в `requirements/` нужно обязательно пересобрать образ: `docker compose up -d --build`. Иначе контейнер может оставаться `Up`, а в логах будет `ModuleNotFoundError: No module named 'django_filters'` — код новый, а библиотеки остались из старого образа.
- Проверить образ вручную и его размер:

```powershell
docker build -t corporate-is:dev --build-arg REQUIREMENTS=requirements/dev.txt .
docker images corporate-is
```

Слои `requirements/` и `pip install` кешируются: при правке `.py` шага до `COPY . .` помечаются `CACHED`.

На Linux пользователь `app` в образе имеет uid 1000. Если ваш uid другой (проверьте командой `id -u`), файлы, созданные контейнером в bind mount (например, новые миграции через `makemigrations`), получат чужого владельца, и в IDE можно столкнуться с `PermissionError`. В этом случае замените `--uid 1000` в `Dockerfile` на свой uid и пересоберите образ. На Windows и macOS Docker сам транслирует права доступа.

### Остановка и данные

| Команда | Что делает |
|---|---|
| `docker compose stop` | останавливает контейнеры, ничего не удаляя |
| `docker compose down` | удаляет контейнеры и сеть; volume `pgdata` остаётся, данные сохраняются |
| `docker compose down -v` | удаляет и volume — **все данные базы теряются** |

`docker compose down -v` в повседневной работе не использовать. `docker system df` показывает занятое место, `docker image prune` удаляет неиспользуемые образы без тегов.

## Git-flow

- `main` — только релизы с тегами версий (пока содержит исходный baseline);
- `develop` — интеграционная ветка, ветка по умолчанию на GitHub;
- `feature/<задача>` — создаётся от `develop` и вливается обратно в `develop` через PR;
- `release/<версия>` и `hotfix/<версия>` появятся в лабораторной №7.

Ветки `main` и `develop` защищены: прямой push запрещён, обязателен Pull Request, включены запрет force push и удаления, разрешён только **Create a merge commit** (squash и rebase отключены). Для одиночной работы число обязательных одобрений — 0, чтобы автор мог сам смержить свой PR. Проверка защиты:

```text
git commit --allow-empty -m "test protection"
git push
remote: error: GH006: Protected branch update failed for refs/heads/develop.
remote: - Changes must be made through a pull request.
```

После проверки тестовый коммит сбрасывается: `git reset --hard origin/develop`.

### Как работали с изменениями lab4

1. `develop` создан от `main` и отправлен на GitHub, затем выбран веткой по умолчанию.
2. От `develop` создана ветка `feature/docker-dev`.
3. В ней добавлены Docker, разделение зависимостей, ruff/pre-commit и обновлён README; форматирование проекта вынесено отдельным коммитом.
4. PR из `feature/docker-dev` в `develop` проверен и смержен через **Create a merge commit**; ветка удалена локально и на GitHub.
5. Локальный `develop` синхронизирован, в `git log --graph` видно ответвление и возврат feature-ветки merge-коммитом.

Squash в git-flow не используется: при слиянии release/hotfix в две ветки (`main` и обратно `develop`) новый squash-коммит не имеет общего предка с исходными коммитами, и следующий merge даёт лишние конфликты. Merge commit сохраняет общую историю.

### Разработка на хосте: ruff и pre-commit

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements/dev.txt
pre-commit install
pre-commit run --all-files
ruff check .
```

- `pyproject.toml` задаёт правила `E`, `F`, `I`, `B`, `DJ`, длину строки 100, исключение миграций; для `config/settings/*.py` отключён только `F405` (переменные приходят через `import *` из `base.py`).
- `.pre-commit-config.yaml` запускает базовые проверки pre-commit-hooks и ruff (`ruff-check --fix`, `ruff-format`). Хуки скачиваются при первом запуске; при их исправлении коммит отменяется, нужно снова `git add .` и повторить `git commit`.
- `.gitattributes` закрепляет LF для `*.sh`, чтобы shell-скрипты не сломались в Linux-контейнере из-за CRLF. Python-файлы нормализуются автоматически.

## Сохранившиеся возможности Django-приложения

- `Department` (`name` уникальное, `description`) и `Employee` (`full_name`, `position`, `hired_at`, обязательный `department` с `on_delete=PROTECT`).
- API на DRF: `EmployeeViewSet` с `select_related('department')`, `EmployeeSerializer` с полем `department_name`; `DepartmentViewSet`; маршруты `employees`, `departments` через `DefaultRouter`.
- Кастомный пользователь `accounts.User(AbstractUser)` с `phone` и `employee` (`OneToOneField`, `related_name='user'`), `AUTH_USER_MODEL='accounts.User'`; пароли и права обрабатываются стандартным `UserAdmin`.
- Переменные окружения читаются через `django-environ`; `dev.py` — для разработки, `prod.py` — для продакшена. `check --deploy --settings=config.settings.prod` проходит без предупреждений.
- `LOGGING`: создание сотрудника — `INFO`, удаление — `WARNING`, уровень `employees` задаётся `LOG_LEVEL`; консольный вывод пригоден для сбора логов контейнеров.
- Debug toolbar подключён только в dev; `INTERNAL_IPS` включает `127.0.0.1` и адрес шлюза docker-сети, поэтому панель видна при открытии сайта с хоста.

## Контрольные вопросы лабораторной №4 — краткие ответы

1. **Почему `COPY requirements/` и `pip install` до `COPY . .`?** Эти слои зависят только от файлов зависимостей и кешируются; при каждой правке кода пересобирается быстрый слой `COPY . .`. В обратном порядке `COPY . .` инвалидирует кеш и `pip install` выполняется заново при любом изменении кода.
2. **Почему в контейнере `db`, а не `localhost`, и зачем `ports`?** У каждого контейнера своя сеть и свой `localhost`; в общей сети Compose имя сервиса `db` разрешается в адрес контейнера БД. `ports` публикует порт на хосте для подключения инструментами с компьютера (DBeaver, psql, `manage.py` на хосте).
3. **`depends_on: [db]` и `condition: service_healthy`?** Первое гарантирует только старт контейнера `db`, не готовность Postgres принимать подключения. Второе ждёт успешного `healthcheck` (`pg_isready`), поэтому Django не упадёт с `connection refused`.
4. **Bind mount и named volume?** Bind mount — папка хоста, смонтированная в контейнер (код: правки в IDE сразу видны, не нужно пересобирать образ). Named volume управляется Docker и живёт отдельно от контейнера (данные PostgreSQL должны переживать пересоздание контейнера).
5. **`docker compose down` и `down -v`?** `down` удаляет контейнеры и сеть, но сохраняет named volume `pgdata` с данными. `down -v` удаляет и volume — база, сотрудники и пользователи будут потеряны.
6. **Зачем `.dockerignore` для `.env`, если он в `.gitignore`?** `.gitignore` не пускает файл в Git, но `.env` остаётся на диске. Без `.dockerignore` инструкция `COPY . .` отправит его в контекст сборки и образ; образ можно опубликовать, и секреты утекут. В образ попадают только имена из `.env.example`.
7. **`release/*` и `hotfix/*`, почему не squash?** `release/*` создаётся от `develop`, вливается в `main` и обратно в `develop`; `hotfix/*` создаётся от `main` и вливается в `main` и `develop`. Squash создаёт новый коммит без общей истории с другой веткой, поэтому обратное слияние даёт конфликты; merge commit сохраняет ancestry.
8. **SemVer:** а) исправление опечатки в письме — `PATCH`; б) добавление нового поля в API — `MINOR` (обратно совместимо); в) переименование поля API — `MAJOR` (ломает существующих клиентов).
