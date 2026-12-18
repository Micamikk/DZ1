
# 1. ER-диаграмма и модель данных

## 1. Перечень сущностей

Для реализации функций NoteTime выделены следующие основные сущности:

| № | Сущность | Назначение |
|---:|---|---|
| 1 | vaults | Подключённые хранилища Obsidian Vault |
| 2 | folders | Папки внутри Vault, отражённые в индексе |
| 3 | notes | Индекс заметок и их метаданные; содержимое хранится в .md файле |
| 4 | tags | Справочник тегов |
| 5 | note_tags | Связь заметок и тегов типа многие-ко-многим |
| 6 | note_links | Wiki-ссылки и другие внутренние связи между заметками |
| 7 | time_entries | Записи тайм-трекинга, связанные с заметками |
| 8 | attachments | Метаданные вложений, находящихся в Vault |
| 9 | daily_notes | Сведения о ежедневных заметках |
| 10 | backup_jobs | История операций резервного копирования |
| 11 | app_settings | Настройки приложения |

### 1.1. Атрибуты сущностей

#### Сущность vaults — хранилища

| Поле               | Тип данных | Ограничения         | Описание                         |
| ------------------ | ---------- | ------------------- | -------------------------------- |
| id               | INTEGER    | PRIMARY KEY         | Идентификатор хранилища          |
| name             | TEXT       | NOT NULL            | Название Vault                   |
| root_path        | TEXT       | NOT NULL, UNIQUE    | Абсолютный путь к корневой папке |
| obsidian_version | TEXT       | NULL                | Обнаруженная версия Obsidian     |
| is_active        | INTEGER    | NOT NULL, DEFAULT 1 | Признак активного хранилища      |
| created_at       | TEXT       | NOT NULL            | Дата подключения                 |

#### Сущность folders — папки

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор папки |
| vault_id | INTEGER | NOT NULL, FOREIGN KEY → vaults.id | Хранилище |
| parent_id | INTEGER | FOREIGN KEY → folders.id | Родительская папка |
| relative_path | TEXT | NOT NULL | Путь относительно корня Vault |
| name | TEXT | NOT NULL | Имя папки |

Ограничение UNIQUE(vault_id, relative_path) предотвращает дублирование одной папки в пределах одного Vault.

#### Сущность notes — заметки

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор заметки |
| vault_id | INTEGER | NOT NULL, FOREIGN KEY → vaults.id | Хранилище |
| folder_id | INTEGER | FOREIGN KEY → folders.id | Папка заметки |
| file_path | TEXT | NOT NULL | Относительный путь к .md файлу |
| title | TEXT | NOT NULL | Заголовок |
| type | TEXT | NOT NULL, DEFAULT 'note' | Тип заметки |
| created_at | TEXT | NOT NULL | Значение YAML created |
| modified_at | TEXT | NOT NULL | Значение YAML modified |
| time_value | TEXT | NULL | Временная метка из YAML time |
| duration_minutes | INTEGER | NULL, CHECK ≥ 0 | Длительность в минутах |
| content_hash | TEXT | NULL | Контрольная сумма индексированного файла |
| indexed_at | TEXT | NOT NULL | Время последней индексации |
| is_deleted | INTEGER | NOT NULL, DEFAULT 0 | Признак отсутствующего/удалённого файла |

Ограничение UNIQUE(vault_id, file_path) гарантирует уникальность пути заметки в конкретном Vault.

#### Сущность tags — теги

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор тега |
| name | TEXT | NOT NULL, UNIQUE | Имя тега без символа # |
| created_at | TEXT | NOT NULL | Дата добавления в индекс |

#### Сущность note_tags — связь заметок и тегов

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| note_id | INTEGER | NOT NULL, FOREIGN KEY → notes.id | Заметка |
| tag_id | INTEGER | NOT NULL, FOREIGN KEY → tags.id | Тег |

Составной первичный ключ (note_id, tag_id) исключает повторное назначение одного тега одной заметке.

#### Сущность note_links — связи между заметками

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор связи |
| source_note_id | INTEGER | NOT NULL, FOREIGN KEY → notes.id | Заметка-источник |
| target_note_id | INTEGER | FOREIGN KEY → notes.id | Найденная заметка-цель; может быть NULL, если ссылка не разрешена |
| target_reference | TEXT | NOT NULL | Исходный текст ссылки [[...]] |
| link_type | TEXT | NOT NULL, DEFAULT 'wiki' | Тип ссылки |
| created_at | TEXT | NOT NULL | Время индексации ссылки |

Одна заметка может содержать много ссылок. Ссылка может указывать на ещё не созданную заметку, поэтому target_note_id допускает NULL.

#### Сущность time_entries — записи тайм-трекинга

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор записи |
| note_id | INTEGER | FOREIGN KEY → notes.id | Связанная заметка |
| description | TEXT | NOT NULL | Описание активности |
| started_at | TEXT | NOT NULL | Время начала |
| ended_at | TEXT | NULL | Время завершения |
| duration_seconds | INTEGER | NULL, CHECK ≥ 0 | Рассчитанная длительность |
| status | TEXT | NOT NULL, DEFAULT 'running' | Состояние записи |

ended_at и duration_seconds могут быть пустыми, пока таймер запущен.

#### Сущность attachments — вложения

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор вложения |
| vault_id | INTEGER | NOT NULL, FOREIGN KEY → vaults.id | Хранилище |
| note_id | INTEGER | FOREIGN KEY → notes.id | Связанная заметка |
| relative_path | TEXT | NOT NULL | Путь к файлу во Vault |
| file_name | TEXT | NOT NULL | Имя файла |
| mime_type | TEXT | NULL | MIME-тип |
| size_bytes | INTEGER | NULL, CHECK ≥ 0 | Размер файла |

#### Сущность daily_notes — ежедневные заметки

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор записи |
| vault_id | INTEGER | NOT NULL, FOREIGN KEY → vaults.id | Хранилище |
| note_id | INTEGER | NOT NULL, FOREIGN KEY → notes.id | Заметка за день |
| note_date | TEXT | NOT NULL | Дата в формате YYYY-MM-DD |
| template_name | TEXT | NULL | Использованный шаблон |

Ограничение UNIQUE(vault_id, note_date) обеспечивает одну Daily Note на дату в пределах одного Vault.

#### Сущность backup_jobs — резервное копирование

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| id | INTEGER | PRIMARY KEY | Идентификатор операции |
| vault_id | INTEGER | NOT NULL, FOREIGN KEY → vaults.id | Копируемое хранилище |
| started_at | TEXT | NOT NULL | Начало операции |
| finished_at | TEXT | NULL | Завершение операции |
| backup_path | TEXT | NULL | Путь к резервной копии |
| status | TEXT | NOT NULL | Результат: running, success, failed |
| error_message | TEXT | NULL | Описание ошибки |

#### Сущность app_settings — настройки

| Поле | Тип данных | Ограничения | Описание |
|---|---|---|---|
| key | TEXT | PRIMARY KEY | Ключ настройки |
| value | TEXT | NOT NULL | Значение настройки |
| updated_at | TEXT | NOT NULL | Дата изменения |

## 2. ER-диаграмма

```mermaid
erDiagram
    VAULTS ||--o{ FOLDERS : contains
    VAULTS ||--o{ NOTES : stores
    FOLDERS ||--o{ NOTES : groups
    FOLDERS ||--o{ FOLDERS : contains
    NOTES ||--o{ NOTE_TAGS : has
    TAGS ||--o{ NOTE_TAGS : assigned
    NOTES ||--o{ NOTE_LINKS : source
    NOTES o|--o{ NOTE_LINKS : target
    NOTES o|--o{ TIME_ENTRIES : tracks
    VAULTS ||--o{ ATTACHMENTS : stores
    NOTES o|--o{ ATTACHMENTS : references
    VAULTS ||--o{ DAILY_NOTES : has
    NOTES ||--o| DAILY_NOTES : represents
    VAULTS ||--o{ BACKUP_JOBS : backs_up

    VAULTS {
        int id PK
        string name
        string root_path UK
        string obsidian_version
        int is_active
        datetime created_at
    }
    FOLDERS {
        int id PK
        int vault_id FK
        int parent_id FK
        string relative_path
        string name
    }
    NOTES {
        int id PK
        int vault_id FK
        int folder_id FK
        string file_path
        string title
        string type
        datetime created_at
        datetime modified_at
        string time_value
        int duration_minutes
        string content_hash
        datetime indexed_at
        int is_deleted
    }
    TAGS {
        int id PK
        string name UK
        datetime created_at
    }
    NOTE_TAGS {
        int note_id PK, FK
        int tag_id PK, FK
    }
    NOTE_LINKS {
        int id PK
        int source_note_id FK
        int target_note_id FK
        string target_reference
        string link_type
        datetime created_at
    }
    TIME_ENTRIES {
        int id PK
        int note_id FK
        string description
        datetime started_at
        datetime ended_at
        int duration_seconds
        string status
    }
    ATTACHMENTS {
        int id PK
        int vault_id FK
        int note_id FK
        string relative_path
        string file_name
        string mime_type
        int size_bytes
    }
    DAILY_NOTES {
        int id PK
        int vault_id FK
        int note_id FK
        date note_date
        string template_name
    }
    BACKUP_JOBS {
        int id PK
        int vault_id FK
        datetime started_at
        datetime finished_at
        string backup_path
        string status
        string error_message
    }
    APP_SETTINGS {
        string key PK
        string value
        datetime updated_at
    }
```

## 3. SQL-запросы создания таблиц


```sql
PRAGMA foreign_keys = ON;

CREATE TABLE vaults (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    root_path TEXT NOT NULL UNIQUE,
    obsidian_version TEXT,
    is_active INTEGER NOT NULL DEFAULT 1 CHECK (is_active IN (0, 1)),
    created_at TEXT NOT NULL
);

CREATE TABLE folders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    vault_id INTEGER NOT NULL,
    parent_id INTEGER,
    relative_path TEXT NOT NULL,
    name TEXT NOT NULL,
    UNIQUE (vault_id, relative_path),
    FOREIGN KEY (vault_id) REFERENCES vaults(id) ON DELETE CASCADE,
    FOREIGN KEY (parent_id) REFERENCES folders(id) ON DELETE SET NULL
);

CREATE TABLE notes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    vault_id INTEGER NOT NULL,
    folder_id INTEGER,
    file_path TEXT NOT NULL,
    title TEXT NOT NULL,
    type TEXT NOT NULL DEFAULT 'note',
    created_at TEXT NOT NULL,
    modified_at TEXT NOT NULL,
    time_value TEXT,
    duration_minutes INTEGER CHECK (duration_minutes IS NULL OR duration_minutes >= 0),
    content_hash TEXT,
    indexed_at TEXT NOT NULL,
    is_deleted INTEGER NOT NULL DEFAULT 0 CHECK (is_deleted IN (0, 1)),
    UNIQUE (vault_id, file_path),
    FOREIGN KEY (vault_id) REFERENCES vaults(id) ON DELETE CASCADE,
    FOREIGN KEY (folder_id) REFERENCES folders(id) ON DELETE SET NULL
);

CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL UNIQUE,
    created_at TEXT NOT NULL
);

CREATE TABLE note_tags (
    note_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (note_id, tag_id),
    FOREIGN KEY (note_id) REFERENCES notes(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);

CREATE TABLE note_links (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    source_note_id INTEGER NOT NULL,
    target_note_id INTEGER,
    target_reference TEXT NOT NULL,
    link_type TEXT NOT NULL DEFAULT 'wiki',
    created_at TEXT NOT NULL,
    FOREIGN KEY (source_note_id) REFERENCES notes(id) ON DELETE CASCADE,
    FOREIGN KEY (target_note_id) REFERENCES notes(id) ON DELETE SET NULL
);

CREATE TABLE time_entries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    note_id INTEGER,
    description TEXT NOT NULL,
    started_at TEXT NOT NULL,
    ended_at TEXT,
    duration_seconds INTEGER CHECK (duration_seconds IS NULL OR duration_seconds >= 0),
    status TEXT NOT NULL DEFAULT 'running'
        CHECK (status IN ('running', 'completed', 'cancelled')),
    FOREIGN KEY (note_id) REFERENCES notes(id) ON DELETE SET NULL
);

CREATE TABLE attachments (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    vault_id INTEGER NOT NULL,
    note_id INTEGER,
    relative_path TEXT NOT NULL,
    file_name TEXT NOT NULL,
    mime_type TEXT,
    size_bytes INTEGER CHECK (size_bytes IS NULL OR size_bytes >= 0),
    UNIQUE (vault_id, relative_path),
    FOREIGN KEY (vault_id) REFERENCES vaults(id) ON DELETE CASCADE,
    FOREIGN KEY (note_id) REFERENCES notes(id) ON DELETE SET NULL
);

CREATE TABLE daily_notes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    vault_id INTEGER NOT NULL,
    note_id INTEGER NOT NULL,
    note_date TEXT NOT NULL,
    template_name TEXT,
    UNIQUE (vault_id, note_date),
    FOREIGN KEY (vault_id) REFERENCES vaults(id) ON DELETE CASCADE,
    FOREIGN KEY (note_id) REFERENCES notes(id) ON DELETE CASCADE
);

CREATE TABLE backup_jobs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    vault_id INTEGER NOT NULL,
    started_at TEXT NOT NULL,
    finished_at TEXT,
    backup_path TEXT,
    status TEXT NOT NULL CHECK (status IN ('running', 'success', 'failed')),
    error_message TEXT,
    FOREIGN KEY (vault_id) REFERENCES vaults(id) ON DELETE CASCADE
);

CREATE TABLE app_settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    updated_at TEXT NOT NULL
);

CREATE INDEX idx_notes_vault_modified
    ON notes(vault_id, modified_at);

CREATE INDEX idx_notes_title
    ON notes(title);

CREATE INDEX idx_note_links_source
    ON note_links(source_note_id);

CREATE INDEX idx_time_entries_started
    ON time_entries(started_at);

CREATE INDEX idx_backup_jobs_vault_started
    ON backup_jobs(vault_id, started_at);
```

### Связи между сущностями

- **One-to-Many:** vaults → notes, vaults → folders, folders → notes, vaults → backup_jobs, notes → time_entries.
- **Many-to-Many:** notes ↔ tags реализована через промежуточную таблицу note_tags.
- **Самоссылка:** folders.parent_id задаёт иерархию папок.
- **Связь заметки с заметкой:** note_links хранит исходящую wiki-ссылку и, если цель найдена, ссылку на целевую заметку.
- **One-to-One в рамках даты и Vault:** daily_notes ограничивает число ежедневных заметок одной записью на дату для одного хранилища.

---

# 2. Схема сервисов приложения

## 4. Логическая архитектура


```mermaid
flowchart TB
    U[Пользователь]
    UI[UI: Desktop / Web]
    API[Application API / маршрутизатор команд]

    subgraph CORE[Основные сервисы NoteTime]
      NS[Note Service]
      VS[Vault Integration Service]
      MS[Markdown и YAML Service]
      TS[Timestamp и Time Tracking Service]
      SS[Search и Filter Service]
      DS[Daily Notes Service]
      BS[Backup Service]
      ES[Export / Import Service]
      SY[Sync Service — опционально]
    end

    subgraph DATA[Локальный контур данных]
      FS[(Файлы Markdown и вложения в Vault)]
      DB[(SQLite: метаданные и индекс)]
    end

    U --> UI --> API
    API --> NS
    API --> TS
    API --> SS
    API --> DS
    API --> BS
    API --> ES
    NS --> MS
    NS --> VS
    DS --> NS
    TS --> DB
    SS --> DB
    NS --> DB
    VS <--> FS
    MS <--> FS
    NS <--> DB
    BS --> FS
    BS --> DB
    ES <--> FS
    SY <--> DB
    SY <--> FS
```

## 5. Назначение сервисов

| Сервис                                | Назначение                                                                                                                                                                                                                      |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **UI Service**                        | Отвечает за отображение интерфейса, обработку действий пользователя, темы, панели и горячие клавиши. Представляет функции приложения в Desktop и, где предусмотрено, Web-интерфейсе.                                            |
| **Application API**                   | Принимает команды интерфейса, проверяет входные параметры и направляет запросы соответствующим сервисам. Возвращает унифицированные результаты и ошибки.                                                                        |
| **Note Service**                      | Создаёт, изменяет, перемещает и удаляет заметки. Координирует запись Markdown-файла и обновление его метаданных в локальной БД.                                                                                                 |
| **Vault Integration Service**         | Подключает Obsidian Vault, читает структуру каталогов и управляет файлами .md и вложениями. Контролирует корректность путей и обнаруживает внешние изменения файлов.                                                          |
| **Markdown и YAML Service**           | Формирует и разбирает Markdown и YAML frontmatter. Обеспечивает сохранение полей created, modified, tags, type, time, duration, а также не должен без необходимости удалять неизвестные пользовательские поля YAML. |
| **Timestamp и Time Tracking Service** | Создаёт временные метки, запускает и останавливает таймеры, рассчитывает длительность активности. Использует локальное системное время с точностью не хуже ±1 секунды согласно ТЗ.                                              |
| **Search и Filter Service**           | Выполняет полнотекстовый поиск, поиск по заголовкам, тегам, датам и временным диапазонам. Использует индекс SQLite и обеспечивает целевой поиск по Vault из 10 000 заметок не более чем за 1 секунду.                           |
| **Daily Notes Service**               | Создаёт ежедневную заметку по дате и шаблону, проверяет наличие файла и связывает его с записью в БД.                                                                                                                           |
| **Backup Service**                    | Создаёт резервные копии Vault и локальной базы метаданных, ведёт историю операций и сообщает об ошибках.                                                                                                                        |
| **Export / Import Service**           | Экспортирует данные в PDF, DOCX, HTML и Markdown; импортирует заметки из поддерживаемых форматов Obsidian, Evernote, Notion и Joplin.                                                                                           |
| **Sync Service (опционально)**        | Синхронизирует данные между устройствами при включённом серверном контуре. Должен обнаруживать конфликты и не перезаписывать изменения без определённой политики разрешения конфликтов.                                         |
| **Storage Layer**                     | Предоставляет доступ к SQLite и файловой системе. Обеспечивает транзакции для метаданных и согласованное обновление индекса.                                                                                                    |

## 6. Протоколы взаимодействия

| Источник                  | Получатель                | Протокол / механизм                                        | Назначение                              |
| ------------------------- | ------------------------- | ---------------------------------------------------------- | --------------------------------------- |
| UI                        | Application API           | Внутренние вызовы приложения; для Web — HTTPS/JSON         | Передача команд и получение результатов |
| Application API           | Логические сервисы        | Внутренний интерфейс функций/команд                        | Вызов бизнес-операций                   |
| Note Service              | Vault Integration Service | Внутренний интерфейс адаптера файловой системы             | Чтение и запись .md файлов            |
| Note Service              | Markdown/YAML Service     | Внутренний интерфейс                                       | Разбор и формирование содержимого       |
| Сервисы                   | SQLite                    | SQL через драйвер SQLite                                   | Чтение и изменение метаданных           |
| Vault Integration Service | Файловая система          | Системные файловые API                                     | Работа с папками, файлами и вложениями  |
| Vault Integration Service | Obsidian                  | Общий формат файлов Vault; при необходимости URI/deep link | Открытие созданной заметки в Obsidian   |
| Sync Service              | Сервер синхронизации      | HTTPS, REST/JSON, TLS 1.3                                  | Необязательная передача изменений       |
| Сервисы                   | Система журналирования    | Локальный logging API                                      | Диагностика ошибок и событий            |


## 7. API-контракты ключевых сервисов
### 7.1. Note Service

Базовый путь: /api/v1/notes

| Метод    | Эндпоинт             | Назначение                  | Успешный ответ                |
| -------- | -------------------- | --------------------------- | ----------------------------- |
| POST   | /api/v1/notes      | Создать заметку             | 201 Created, объект заметки |
| GET    | /api/v1/notes/{id} | Получить заметку            | 200 OK, объект заметки      |
| PUT    | /api/v1/notes/{id} | Обновить заметку            | 200 OK, обновлённый объект  |
| DELETE | /api/v1/notes/{id} | Удалить заметку             | 204 No Content              |
| GET    | /api/v1/notes      | Получить список с фильтрами | 200 OK, массив заметок      |

Пример запроса создания:

```json
{
  "vaultId": 1,
  "folderPath": "Notes",
  "title": "План проекта",
  "type": "note",
  "content": "## Задачи\n- Подготовить прототип",
  "tags": ["project", "planning"]
}
```

Пример ответа:

```json
{
  "id": 42,
  "vaultId": 1,
  "filePath": "Notes/План проекта.md",
  "title": "План проекта",
  "created": "2026-12-18T16:10:00+03:00",
  "modified": "2026-12-18T16:10:00+03:00",
  "type": "note",
  "tags": ["project", "planning"]
}
```
### 7.2. Search Service

Базовый путь: /api/v1/search

| Метод | Эндпоинт                               | Назначение                 |
| ----- | -------------------------------------- | -------------------------- |
| GET | /api/v1/search?q={query}             | Полнотекстовый поиск       |
| GET | /api/v1/search?tag={tag}             | Поиск по тегу              |
| GET | /api/v1/search?from={date}&to={date} | Фильтрация по периоду      |
| GET | /api/v1/search?type={type}           | Фильтрация по типу заметки |

Пример запроса:

```http
GET /api/v1/search?q=проект&tag=planning&from=2026-12-01&to=2026-12-31
```

Пример ответа:

```json
{
  "items": [
    {
      "id": 42,
      "title": "План проекта",
      "filePath": "Notes/План проекта.md",
      "modified": "2026-12-18T16:10:00+03:00",
      "tags": ["project", "planning"]
    }
  ],
  "total": 1
}
```

### 7.3. Time Tracking Service

Базовый путь: /api/v1/time-entries

| Метод | Эндпоинт | Назначение |
|---|---|---|
| POST | /api/v1/time-entries/start | Запустить отслеживание времени |
| POST | /api/v1/time-entries/{id}/stop | Остановить таймер |
| GET | /api/v1/time-entries | Получить записи за период |
| GET | /api/v1/time-entries/{id} | Получить конкретную запись |

Пример запуска:

```json
{
  "noteId": 42,
  "description": "Работа над проектом"
}
```

Пример ответа:

```json
{
  "id": 105,
  "noteId": 42,
  "startedAt": "2026-12-18T16:10:00+03:00",
  "endedAt": null,
  "status": "running"
}
```

При остановке сервис фиксирует **endedAt**, рассчитывает **duration_seconds** и переводит статус в **completed**.

---

# 3. Основные запросы и взаимодействие сервисов

## 8. Перечень основных пользовательских сценариев

| № | Сценарий | Инициатор | Основные сервисы | Результат |
|---:|---|---|---|---|
| 1 | Создание заметки | Пользователь | UI, Application API, Note, Markdown/YAML, Vault, DB | Markdown-файл создан и проиндексирован |
| 2 | Поиск заметки | Пользователь | UI, Application API, Search, DB | Найден список заметок |
| 3 | Запуск и остановка таймера | Пользователь | UI, Application API, Time Tracking, DB | Сохранена длительность активности |
| 4 | Создание Daily Note | Пользователь или планировщик | UI, Daily Notes, Note, Vault, DB | Создана ежедневная заметка |
| 5 | Резервное копирование | Пользователь или планировщик | Backup, Vault, DB | Создана копия и записан результат |
| 6 | Внешнее изменение файла | Obsidian/пользователь | Vault, Markdown/YAML, Search/Index, DB | Индекс приведён в соответствие с файлом |

## 9. Sequence-диаграммы

### 9.1. Сценарий 1 — создание заметки с временной меткой

```mermaid
sequenceDiagram
    actor User as Пользователь
    participant UI as UI
    participant API as Application API
    participant NoteSvc as Note Service
    participant Time as Timestamp Service
    participant MD as Markdown/YAML Service
    participant Vault as Vault Service
    participant DB as SQLite

    User->>UI: Нажимает «Создать заметку»
    UI->>API: createNote(title, content, tags, folder)
    API->>NoteSvc: Создать заметку
    NoteSvc->>Time: Получить текущую временную метку
    Time-->>NoteSvc: created, modified, time
    NoteSvc->>MD: Сформировать Markdown и YAML
    MD-->>NoteSvc: Готовое содержимое .md
    NoteSvc->>Vault: Записать файл в Vault
    Vault-->>NoteSvc: Путь и результат записи
    NoteSvc->>DB: Сохранить метаданные и теги
    DB-->>NoteSvc: id заметки
    NoteSvc-->>API: Результат создания
    API-->>UI: 201 Created
    UI-->>User: Показать созданную заметку
```

**Описание шагов:**
1. Пользователь вводит название, содержимое, папку и теги.
2. UI передаёт команду Application API.
3. Note Service запрашивает у Timestamp Service текущее время.
4. Markdown/YAML Service формирует файл с frontmatter и текстом заметки.
5. Vault Service записывает .md файл в выбранную папку Vault.
6. После успешной записи Note Service сохраняет метаданные и связи с тегами в SQLite.
7. UI получает идентификатор и путь к заметке и отображает результат.

Если запись файла не удалась, метаданные не должны фиксироваться как успешно созданная заметка. Если ошибка произошла при обновлении БД после записи файла, операция должна быть обработана как частично завершённая: приложение регистрирует ошибку и выполняет повторную индексацию файла.

### 9.2. Сценарий 2 — поиск и фильтрация заметок

```mermaid
sequenceDiagram
    actor User as Пользователь
    participant UI as UI
    participant API as Application API
    participant Search as Search Service
    participant DB as SQLite
    participant Vault as Vault Service

    User->>UI: Вводит поисковый запрос и фильтры
    UI->>API: search(query, tags, dateRange)
    API->>Search: Выполнить поиск
    Search->>DB: SELECT заметок по индексу и фильтрам
    DB-->>Search: Список идентификаторов и метаданных
    Search->>Vault: Проверить актуальность путей (при необходимости)
    Vault-->>Search: Статусы файлов
    Search-->>API: Ранжированный список результатов
    API-->>UI: Результаты поиска
    UI-->>User: Показать найденные заметки
```

**Описание шагов:**

1. Пользователь вводит текст и, при необходимости, задаёт фильтры по тегам, датам или типу.
2. Search Service формирует запрос к индексу SQLite.
3. База возвращает подходящие заметки и их метаданные.
4. При необходимости сервис проверяет наличие файлов в Vault, чтобы исключить устаревшие записи.
5. Результаты сортируются и передаются в UI.
6. Пользователь выбирает заметку и открывает её.

### 9.3. Сценарий 3 — запуск и остановка тайм-трекинга

```mermaid
sequenceDiagram
    actor User as Пользователь
    participant UI as UI
    participant API as Application API
    participant Time as Time Tracking Service
    participant DB as SQLite
    participant NoteSvc as Note Service

    User->>UI: Нажимает «Старт»
    UI->>API: startTracking(noteId, description)
    API->>Time: Запустить таймер
    Time->>DB: INSERT time_entries
    DB-->>Time: id записи
    Time-->>API: Таймер запущен
    API-->>UI: status=running
    UI-->>User: Отобразить активный таймер

    User->>UI: Нажимает «Стоп»
    UI->>API: stopTracking(entryId)
    API->>Time: Остановить таймер
    Time->>DB: Получить started_at
    DB-->>Time: Данные записи
    Time->>Time: Рассчитать длительность
    Time->>DB: UPDATE ended_at, duration_seconds, status
    DB-->>Time: OK
    Time->>NoteSvc: Обновить метаданные заметки (если требуется)
    NoteSvc-->>Time: OK
    Time-->>API: Итоговая длительность
    API-->>UI: status=completed
    UI-->>User: Показать длительность
```

**Описание шагов:**
1. Пользователь запускает таймер для выбранной заметки или активности.
2. Time Tracking Service фиксирует время начала и создаёт запись в SQLite.
3. При остановке таймера сервис получает сохранённое время начала.
4. Рассчитывается длительность в секундах, сохраняются время окончания и статус.
5. UI отображает итоговую длительность. При необходимости информация также отражается в YAML или содержимом заметки.

### 9.4. Сценарий 4 — создание Daily Note

```mermaid
sequenceDiagram
    actor User as Пользователь
    participant UI as UI
    participant API as Application API
    participant Daily as Daily Notes Service
    participant NoteSvc as Note Service
    participant MD as Markdown/YAML Service
    participant Vault as Vault Service
    participant DB as SQLite

    User->>UI: Открывает раздел Daily Notes
    UI->>API: getOrCreateDailyNote(date)
    API->>Daily: Получить или создать заметку за дату
    Daily->>DB: Проверить daily_notes по vault_id и date
    DB-->>Daily: Запись не найдена
    Daily->>NoteSvc: Создать заметку по шаблону
    NoteSvc->>MD: Сформировать frontmatter и шаблон
    MD-->>NoteSvc: Содержимое Markdown
    NoteSvc->>Vault: Записать Daily/YYYY-MM-DD.md
    Vault-->>NoteSvc: Успешная запись
    NoteSvc->>DB: Сохранить заметку
    DB-->>NoteSvc: note_id
    NoteSvc-->>Daily: Данные заметки
    Daily->>DB: INSERT daily_notes
    DB-->>Daily: OK
    Daily-->>API: Daily Note
    API-->>UI: Данные заметки
    UI-->>User: Открыть ежедневную заметку
```

**Описание шагов:**
1. Пользователь открывает раздел Daily Notes и выбирает дату либо использует текущую дату.
2. Daily Notes Service проверяет, существует ли запись для этой даты в выбранном Vault.
3. Если запись существует, возвращается связанная заметка.
4. Если записи нет, Note Service создаёт файл по настроенному шаблону.
5. Файл записывается в папку Daily, метаданные сохраняются в SQLite, затем создаётся запись daily_notes.
6. Пользователь получает готовую ежедневную заметку.

### 9.5. Сценарий 5 — резервное копирование

```mermaid
sequenceDiagram
    actor User as Пользователь
    participant UI as UI
    participant API as Application API
    participant Backup as Backup Service
    participant Vault as Vault Service
    participant FS as Файловая система
    participant DB as SQLite

    User->>UI: Запускает резервное копирование
    UI->>API: createBackup(vaultId)
    API->>Backup: Начать резервное копирование
    Backup->>DB: INSERT backup_jobs(status=running)
    DB-->>Backup: backupJobId
    Backup->>Vault: Получить состав Vault
    Vault->>FS: Прочитать файлы и вложения
    FS-->>Vault: Данные Vault
    Vault-->>Backup: Состав для копирования
    Backup->>FS: Создать архив/копию
    FS-->>Backup: Путь и результат
    Backup->>DB: UPDATE backup_jobs(status, path, finished_at)
    DB-->>Backup: OK
    Backup-->>API: Результат операции
    API-->>UI: Успех или ошибка
    UI-->>User: Показать статус копирования
```

**Описание шагов:**
1. Пользователь запускает копирование вручную либо операция запускается по расписанию.
2. Backup Service регистрирует начало операции.
3. Vault Service предоставляет перечень файлов и вложений, подлежащих копированию.
4. Backup Service создаёт копию данных Vault и локальной базы метаданных.
5. Результат и путь к копии сохраняются в истории.
6. UI показывает статус и, при ошибке, диагностическое сообщение.

## 10. Общие требования к обработке ошибок и согласованности

- Ошибки чтения и записи файлов должны журналироваться с указанием пути и операции.
- Перед перезаписью файла следует проверять его актуальность, чтобы не потерять изменения, внесённые через Obsidian.
- Изменение метаданных в SQLite выполняется транзакционно.
- Файловые операции и транзакции SQLite не являются одной общей транзакцией. Поэтому для частично выполненных операций предусматриваются повторная индексация и восстановление согласованности.
- При обнаружении удалённого файла запись индекса помечается как удалённая или удаляется по выбранной политике; само приложение не должно незаметно удалять пользовательские данные.
- При конфликте синхронизации сохраняются обе версии либо предлагается явное разрешение конфликта.
- Все длительные операции (индексация, импорт, экспорт, резервное копирование) должны показывать пользователю состояние выполнения.

---

#  4. Mind-map приложения

## 11. Функциональное дерево NoteTime
Обозначения доступности:
- **[Web]** — функция доступна в Web-интерфейсе при наличии разрешённого доступа к Vault или серверному API.
- **[Native]** — функция доступна в настольном/мобильном нативном приложении.
- **[Web + Native]** — общая функция, доступная в обеих версиях.
- **[Native преимущественно]** — функция требует прямого доступа к локальной файловой системе и в первую очередь предназначена для нативного приложения.

```mermaid
mindmap
  root((NoteTime))
    Интерфейс и пользовательский опыт
      (Главный экран — Web + Native)
      (Светлая и тёмная темы — Web + Native)
      (Настраиваемые панели — Web + Native)
      (Горячие клавиши — Native)
      (Адаптивная компоновка — Web + Native)
      (Доступность WCAG 2.1 AA — Web + Native)
    Работа с заметками
      (Создание заметки — Web + Native)
      (Редактирование Markdown — Web + Native)
      (Удаление и перемещение — Web + Native)
      (Автосохранение — Web + Native)
      (Шаблоны — Web + Native)
      (Вложения — Web + Native)
    Время
      (Автоматические timestamp — Web + Native)
      (Поля created и modified — Web + Native)
      (Тайм-трекинг — Web + Native)
      (Отчёты по длительности — Web + Native)
      (Хронологическая лента — Web + Native)
    Obsidian Vault
      (Подключение Vault — Native)
      (Просмотр папок — Native)
      (Чтение и запись md — Native)
      (YAML frontmatter — Web + Native)
      (Wiki-ссылки — Web + Native)
      (Теги — Web + Native)
      (Открытие в Obsidian — Native)
    Поиск и навигация
      (Полнотекстовый поиск — Web + Native)
      (Фильтры по дате — Web + Native)
      (Фильтры по тегам — Web + Native)
      (Связанные заметки — Web + Native)
    Daily Notes
      (Создание по дате — Web + Native)
      (Шаблон дня — Web + Native)
      (Просмотр календаря — Web + Native)
    Импорт и экспорт
      (Markdown — Web + Native)
      (PDF и DOCX — Web + Native)
      (HTML — Web + Native)
      (Импорт из Obsidian — Native)
      (Импорт из Evernote Notion Joplin — Web + Native)
    Надёжность и безопасность
      (Резервное копирование — Native)
      (Восстановление — Native)
      (Локальная работа офлайн — Native)
      (Журнал ошибок — Web + Native)
      (Шифрование и контроль доступа — Web + Native)

```

## 12. Описание крупных узлов mind-map

### 12.1. Интерфейс и пользовательский опыт

Обеспечивает доступ пользователя к основным возможностям NoteTime. Включает главный экран, адаптивную компоновку, светлую и тёмную темы, настройку панелей и средства доступности. В Web и Native должны сохраняться единые принципы навигации и визуальный стиль.

### 12.2. Работа с заметками

Отвечает за полный жизненный цикл заметки: создание, редактирование, автосохранение, перемещение и удаление. Основной формат содержимого — Markdown, поэтому заметки должны оставаться доступными для редактирования в Obsidian и других совместимых редакторах.

### 12.3. Время

Обеспечивает автоматическую фиксацию времени создания и изменения заметок, а также учёт длительности пользовательских активностей. Данные времени используются для хронологического просмотра и формирования отчётов.

### 12.4. Obsidian Vault

Обеспечивает прямую интеграцию с локальным хранилищем Obsidian: чтение структуры папок, работу с .md файлами, YAML frontmatter, тегами, wiki-ссылками и вложениями. Прямой доступ к локальному Vault в первую очередь относится к Native-приложению; Web-версия может работать с Vault только через явно предоставленный серверный или файловый механизм.

### 12.5. Поиск и навигация

Позволяет находить заметки по содержимому, заголовку, тегам, датам и типам. Дополнительно поддерживает переходы между связанными заметками и просмотр результатов в хронологическом порядке.

### 12.6. Daily Notes

Создаёт ежедневные заметки по выбранной дате и шаблону. Проверяет наличие заметки, чтобы избежать повторного создания файла за тот же день в одном Vault.

### 12.7. Импорт и экспорт

Обеспечивает перенос заметок из поддерживаемых приложений и выгрузку данных в Markdown, PDF, DOCX и HTML. При импорте должны по возможности сохраняться заголовки, текст, даты и теги; несовместимые элементы следует отражать в отчёте об импорте.

### 12.8. Надёжность и безопасность

Включает резервное копирование, восстановление, журналирование ошибок, локальную работу без интернета и механизмы защиты данных. В соответствии с ТЗ предусматриваются шифрование, контроль доступа и соблюдение применимых требований законодательства о персональных данных.
