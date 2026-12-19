# Corporate IS — Lab 5

Лабораторная работа №5: **Интернет-магазин на Django — каталог, поиск средствами PostgreSQL, отзывы, API каталога**.

В проект лабораторных №1–4 добавлен магазин: дерево категорий, товары с фото и скидками, полнотекстовый поиск с русской морфологией и подсказками при опечатках, фильтры и сортировка, отзывы с рейтингом, регистрация покупателей и REST API каталога.

## Стек

- Python 3.13 в контейнере (`python:3.13-slim`); Python 3.15.2 на хосте — для IDE и pre-commit
- Django 6.1.4, Django REST Framework 3.18.3
- PostgreSQL 16 с `pg_trgm`, Docker Compose
- `django-environ` 0.14.0, `django-filter` 26.2, `psycopg2-binary` 2.9.13, `Pillow` 13.0.0
- `django-debug-toolbar` 9.0.0 (только dev)
- `ruff` 0.17.1, `pre-commit` 4.7.0

## Что реализовано в лабораторной №5

- Приложение `catalog` с моделями `Category` (дерево через `parent`), `Product`, `Review`.
- `Product.search_vector` — `GeneratedField` типа `SearchVectorField` с русским словарём (`config="russian"`), весами A для названия и B для описания; PostgreSQL сам пересчитывает колонку.
- Индексы `GinIndex`: `product_search_idx` по `search_vector` и `product_name_trgm_idx` по `name` с `gin_trgm_ops`.
- Ограничения БД: `price > 0`, `old_price > price` (или `NULL`), рейтинг 1–5, один отзыв одного автора на товар.
- Расширение `pg_trgm` через миграцию `0001_postgres_extensions` с `TrigramExtension()`; она стоит раньше `0002_initial`.
- `ProductQuerySet`: `active()`, `with_rating()` (рейтинг только по опубликованным отзывам), `search()` (websearch, `SearchRank`) и `similar_to()` (`TrigramWordSimilarity`) для подсказок при опечатках.
- Admin: `prepopulated_fields` для slug, `list_editable` цены/остатка/видимости, `list_select_related`, `autocomplete_fields` категории, превью фото и действия модерации отзывов «Опубликовать выбранные» / «Скрыть выбранные».
- Команда `seed_catalog [--images]`: 10 категорий, 30 товаров, картинки в `media/products/<год>/<месяц>/`; повторный запуск дублей не создаёт.
- Витрина `/`: меню категорий, карточки со скидками, фильтры `q`, `category`, `price_min`, `price_max`, `in_stock`, `on_sale`, `ordering`, пагинация по 12 с сохранением параметров, страница товара `/product/<slug>/`.
- Поиск: русская морфология (`ноутбуки` → «Ноутбук Lenovo»), websearch-синтаксис (кавычки, минус), при опечатке (`наушнеки`) — подсказка «Возможно, вы искали…» и все 4 модели наушников.
- Регистрация покупателя на `/accounts/signup/`, вход `/accounts/login/`, выход только POST через `LogoutView`; после регистрации пользователь сразу авторизован. Покупатель — обычный `accounts.User` без `is_staff` и без карточки сотрудника.
- Отзыв может оставить только вошедший пользователь, по одному на товар; рейтинг карточки считается только по опубликованным отзывам.
- REST API: `/api/catalog/categories/` (без пагинации), `/api/catalog/products/` (фильтры `ProductFilter`, пагинация по 20), `/api/catalog/products/<slug>/reviews/` (GET всем, POST только авторизованным).
- Глобальная пагинация DRF (`PageNumberPagination`, `PAGE_SIZE=20`): `/api/employees/` теперь возвращает `{"count", "next", "previous", "results"}`, а не голый список.
- 12 тестов каталога в `catalog/tests/test_catalog.py`, включая `assertNumQueries(4)` для страницы каталога.
- `media/` и `staticfiles/` добавлены в `.gitignore`.

## Структура проекта

```text
corporate-is-lab5/
├── config/
│   ├── settings/{base,dev,prod}.py
│   ├── urls.py              # admin, employees API, catalog API, accounts, витрина, media, toolbar
│   └── asgi.py, wsgi.py
├── accounts/                # кастомный User, регистрация покупателя (forms.py, views.py, urls.py)
├── employees/               # сотрудники, отделы, API
├── catalog/
│   ├── migrations/
│   │   ├── 0001_postgres_extensions.py   # TrigramExtension()
│   │   └── 0002_initial.py               # Category, Product, Review, индексы, ограничения
│   ├── management/commands/seed_catalog.py
│   ├── templates/catalog/   # product_list.html, product_detail.html, _product_card.html
│   ├── tests/test_catalog.py
│   ├── admin.py
│   ├── api.py               # CategoryViewSet, ProductViewSet, Reviews action, router
│   ├── context_processors.py
│   ├── filters.py           # ProductFilter для HTML и API
│   ├── forms.py             # ReviewForm
│   ├── models.py            # Category, ProductQuerySet, Product, Review
│   ├── serializers.py
│   ├── urls.py
│   └── views.py
├── templates/               # base.html, includes/pagination.html, registration/{login,signup}.html
├── requirements/{base,dev}.txt
├── Dockerfile, docker-compose.yml, .dockerignore, .env.example
├── .pre-commit-config.yaml, pyproject.toml, .gitattributes
└── README.md
```

## Запуск в Docker

Нужны Git и Docker Desktop / Docker Engine с Docker Compose v2.

```powershell
git clone https://github.com/kullerbiller23/corporate-is-lab5.git
cd corporate-is-lab5
Copy-Item .env.example .env
# заполнить SECRET_KEY и пароли; в Linux/macOS: cp .env.example .env
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
docker compose exec web python manage.py seed_catalog --images
```

После изменения зависимостей `requirements/*.txt` образ обязательно пересобирается: `docker compose up -d --build`.

Основные адреса:

- <http://localhost:8000/> — витрина магазина;
- <http://localhost:8000/product/nb-001/> — карточка товара;
- <http://localhost:8000/admin/> — admin panel;
- <http://localhost:8000/api/catalog/products/> — API товаров;
- <http://localhost:8000/api/catalog/categories/> — API категорий;
- <http://localhost:8000/api/catalog/products/nb-001/reviews/> — отзывы товара;
- <http://localhost:8000/api/employees/> — API сотрудников (теперь постраничное).

Данные и пользователи лабораторных №1–4 сохранены: 13 сотрудников, 2 отдела, учётные записи `admin`, `manager`. В локальной базе после seed — 10 категорий, 30 товаров и 30 изображений.

Для существующего volume с данными lab4 значения `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` в `.env` должны совпадать с прежними (`corporate_is`, `corporate_is`, `corporate_is_password`). Postgres читает их только при первоначальной инициализации пустого volume.

## Основные команды

```powershell
docker compose ps
docker compose logs -f web
docker compose exec web python manage.py check
docker compose exec web python manage.py migrate
docker compose exec web python manage.py makemigrations catalog
docker compose exec web python manage.py shell
docker compose exec web python manage.py test catalog
docker compose exec web python manage.py seed_catalog --images
docker compose exec db psql -U corporate_is -d corporate_is
docker compose exec db psql -U corporate_is -d corporate_is -c "\dx"
docker compose exec db psql -U corporate_is -d corporate_is -c "\d catalog_product"
```

Код смонтирован в контейнер (`.:/app`), runserver перезапускается после правок. После изменения пакетов в `requirements/base.txt` или `requirements/dev.txt`: `docker compose up -d --build`.

`docker compose down` сохраняет volume с БД, `docker compose down -v` удаляет базу и файлы-тома (не использовать в повседневной работе).

## Модели и поиск

- `Category`: `name`, уникальный `slug`, `parent` (`ForeignKey("self")`, `PROTECT`, `related_name="children"`), `description`; `get_absolute_url()` ведёт на `/?category=<slug>`, `get_descendant_ids()` возвращает id категории и всех подкатегорий.
- `Product`: `category` (`PROTECT`), `name`, `slug`, уникальный `sku`, `description`, `DecimalField` `price` и `old_price`, `PositiveIntegerField` `stock`, `is_active`, `image` (`upload_to="products/%Y/%m/"`), `created_at`, `updated_at`, `search_vector` (`GeneratedField`, `db_persist=True`), свойства `in_stock` и `discount_percent`.
- `Review`: `product` (`CASCADE`), `author` (`settings.AUTH_USER_MODEL`), `rating` 1–5, `text`, `is_published`, `created_at`; `UniqueConstraint(fields=["product","author"], name="one_review_per_author")`.
- `Product.objects.active().with_rating().search("ноутбук")`: `Avg`/`Count` с `filter=Q(reviews__is_published=True)` и `SearchQuery(..., config="russian", search_type="websearch")` + `SearchRank`.
- Поиск с опечатками: `Product.objects.active().similar_to("наушнеки")` использует `TrigramWordSimilarity(text, "name")` с порогом 0.4.
- После `annotate(Avg(...))` нужен явный `.order_by("-created_at")`: `Meta.ordering` не применяется к запросам с `GROUP BY`; без него пагинатор выдаёт `UnorderedObjectListWarning`.

## Проверка витрины, API и рейтинга

Выполнено на реальном HTTP:

| Проверка | Результат |
|---|---|
| Главная `/` | 200, 12 карточек на странице, всего 30 товаров, 3 страницы |
| `?q=ноутбуки` | 5 товаров |
| `?q=пылесосы робот` | 2 товара |
| `?q="чистый код"` | 1 товар |
| `?q=наушники -проводные` | 3 товара |
| `?q=наушнеки` | «Возможно, вы искали…» и все 4 модели наушников |
| `?category=electronics` | 14 товаров (включая подкатегории) |
| `?category=electronics&in_stock=true&ordering=-price` | 12 товаров, первый — MacBook Air 13 |
| `/product/nb-001/` | 200, хлебные крошки «Каталог / Электроника / Ноутбуки» |
| ссылки пагинации с фильтрами | сохраняют `category`, `ordering`, `price_min`, `page` |
| `GET /api/catalog/categories/` | 10 категорий (без пагинации) |
| `GET /api/catalog/products/?category=kettles&price_max=3000&ordering=price` | 2 товара: KT-002, KT-001 |
| `GET /api/catalog/products/?q=чайник` | 4 товара |
| `GET /api/catalog/products/nb-001/reviews/` | 200, список отзывов |
| `POST .../nb-002/reviews/` без входа | 403 `Учетные данные не были предоставлены.` |
| `GET /api/employees/` | объект с `count=13`, `next`, `previous`, `results` |
| регистрация на `/accounts/signup/` | покупатель создан, сразу авторизован, `is_staff=False`, `employee=None` |
| отзыв вошедшего покупателя | появился на странице, рейтинг 5.0, `reviews_count=1` |
| повторный отзыв через HTML | сообщение «Вы уже оставили отзыв», в БД остался один отзыв |
| скрытие отзыва в admin действием «Скрыть выбранные отзывы» | `rating=None`, `reviews_count=0`, отзыв исчез с витрины |
| `GET /accounts/logout/` и `POST /accounts/logout/` | 405 и 302 соответственно |

Временный покупатель для проверки: `buyer_lab5`; его отзыв на NB-001 после проверки скрыт модератором. Пароли локальных учётных записей в репозитории не хранятся.

### Тесты

```powershell
docker compose exec web python manage.py test catalog
```

Результат: **Ran 12 tests ... OK**. Покрыты русская морфология и подсказки, включение подкатегорий, скрытие неактивных товаров, фильтры, рейтинг только по опубликованным отзывам, запрет анонимного отзыва и второго отзыва, `CheckConstraint` старой цены, пагинация/фильтрация API и необходимость входа для POST отзыва через API.

- `assertNumQueries(4)` — страница каталога выполняет 4 SQL-запроса: COUNT для пагинации, корневые категории меню, подкатегории (`prefetch_related`), товары страницы с `select_related("category")`.
- Проверка чувствительности теста: при временном удалении `.select_related("category")` и выводе `product.category.name` в карточке тест падал: **16 запросов вместо 4**. После восстановления — снова OK.
- При временном удалении `.order_by("-created_at")` тесты выводили `UnorderedObjectListWarning: Pagination may yield inconsistent results with an unordered object_list`. После восстановления — OK.

## Git-flow

- `main` и `develop` защищены: только Pull Request, обязательные approvals — 0 (одиночная работа), запрещены force push и удаление, разрешён только merge commit; `develop` — ветка по умолчанию.
- Работа выполнена в `feature/catalog`, созданной от `develop`; PR влит в `develop` через **Create a merge commit**, ветка удалена локально и на GitHub. `main` не изменялся.
- Исходная точка: `develop` лабораторной №4 с Docker-окружением, `ruff` и `pre-commit`; при коммите запускаются хуки `trailing-whitespace`, `end-of-file-fixer`, `check-yaml`, `check-added-large-files`, `detect-private-key`, `ruff-check --fix`, `ruff-format`.

## Контрольные вопросы лабораторной №5 — краткие ответы

1. **Почему `name__icontains="ноутбуки"` не находит «Ноутбук Lenovo»?** `icontains` ищет подстроку; в «Ноутбук Lenovo» нет последовательности «ноутбуки». Полнотекстовый поиск разбирает текст и запрос на лексемы: словарь `russian` приводит «ноутбуки» и «Ноутбук» к основе `ноутбук`, поэтому они совпадают.
2. **Зачем хранимый `search_vector`?** Индекс GIN строится по хранимой колонке; анализировать текст при каждом запросе дорого. `GeneratedField` вычисляет значение силами PostgreSQL при любом INSERT/UPDATE (даже из psql), его нельзя забыть обновить, в отличие от `save()`/сигнала, и он не требует дублирования логики в приложении.
3. **`TrigramWordSimilarity` и `TrigramSimilarity`.** Первая ищет самое похожее слово строки на запрос, вторая сравнивает запрос со всей строкой. В длинном названии товара с брендом и моделью общих триграмм со всей строкой мало; сравнение по словам даёт лучшие подсказки для «наушнеки» → «наушники».
4. **Почему `TrigramExtension()` первой миграцией?** Индекс с opclass `gin_trgm_ops` можно создать только после `CREATE EXTENSION pg_trgm`, поэтому миграция расширения должна идти до миграции индекса. Если у пользователя приложения нет прав `CREATE EXTENSION`, администратор БД (DBA) заранее устанавливает расширение; `CREATE EXTENSION IF NOT EXISTS` в миграции тогда просто ничего не сделает, либо миграцию расширения исключают из обязанностей приложения.
5. **Почему нужен явный `order_by()` после `annotate(Avg(...))`?** Аннотация агрегата делает `GROUP BY`, и `Meta.ordering` перестаёт применяться. Без порядка база вправе вернуть строки по-разному на разных страницах; покупатель может увидеть товар дважды или пропустить товар при листании.
6. **Почему `CheckConstraint`, а не только форма?** Правило «старая цена больше текущей» — инвариант данных: admin, API, импорт и psql идут мимо формы. Ограничение БД действует для всех. Форму/`clean()` стоит добавлять дополнительно для понятного сообщения пользователю, но последняя линия защиты — БД.
7. **Какие 4 SQL-запроса?** 1) `COUNT(*)` для пагинатора; 2) корневые категории меню; 3) подкатегории (`prefetch_related("children")`); 4) товары страницы с `select_related("category")` и аннотациями рейтинга. Если вывести `product.category.parent.name`, родитель не загружен текущим `select_related` → добавится запрос на каждого товара (N+1). Исправление: `select_related("category__parent")` в `ProductListView.get_queryset()` (или отдельный JOIN/подгрузка).
8. **Что изменилось в `/api/employees/`?** Из‑за глобального `PageNumberPagination` ответ стал объектом `{"count", "next", "previous", "results"}` вместо массива. Это ломающее изменение контракта для существующих клиентов/интеграций: им нужен новый код разбора, версия API/координация и релиз по SemVer (MAJOR).
