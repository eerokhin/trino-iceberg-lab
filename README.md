# HR Lakehouse: PostgreSQL, Trino, Iceberg, MinIO, Nessie и dbt

Учебный локальный проект HR Lakehouse. Исходные данные находятся в PostgreSQL, Trino читает источник и выполняет SQL, Iceberg хранит таблицы слоёв Bronze/Silver/Gold в MinIO, Nessie выступает каталогом Iceberg, dbt управляет SQL-моделями и тестами.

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
PostgreSQL (employees, departments, employee_events)
                     |
                   Trino
                     |
             dbt: Bronze (3)
                     |
             dbt: Silver (2)
                     |
              dbt: Gold (3)
                     |
        Iceberg tables in MinIO (S3)
             Nessie catalog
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
├── docker/
│   ├── postgres/init/       # создание БД и тестовых HR-данных
│   └── trino/               # конфигурация Trino и catalogs
└── dbt/
    ├── dbt_project.yml
    ├── profiles.yml         # профиль хранится рядом с dbt_project.yml
    ├── macros/
    ├── models/
    │   ├── bronze/          # 3 модели
    │   ├── silver/          # 2 модели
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

### 3. Установить dbt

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

```powershell
dbt debug
dbt run
dbt test
```

`profiles.yml` находится в каталоге `dbt/` рядом с `dbt_project.yml`. Поэтому отдельный глобальный `~/.dbt/profiles.yml` не требуется.

## Модели dbt

| Слой | Модель | Назначение |
|---|---|---|
| Bronze | `bronze_employees` | Копия исходных сотрудников в Iceberg |
| Bronze | `bronze_departments` | Копия подразделений в Iceberg |
| Bronze | `bronze_employee_events` | Копия кадровых событий в Iceberg |
| Silver | `slv_employees` | Очистка и нормализация сотрудников |
| Silver | `slv_employee_events` | Нормализация кадровых событий |
| Gold | `dm_employee_headcount` | Текущая численность по подразделениям |
| Gold | `dm_employee_movements` | Витрина кадровых событий |
| Gold | `dm_employee_turnover` | Упрощённый показатель текучести по подразделениям |

## Полезные команды

Команды выполняются из каталога `dbt/` в том же окне PowerShell, где настроены `Path` и `DBT_PROFILES_DIR`:

```powershell
dbt run --select bronze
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
