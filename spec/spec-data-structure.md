# Спецификация: Структура данных (краткая справка)

> Каноническая спецификация данных находится в [spece-data-structure.md](spece-data-structure.md).
> Этот файл — краткая справка по основным моделям.

## 1. База данных

### Таблица: users (Пользователь-администратор)
```
id                : integer (primary key, автоинкремент)
max_user_id       : bigint (уникальный, NOT NULL) — ID пользователя в Max
username          : string (nullable)
first_name        : string (nullable)
last_name         : string (nullable)
timezone          : string (default: 'Europe/Moscow')
created_at        : timestamp (default: now())
updated_at        : timestamp (default: now())
last_activity_at  : timestamp (nullable)
```

**Индексы:**
- `max_user_id` (уникальный)
- `last_activity_at`

---

### Таблица: channels (Каналы Max)
```
id                : integer (primary key)
chat_id           : bigint (уникальный, NOT NULL) — ID чата/канала в Max
channel_username  : string (nullable)
channel_title     : string (NOT NULL)
is_active         : boolean (default: true)
date_added        : timestamp (default: now())
created_at        : timestamp
updated_at        : timestamp
```

---

### Таблица: posts (Публикации)
```
id                : integer (primary key)
channel_id        : integer (foreign key -> channels.id)
text              : text (NOT NULL)
status            : enum ('DRAFT', 'SCHEDULED', 'PUBLISHED', 'FAILED')
max_message_id    : string (nullable) — ID сообщения в канале после публикации
published_at      : timestamp (nullable)
created_at        : timestamp
updated_at        : timestamp
```

---

### Таблица: media (Медиафайлы)
```
id                : integer (primary key)
post_id           : integer (foreign key -> posts.id, CASCADE)
file_url          : string (NOT NULL) — URL из Max Upload API
file_token        : string (nullable) — токен для повторного использования
file_type         : enum ('PHOTO', 'VIDEO', 'DOCUMENT', 'AUDIO')
file_size         : integer (nullable)
caption           : text (nullable)
position          : integer (default: 0)
created_at        : timestamp
```

---

### Таблица: post_buttons (Inline-кнопки)
```
id                : integer (primary key)
post_id           : integer (foreign key -> posts.id, CASCADE)
text              : string (NOT NULL)
url               : string (NOT NULL)
row               : integer (default: 0) — до 30 рядов
position          : integer (default: 0) — до 7 в ряду (до 3 для link-типа)
created_at        : timestamp
```

---

### Таблица: schedules (Расписание)
```
id                : integer (primary key)
post_id           : integer (unique, foreign key -> posts.id, CASCADE)
scheduled_at      : timestamp (NOT NULL)
published_at      : timestamp (nullable)
status            : enum ('PENDING', 'PUBLISHED', 'FAILED', 'CANCELLED')
attempts          : integer (default: 0, max: 3)
last_error        : text (nullable)
created_at        : timestamp
updated_at        : timestamp
```

---

### Таблица: post_statistics (Статистика)
```
id                : integer (primary key)
post_id           : integer (unique, foreign key -> posts.id, CASCADE)
views_count       : integer (default: 0) — TODO: при наличии API Max
forwards_count    : integer (default: 0) — TODO: при наличии API Max
reactions_count   : integer (default: 0) — TODO: при наличии API Max
last_updated_at   : timestamp
created_at        : timestamp
```

---

### Таблица: action_logs (Логи действий)
```
id                : integer (primary key)
user_id           : integer (foreign key -> users.id, nullable)
action            : string (NOT NULL)
entity_type       : string (nullable)
entity_id         : integer (nullable)
parameters        : jsonb (nullable)
success           : boolean (default: true)
error_message     : text (nullable)
created_at        : timestamp
```

---

## 2. Состояния диалога (FSM)

Собственная FSM-система с хранением в Redis.

```
IDLE → SELECTING_CHANNEL (/newpost)
SELECTING_CHANNEL → ENTERING_TEXT
ENTERING_TEXT → ADDING_MEDIA
ADDING_MEDIA → ADDING_BUTTONS
ADDING_BUTTONS → SCHEDULING
SCHEDULING → SELECTING_DATE / PREVIEW / COMPLETED
SELECTING_DATE → SELECTING_HOUR → SELECTING_MINUTES → PREVIEW
PREVIEW → COMPLETED

В любой момент: /cancel → COMPLETED
```

---

## 3. Кэширование (Redis)

```
Ключ                                    | TTL        | Описание
----------------------------------------|------------|---------------------------
fsm:{user_id}:state                     | 1 час      | Состояние FSM
fsm:{user_id}:data                      | 1 час      | Данные FSM
channel:{chat_id}:info                  | 24 часа    | Информация о канале
post:{post_id}:preview                  | 10 минут   | Превью поста
scheduler:lock                          | 1 минута   | Блокировка планировщика
admin:{max_user_id}:notifications       | бессрочно  | Настройки уведомлений
```

---

## 4. Конфигурация (.env)

```bash
# Max Bot
BOT_TOKEN=your_max_bot_token
ADMIN_MAX_USER_ID=123456789

# База данных
DATABASE_URL=postgresql://user:password@localhost:5432/poster_db

# Redis
REDIS_URL=redis://localhost:6379

# SMTP
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=email@gmail.com
SMTP_PASS=app_password

# Настройки
LOG_LEVEL=info
MAX_TEXT_LENGTH=4000
FSM_TIMEOUT_MS=300000
TZ=Europe/Moscow
HEALTHCHECK_PORT=3000
```

---

## Чеклист:
- [x] Описаны все таблицы БД с типами полей
- [x] Указаны индексы для оптимизации запросов
- [x] Определены связи между таблицами (foreign keys)
- [x] Описаны состояния FSM (собственная реализация)
- [x] Определена стратегия кэширования (Redis)
- [x] Перечислены все переменные окружения
- [x] Адаптировано под Max (max_user_id, chat_id, file_url, 4000 символов)
