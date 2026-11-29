# HR Lakehouse: PostgreSQL, Trino, Iceberg, MinIO, Nessie и dbt

Упрощённая реализация HR Lakehouse, демонстрирующая подход к построению корпоративной платформы данных. Исходные данные находятся в PostgreSQL, Trino используется для чтения источников и выполнения SQL-преобразований, Apache Iceberg обеспечивает хранение таблиц слоёв Bronze/Silver/Gold в MinIO, Nessie выступает каталогом Iceberg, а dbt управляет SQL-моделями и тестами качества данных.

## Состав проекта

| Технология | Назначение |
|---|---|
| PostgreSQL 17 | Исходные HR-таблицы и БД метаданных Nessie |
| Trino 484 | SQL-движок и доступ к PostgreSQL/Iceberg |
| Apache Iceberg | Формат таблиц Lakehouse, snapshots и metadata |
| MinIO | S3-хранилище файлов Iceberg |
| Project Nessie 0.109.0 | Каталог Iceberg |
| dbt Core + dbt-trino | SQL-трансформации и проверки качества |
| Docker Compose | Локальная инфраструктура |

## Архитектура

```text
                PostgreSQL
 (employees, departments, employee_events)
                     |
                     v
                   Trino
                     |
             Trino SQL ingestion
                     |
                     v
              Bronze (3 tables)
                     |
                     v
               dbt: Silver (3)
                     |
                     v
                dbt: Gold (3)
                     |
                     v
           Iceberg tables in MinIO
                     |
              Nessie Catalog
```

Все три слоя — таблицы Apache Iceberg. Bronze сохраняет исходные данные, Silver очищает и стандартизирует их, Gold содержит бизнес-витрины.

### Project Nessie

**Project Nessie** — каталог (Catalog) для Apache Iceberg, который управляет состоянием таблиц и версиями метаданных Lakehouse.

В проекте Nessie используется в качестве каталога Iceberg и хранит своё внутреннее состояние в отдельной базе PostgreSQL `nessie`.

Основные задачи Nessie:

- **Catalog management** — регистрация и управление Iceberg-таблицами.
- **Versioning** — управление версиями состояния каталога с помощью коммитов.
- **Branching** — создание отдельных веток для изолированной разработки и изменений.

Nessie использует PostgreSQL для хранения собственного состояния, но не хранит в нём файлы данных Iceberg. Файлы таблиц и их метаданные размещаются в MinIO (S3).

В проекте Nessie работает совместно с Trino через Iceberg Catalog.

#### Просмотр Nessie в DBeaver

Nessie хранит своё внутреннее состояние в отдельной базе данных PostgreSQL с именем `nessie`.

Чтобы увидеть её в DBeaver:

1. Открыть существующее подключение PostgreSQL.
2. Нажать правой кнопкой мыши на подключение и выбрать **Edit Connection**.
3. Включить опцию **Show all databases**.
4. Сохранить настройки и обновить подключение клавишей `F5`.
5. В боковой панели открыть базу данных `nessie`.

Внутри находятся служебные таблицы, используемые Nessie для хранения своего состояния. Это не Iceberg-таблицы с HR-данными.

**Важно:** `nessie` — это база PostgreSQL для внутреннего хранения состояния Nessie, а не отдельный сервер или самостоятельное подключение PostgreSQL.

## Структура

```text
trino-iceberg-lab/
├── docker-compose.yml
├── .env.example
├── requirements.txt
├── README.md
├── docker/
│   ├── postgres/init/       # создание БД и тестовых HR-данных
│   └── trino/               # конфигурация Trino и catalogs
│
├── ingestion/
│   └── bronze/
│       ├── 01_create_bronze.sql
│       ├── 02_load_departments.sql
│       ├── 03_load_employees.sql
│       └── 04_load_employee_events.sql
│
└── dbt/
    ├── dbt_project.yml
    ├── profiles.yml         # профиль хранится рядом с dbt_project.yml
    ├── macros/
    ├── models/
    │   ├── silver/          # 3 модели
    │   ├── gold/            # 3 витрины
    │   ├── sources.yml
    │   └── schema.yml       # Это декларативные тесты, которые описываются непосредственно для моделей и колонок.
    └── tests/               # Это тесты, для которых мы самостоятельно пишем SQL-запросы.
```

## Требования

- Docker Desktop и Docker Compose v2
- Python 3.11+
- PowerShell (команды ниже подходят для Windows)

## Запуск

### 1. Настроить переменные окружения

В корне проекта скопировать `.env.example` в `.env` и при необходимости изменить пароли:

```powershell
Copy-Item .env.example .env
```

Этот пункт можно пропутить

### 2. Запустить инфраструктуру

Из корня проекта:

```powershell
docker compose up -d
```

Проверить контейнеры:

```powershell
docker compose ps
```

После запуска инфраструктуры нужно один раз создать bucket `warehouse` в MinIO:

1. Открыть `http://localhost:9001`.
2. Войти: логин `minioadmin`, пароль `change_me` (если не менял `.env`).
3. Открыть **Buckets** → **Create Bucket**.
4. Указать имя `warehouse` и создать bucket.

Trino уже будет запущен; 

Подключится к Trino через дибивер:

```
Host: localhost
Port: 8080
Username: admin
Password: пусто
```

Подключится к Postgre через дибивер:

```
Host: localhost
Port: 5433
Database: hr_source
Username: lab
Password: change_me
```

Адреса сервисов:

| Сервис | Адрес |
|---|---|
| PostgreSQL | `localhost:5433` |
| Trino | `http://localhost:8080` |
| MinIO Console | `http://localhost:9001` |
| Nessie API | `http://localhost:19120` |

PostgreSQL при первом запуске автоматически создаёт базу `hr_source`, три исходные таблицы и тестовые данные. Повторный запуск контейнеров не перезатирает существующий volume.

После создания bucket и подключений можно переходить к настройке dbt.

### 3. Создаём SQL-загрузку из источника в Bronze слой S3

На этом этапе переносим исходные данные из PostgreSQL в Bronze-слой, который хранится в MinIO (S3) в формате Apache Iceberg.

Для загрузки используем SQL-скрипты Trino. dbt на этом этапе не используется.

Загрузка выполняется вручную через подключение к Trino в DBeaver.

В папке ingestion/bronze находятся следующие скрипты:

```
ingestion/
└── bronze/
    ├── 01_create_bronze.sql # Создание схемы и Iceberg-таблиц Bronze
    ├── 02_load_departments.sql # Загрузка подразделений из PostgreSQL
    ├── 03_load_employees.sql # Загрузка сотрудников из PostgreSQL
    └── 04_load_employee_events.sql # Загрузка кадровых событий из PostgreSQL
```

После выполнения скриптов данные будут доступны в каталоге iceberg, схеме bronze:

```
iceberg.bronze.departments
iceberg.bronze.employees
iceberg.bronze.employee_events
```

Выполняем проверку, что таблицы создались и наполнились

```sql
select *
from iceberg.bronze.departments

select *
from iceberg.bronze.employees

select *
from iceberg.bronze.employee_events
```

На данном этапе данные переносятся в Bronze без бизнес-трансформаций. Очистка, нормализация и дальнейшая обработка выполняются в dbt на следующих этапах.

### 4. Установить dbt

Из корня проекта:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Добавить исполняемые файлы виртуального окружения в PATH текущего окна PowerShell и указать dbt, где лежит профиль:

```powershell
$env:Path = "$PWD\.venv\Scripts;$env:Path"
$env:DBT_PROFILES_DIR = (Resolve-Path .\dbt).Path
```

Перейти в каталог dbt:

```powershell
Set-Location .\dbt
```

Проверить подключение и выполнить модели:

Проверка подключения:

```powershell
dbt debug
```

Проверяем Bronze (источники):

```powershell
dbt test --select source:bronze
```

Убеждаемся, что в Bronze нет дублей и NULL в проверяемых ключах.

Собираем Silver и Gold:

```powershell
dbt run
dbt test
```

`profiles.yml` находится в каталоге `dbt/` рядом с `dbt_project.yml`. Поэтому отдельный глобальный `~/.dbt/profiles.yml` не требуется.


## Модели dbt

| Слой | Модель | Назначение |
|---|---|---|
| Silver | `slv_departments`| Очистка и нормализация подразделений | 
| Silver | `slv_employees` | Очистка и нормализация сотрудников |
| Silver | `slv_employee_events` | Нормализация кадровых событий |
| Gold | `dm_employee_headcount` | Текущая численность по подразделениям |
| Gold | `dm_employee_movements` | Витрина кадровых событий |
| Gold | `dm_employee_turnover` | Упрощённый показатель текучести по подразделениям |

## Полезные команды

Команды выполняются из каталога `dbt/` в том же окне PowerShell, где настроены `Path` и `DBT_PROFILES_DIR`:

```powershell
dbt run --select silver
dbt run --select gold
dbt test
```

Остановить инфраструктуру (данные сохранятся в Docker volumes):

```powershell
docker compose stop
```

Остановить и удалить контейнеры, сохранив volumes:

```powershell
docker compose down
```

Полностью удалить контейнеры вместе с данными лабораторного проекта:

```powershell
docker compose down -v
```

Последняя команда удаляет PostgreSQL и MinIO volumes.


## Дополнение 1. Проверки качества данных в dbt

В dbt проверки качества данных можно определять как для источников (`Sources`), так и для моделей (`Models`).

Для этого в проекте используются два YAML-файла: `sources.yml` и `schema.yml`.

### `sources.yml` — описание источников данных

Основное назначение `sources.yml` — объявление источников данных, с которыми работает dbt.

В этом файле указываются:
- логическое имя источника;
- каталог (`database`) и схема (`schema`);
- таблицы, которые dbt использует в качестве источников;
- описание колонок и, при необходимости, проверки качества данных.

В нашем проекте через `sources.yml` объявлены таблицы Bronze, расположенные в Iceberg:

```yaml
version: 2

sources:
  - name: bronze
    database: iceberg
    schema: bronze
    tables:
      - name: employees
        columns:
          - name: employee_id
            data_tests:
              - unique
              - not_null
```

Здесь:
- `name: bronze` — логическое имя источника в dbt;
- `database: iceberg` — каталог Trino;
- `schema: bronze` — схема, в которой находятся таблицы;
- `tables` — перечень таблиц источника;
- `columns` — описание колонок;
- `data_tests` — проверки качества данных для указанных колонок.

В данном случае для `employee_id` заданы две проверки:

- `unique` — значение должно быть уникальным;
- `not_null` — значение не должно быть `NULL`.

Важно: `sources.yml` не загружает и не преобразует данные. Он объявляет уже существующие таблицы, а проверки позволяют контролировать качество данных в этих таблицах.

### `schema.yml` — описание dbt-моделей

Файл `schema.yml` используется для описания моделей dbt и определения проверок качества данных для них.

В нашем проекте здесь находятся проверки моделей Silver и Gold.

Пример:

```yaml
version: 2

models:
  - name: slv_employees
    columns:
      - name: employee_id
        data_tests:
          - unique
          - not_null

      - name: department_id
        data_tests:
          - not_null
```

В этом примере проверяется:
- уникальность `employee_id`;
- отсутствие `NULL` в `employee_id`;
- отсутствие `NULL` в `department_id`.

### В чём разница?

| Файл | Назначение | Что проверяем |
|---|---|---|
| `sources.yml` | Объявление источников данных | Таблицы Bronze |
| `schema.yml` | Описание dbt-моделей | Модели Silver и Gold |

Таким образом, в нашем проекте проверки распределены по слоям:

- **Bronze** — проверки определены в `sources.yml`, поскольку Bronze-таблицы являются источниками для dbt.
- **Silver и Gold** — проверки определены в `schema.yml`, поскольку эти слои представлены dbt-моделями.

### Запуск проверок

Запустить все тесты проекта:

```bash
dbt test
```

Проверить только источники Bronze:

```bash
dbt test --select source:bronze
```

Проверить конкретную модель:

```bash
dbt test --select slv_employees
```

**Важно:** dbt-тесты проверяют данные, но не исправляют их автоматически. Если проверка завершается ошибкой, необходимо разобраться с причиной и при необходимости исправить данные или логику преобразования.


## Дополнение 2. Материализация моделей в dbt: Table и Incremental

В нашем проекте для моделей Silver и Gold используется материализация `table`.

Она определена в `dbt_project.yml`:

```yaml
models:
  trino_iceberg_lab:
    +materialized: table
    silver:
      +schema: silver
    gold:
      +schema: gold
```

Это означает, что при запуске `dbt run` dbt полностью пересчитывает модели и обновляет соответствующие таблицы.

### 1. Как работает материализация Table

Рассмотрим пример.

Изначально в PostgreSQL находится 8 сотрудников.

Мы загружаем данные в Bronze:

```text
PostgreSQL
    |
    v
Bronze: 8 сотрудников
```

Запускаем:

```bash
dbt run
```

dbt строит Silver и Gold на основе данных Bronze:

```text
Bronze: 8 сотрудников
    |
    v
Silver: 8 сотрудников
    |
    v
Gold: аналитические витрины
```

Теперь добавим в PostgreSQL ещё 2 сотрудников и повторно загрузим данные в Bronze.

В Bronze уже находится 10 сотрудников.

Снова запускаем:

```bash
dbt run
```

dbt заново выполнит SQL-модели Silver и Gold:

```text
Bronze: 10 сотрудников
    |
    v
dbt run
    |
    v
Silver: 10 сотрудников
    |
    v
Gold: пересчитанные аналитические витрины
```

**Что происходит со старыми данными?**

При материализации `table` dbt пересоздаёт таблицы на основе актуального результата SQL-запросов.

- Старые результаты моделей заменяются новыми.
- Новые записи из Bronze попадают в Silver.
- Gold пересчитывается на основе обновлённого Silver.
- Данные не просто добавляются к существующим — выполняется полное построение результата модели.

При этом физические файлы предыдущих версий Iceberg могут некоторое время сохраняться в MinIO до выполнения процедур обслуживания и очистки snapshots.

### 2. Что делать, если нужно добавлять только новые данные?

Для этого в dbt существует материализация `incremental`.

В отличие от `table`, она позволяет не пересчитывать всю таблицу при каждом запуске, а обрабатывать только новые или изменившиеся записи.

Пример модели:

```sql
{{ config(
    materialized='incremental',
    unique_key='employee_id'
) }}

SELECT
    employee_id,
    first_name,
    last_name,
    email,
    hire_date
FROM {{ source('bronze', 'employees') }}

{% if is_incremental() %}
    WHERE hire_date > (
        SELECT MAX(hire_date)
        FROM {{ this }}
    )
{% endif %}
```

Здесь:
- `materialized='incremental'` — включает инкрементальную материализацию;
- `unique_key='employee_id'` — указывает ключ для сопоставления записей;
- `is_incremental()` — проверяет, существует ли уже построенная таблица и выполняется ли инкрементальная загрузка;
- `{{ this }}` — ссылка на текущую целевую таблицу модели.

Важный нюанс: условие по `hire_date` в этом примере подходит только для демонстрации. Оно не обнаружит изменения в уже существующих записях и удаления сотрудников. Для полноценной инкрементальной загрузки нужно определить, как выявлять новые и изменённые данные, например через `updated_at` или CDC.

### 3. Сравнение Table и Incremental

| Характеристика | Table | Incremental |
|---|---|---|
| Пересчёт данных | Полный | Только выбранная часть данных |
| Старые результаты | Заменяются | Сохраняются и обновляются по правилам стратегии |
| Новые записи | Попадают при полном пересчёте | Добавляются при инкрементальной обработке |
| Обновление существующих записей | Учитывается при пересчёте | Зависит от стратегии и настройки ключа |
| Сложность реализации | Низкая | Выше |

### 4. Что используется в нашем проекте?

На текущем этапе для Silver и Gold мы используем `materialized: table`.

Это осознанное решение для учебного проекта: сначала важно разобраться в построении слоёв Bronze, Silver и Gold, зависимостях между моделями и проверках качества данных.

В дальнейшем можно перейти на `incremental`, чтобы оптимизировать обработку больших объёмов данных и не пересчитывать таблицы целиком при каждом запуске.

**Итого:** сейчас при каждом `dbt run` модели Silver и Gold пересчитываются на основе актуального содержимого Bronze. Инкрементальную обработку добавим отдельно, когда появится необходимость работать с новыми и изменившимися записями без полного пересчёта таблиц.
