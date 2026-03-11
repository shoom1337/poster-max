# Спецификация: Структура данных

## 1. База данных (PostgreSQL 15+)

### Таблица: users (Пользователь-администратор)
```prisma
model User {
  id              Int       @id @default(autoincrement())
  max_user_id     BigInt    @unique
  username        String?
  first_name      String?
  last_name       String?
  timezone        String    @default("Europe/Moscow")
  created_at      DateTime  @default(now())
  updated_at      DateTime  @updatedAt
  last_activity_at DateTime?

  // Relations
  action_logs     ActionLog[]
}
```

**Индексы:**
- `max_user_id` (unique) - для быстрой авторизации
- `last_activity_at` - для мониторинга активности

**Примечания:**
- В системе только один администратор
- `max_user_id` проверяется при каждом запросе через middleware
- `timezone` используется для корректного отображения времени

---

### Таблица: channels (Каналы Max для публикации)
```prisma
model Channel {
  id              Int       @id @default(autoincrement())
  chat_id         BigInt    @unique    // ID чата/канала в Max
  channel_username String?
  channel_title   String
  is_active       Boolean   @default(true)
  date_added      DateTime  @default(now())
  created_at      DateTime  @default(now())
  updated_at      DateTime  @updatedAt

  // Relations
  posts           Post[]
}
```

**Индексы:**
- `chat_id` (unique)
- `is_active` - для фильтрации активных каналов
- `date_added` - для сортировки по дате добавления

**Примечания:**
- `is_active` = false при удалении канала (soft delete)
- `chat_id` — ID чата/канала из Max API
- `channel_username` может быть null (если канал приватный)

---

### Таблица: posts (Публикации)
```prisma
model Post {
  id              Int       @id @default(autoincrement())
  channel_id      Int
  text            String    @db.Text
  status          PostStatus @default(DRAFT)
  created_at      DateTime  @default(now())
  updated_at      DateTime  @updatedAt
  published_at    DateTime?
  max_message_id  String?   // ID сообщения в канале после публикации (mid из Max API)

  // Relations
  channel         Channel   @relation(fields: [channel_id], references: [id])
  media           Media[]
  buttons         PostButton[]
  schedule        Schedule?
  statistics      PostStatistics?
  action_logs     ActionLog[]
}

enum PostStatus {
  DRAFT       // Черновик
  SCHEDULED   // Запланировано
  PUBLISHED   // Опубликовано
  FAILED      // Ошибка публикации
}
```

**Индексы:**
- `channel_id` - для выборки постов по каналу
- `status` - для фильтрации по статусу
- `created_at` - для сортировки
- `published_at` - для статистики и фильтров

**Примечания:**
- `text` хранится с HTML-форматированием
- `max_message_id` заполняется после успешной публикации (тип String, т.к. формат ID в Max может отличаться)
- `status` меняется автоматически планировщиком

---

### Таблица: media (Медиафайлы к публикациям)
```prisma
model Media {
  id              Int       @id @default(autoincrement())
  post_id         Int
  file_url        String    // URL файла после загрузки через Max Upload API
  file_token      String?   // Токен/идентификатор файла в Max (для повторного использования)
  file_type       MediaType
  file_size       Int?      // размер в байтах
  caption         String?   @db.Text
  position        Int       @default(0) // порядок в посте
  created_at      DateTime  @default(now())

  // Relations
  post            Post      @relation(fields: [post_id], references: [id], onDelete: Cascade)
}

enum MediaType {
  PHOTO       // ImageAttachment
  VIDEO       // VideoAttachment
  DOCUMENT    // DocumentAttachment
  AUDIO       // AudioAttachment
}
```

**Индексы:**
- `post_id` - для выборки медиа по посту
- `position` - для сортировки

**Примечания:**
- В Max нет file_id как в Telegram — файлы загружаются через Upload API (Content-Range / Multipart)
- `file_url` — URL загруженного файла, возвращаемый Max API
- `file_token` — идентификатор для повторного использования (если поддерживается)
- `caption` — подпись к медиафайлу (опционально)
- Удаление поста каскадно удаляет все связанные медиа
- TODO: исследовать поддержку media groups (несколько файлов в одном сообщении) в Max

---

### Таблица: post_buttons (Inline-кнопки под публикацией)
```prisma
model PostButton {
  id              Int       @id @default(autoincrement())
  post_id         Int
  text            String    // текст на кнопке
  url             String    // ссылка
  row             Int       @default(0) // номер ряда (0, 1, 2...)
  position        Int       @default(0) // позиция в ряду (0, 1, 2...)
  created_at      DateTime  @default(now())

  // Relations
  post            Post      @relation(fields: [post_id], references: [id], onDelete: Cascade)
}
```

**Индексы:**
- `post_id` - для выборки кнопок по посту
- Составной индекс `(post_id, row, position)` для правильной сортировки

**Примечания:**
- `row` — номер ряда (0 = первый ряд, 1 = второй ряд и т.д.)
- `position` — позиция кнопки в ряду (0 = первая слева, 1 = вторая и т.д.)
- Max ограничивает: до 7 кнопок в ряду, до 30 рядов, до 210 кнопок всего
- Для кнопок типа link — до 3 в ряду
- Максимальная длина URL: 2048 символов
- Удаление поста каскадно удаляет все кнопки

---

### Таблица: schedules (Расписание публикаций)
```prisma
model Schedule {
  id              Int       @id @default(autoincrement())
  post_id         Int       @unique
  scheduled_at    DateTime
  published_at    DateTime?
  status          ScheduleStatus @default(PENDING)
  attempts        Int       @default(0) // количество попыток публикации
  last_error      String?   @db.Text
  created_at      DateTime  @default(now())
  updated_at      DateTime  @updatedAt

  // Relations
  post            Post      @relation(fields: [post_id], references: [id], onDelete: Cascade)
}

enum ScheduleStatus {
  PENDING     // Ожидает публикации
  PUBLISHED   // Опубликовано
  FAILED      // Ошибка публикации
  CANCELLED   // Отменено
}
```

**Индексы:**
- `post_id` (unique) - один пост = одно расписание
- `scheduled_at` - для выборки предстоящих публикаций
- `status` - для фильтрации
- Составной индекс `(status, scheduled_at)` для планировщика

**Примечания:**
- Планировщик выбирает записи со статусом PENDING и scheduled_at <= now()
- `attempts` увеличивается при каждой неудачной попытке
- После 3 неудачных попыток статус меняется на FAILED
- `last_error` хранит последнее сообщение об ошибке

---

### Таблица: post_statistics (Статистика публикаций)
```prisma
model PostStatistics {
  id              Int       @id @default(autoincrement())
  post_id         Int       @unique
  views_count     Int       @default(0)    // TODO: заполнять при наличии API Max
  forwards_count  Int       @default(0)    // TODO: заполнять при наличии API Max
  reactions_count Int       @default(0)    // TODO: заполнять при наличии API Max
  last_updated_at DateTime  @default(now())
  created_at      DateTime  @default(now())

  // Relations
  post            Post      @relation(fields: [post_id], references: [id], onDelete: Cascade)
}
```

**Индексы:**
- `post_id` (unique)
- `last_updated_at` - для отслеживания времени обновления

**Примечания:**
- Создаётся автоматически после публикации поста
- TODO: views_count, forwards_count, reactions_count — заглушки. Заполнять при появлении соответствующего API в Max
- На первом этапе: только факт публикации и внутренние счётчики (кол-во постов по каналам)

---

### Таблица: action_logs (Логи действий пользователя)
```prisma
model ActionLog {
  id              Int       @id @default(autoincrement())
  user_id         Int?
  action          String    // тип действия
  entity_type     String?   // тип сущности (post, channel, etc)
  entity_id       Int?      // ID сущности
  parameters      Json?     // дополнительные параметры
  success         Boolean   @default(true)
  error_message   String?   @db.Text
  created_at      DateTime  @default(now())

  // Relations
  user            User?     @relation(fields: [user_id], references: [id])
}
```

**Индексы:**
- `user_id` - для выборки действий пользователя
- `action` - для фильтрации по типу действия
- `created_at` - для сортировки по времени
- `entity_type, entity_id` - для поиска действий с конкретной сущностью

**Примечания:**
- `action` примеры: 'post_created', 'post_updated', 'post_deleted', 'post_published', 'channel_added', 'channel_removed'
- `parameters` может содержать: старые значения (для отката), детали ошибки и т.д.
- `user_id` может быть null для системных действий (планировщик, cron)

---

## 2. Состояния диалога (FSM - Finite State Machine)

Собственная FSM-система с хранением состояний в Redis. Библиотека `@maxhub/max-bot-api` не имеет встроенного аналога `@grammyjs/conversations`.

### Состояния для создания публикации:

```typescript
enum CreatePostState {
  SELECTING_CHANNEL = 'selecting_channel',
  ENTERING_TEXT = 'entering_text',
  ADDING_MEDIA = 'adding_media',
  ADDING_BUTTONS = 'adding_buttons',
  SCHEDULING = 'scheduling',
  SELECTING_DATE = 'selecting_date',
  SELECTING_HOUR = 'selecting_hour',
  SELECTING_MINUTES = 'selecting_minutes',
  PREVIEW = 'preview',
  COMPLETED = 'completed',
}
```

### Переходы между состояниями:

```
IDLE → SELECTING_CHANNEL (/newpost)
SELECTING_CHANNEL → ENTERING_TEXT (выбран канал)
ENTERING_TEXT → ADDING_MEDIA (введён текст)
ADDING_MEDIA → ADDING_BUTTONS (добавлены медиа или пропущено)
ADDING_BUTTONS → SCHEDULING (добавлены кнопки или пропущено)
SCHEDULING → SELECTING_DATE (выбрано "Запланировать")
SCHEDULING → PREVIEW (выбрано "Сейчас")
SCHEDULING → COMPLETED (выбрано "Сохранить как черновик")
SELECTING_DATE → SELECTING_HOUR (выбрана дата)
SELECTING_HOUR → SELECTING_MINUTES (выбран час)
SELECTING_MINUTES → PREVIEW (выбраны минуты)
PREVIEW → COMPLETED (подтверждено)
PREVIEW → ENTERING_TEXT (выбрано "Редактировать")

В любой момент: /cancel → COMPLETED (отмена)
```

### Состояния для редактирования публикации:

```typescript
enum EditPostState {
  SELECTING_POST = 'selecting_post',
  EDIT_MENU = 'edit_menu',
  EDITING_CHANNEL = 'editing_channel',
  EDITING_TEXT = 'editing_text',
  EDITING_MEDIA = 'editing_media',
  EDITING_BUTTONS = 'editing_buttons',
  EDITING_TIME = 'editing_time',
  PREVIEW = 'preview',
  COMPLETED = 'completed',
}
```

### Реализация FSM:

```typescript
// Хранение состояния в Redis
interface FSMContext {
  state: CreatePostState | EditPostState;
  data: PostConversationData;
  startedAt: number;
}

// FSM Manager
class FSMManager {
  constructor(private redis: Redis) {}

  async getState(userId: number): Promise<FSMContext | null>;
  async setState(userId: number, state: string, data?: any): Promise<void>;
  async clearState(userId: number): Promise<void>;
  async isExpired(userId: number): Promise<boolean>; // проверка таймаута 5 мин
}
```

---

## 3. Кэширование (Redis)

### Структура ключей Redis:

```
Ключ                                    | TTL        | Описание
----------------------------------------|------------|---------------------------
fsm:{user_id}:state                     | 1 час      | Состояние FSM
fsm:{user_id}:data                      | 1 час      | Данные FSM (текст, медиа, и т.д.)
channel:{chat_id}:info                  | 24 часа    | Информация о канале (title, username)
post:{post_id}:preview                  | 10 минут   | Превью поста для быстрого отображения
stats:cache:{post_id}                   | 30 минут   | Кэш статистики поста
scheduler:lock                          | 1 минута   | Блокировка для планировщика (один процесс)
admin:{max_user_id}:notifications       | бессрочно  | Настройки уведомлений админа
```

### Примеры данных в Redis:

**Состояние FSM:**
```json
{
  "state": "ENTERING_TEXT",
  "channelId": 123,
  "startedAt": 1707912000000
}
```

**Данные FSM:**
```json
{
  "channelId": 123,
  "text": "<b>Заголовок</b> публикации",
  "media": [
    {
      "fileUrl": "https://platform-api.max.ru/files/...",
      "fileToken": "abc123",
      "fileType": "photo",
      "position": 0
    }
  ],
  "buttons": [
    {
      "text": "Перейти на сайт",
      "url": "https://example.com",
      "row": 0,
      "position": 0
    }
  ],
  "scheduledAt": "2024-02-15T10:00:00Z"
}
```

---

## 4. Конфигурация бота (.env файл)

```bash
# Max Bot
BOT_TOKEN=your_max_bot_token_from_masterbot
ADMIN_MAX_USER_ID=123456789

# База данных
DATABASE_URL=postgresql://poster_user:password@localhost:5432/poster_db

# Redis (для FSM и кэша)
REDIS_URL=redis://localhost:6379

# SMTP (Email уведомления)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
SMTP_FROM=Poster Max Bot <your_email@gmail.com>
SMTP_TO=admin@example.com

# Логирование
LOG_LEVEL=info
LOG_DIR=./logs

# Планировщик
SCHEDULER_INTERVAL=* * * * * # каждую минуту (cron format)
STATS_SYNC_INTERVAL=0 */3 * * * # каждые 3 часа (cron format)

# Безопасность
MAX_TEXT_LENGTH=4000
FSM_TIMEOUT_MS=300000 # 5 минут

# Timezone
TZ=Europe/Moscow
DEFAULT_TIMEZONE=Europe/Moscow

# Мониторинг
HEALTHCHECK_PORT=3000
HEALTHCHECK_PATH=/health

# Backup
BACKUP_DIR=./backups
BACKUP_RETENTION_DAYS=7
```

---

## 5. Валидация данных

### Правила валидации:

**Текст публикации:**
- Минимум: 1 символ
- Максимум: 4000 символов (ограничение Max API)
- HTML теги валидируются (должны быть корректно закрыты)
- Допустимые теги: `<b>`, `<i>`, `<u>`, `<code>`, `<pre>`, `<a>`, `<spoiler>` (проверить поддержку spoiler в Max)

**Медиафайлы:**
- TODO: уточнить максимум файлов в одном сообщении Max (media groups)
- Допустимые типы: photo (ImageAttachment), video (VideoAttachment), document (DocumentAttachment), audio (AudioAttachment)
- Загрузка через Max Upload API (Content-Range / Multipart)

**URL кнопок:**
- Должен начинаться с `http://` или `https://`
- Валидация по регулярному выражению
- Максимальная длина: 2048 символов (ограничение Max)

**Текст кнопок:**
- Минимум: 1 символ
- Максимум: уточнить в Max API (в Telegram было 64 символа)

**Username канала:**
- Формат: `@channel_name` или `channel_name`
- Только латиница, цифры и underscore
- Минимум 5 символов
- Максимум 32 символа

**Дата и время:**
- Не может быть в прошлом (для новых публикаций)
- Минимум: текущее время + 1 минута
- Максимум: +1 год от текущего времени
- Формат: ISO 8601 (2024-02-15T10:00:00Z)

---

## 6. Структура данных в FSM

Данные, которые хранятся в Redis во время создания/редактирования публикации:

```typescript
interface PostConversationData {
  // Основные данные
  postId?: number; // для редактирования
  channelId: number;
  text: string;

  // Медиа
  media: Array<{
    fileUrl: string;    // URL из Max Upload API
    fileToken?: string; // токен для повторного использования
    fileType: 'photo' | 'video' | 'document' | 'audio';
    fileSize?: number;
    position: number;
  }>;

  // Кнопки
  buttons: Array<{
    text: string;
    url: string;
    row: number;
    position: number;
  }>;

  // Расписание
  scheduledAt?: Date;
  publishNow: boolean;
  saveAsDraft: boolean;

  // Метаданные
  startedAt: number;
  currentStep: CreatePostState | EditPostState;
}
```

---

## 7. Формат ответов Max Bot API

### Успешная отправка сообщения:
```typescript
// Max API POST /messages возвращает объект Message
interface MaxMessageResponse {
  body: {
    mid: string;       // ID сообщения
    seq: number;       // порядковый номер
    text?: string;
    attachments?: Attachment[];
  };
  sender?: {
    user_id: number;
    name: string;
    username?: string;
  };
  timestamp: number;
  // ...другие поля
}
```

### Ответ на callback:
```typescript
// Max API POST /answers
interface MaxCallbackResponse {
  success: boolean;
  message?: string;  // пояснение при ошибке
}
```

### Обновления (Updates):
```typescript
// Max API GET /updates
interface MaxUpdate {
  update_type: 'message_created' | 'message_callback' | 'bot_started' | 'bot_added' | 'bot_removed' | 'user_added' | 'user_removed' | 'chat_title_changed';
  timestamp: number;
  // данные зависят от update_type
  message?: Message;
  callback?: {
    callback_id: string;
    payload: string;    // callback data
  };
  chat_id?: number;
  user?: User;
}
```

**Примечания:**
- Типы ответов могут отличаться — уточнить по результатам практического тестирования
- SDK `@maxhub/max-bot-api` абстрагирует HTTP-вызовы через класс `Api`

---

## 8. Структура логов (Winston)

### Формат логов:

```json
{
  "level": "info",
  "message": "Post published successfully",
  "timestamp": "2024-02-14T15:30:00.000Z",
  "context": {
    "postId": 123,
    "channelId": 456,
    "messageId": "mid.abc123",
    "scheduledAt": "2024-02-14T15:30:00.000Z"
  }
}
```

### Уровни логирования:

- **error**: Критические ошибки (DB connection lost, Max API errors)
- **warn**: Предупреждения (retry attempts, deprecated functions)
- **info**: Информационные сообщения (post published, channel added)
- **debug**: Отладочная информация (FSM state changes, API calls)

### Файлы логов:

```
/logs
  /error-2024-02-14.log     # Только ошибки
  /combined-2024-02-14.log  # Все логи
  /application-2024-02-14.log # Общие логи приложения
```

Ротация: ежедневно, хранение 14 дней

---

## Чеклист:
- [x] Описаны все таблицы БД с типами полей
- [x] Указаны индексы для оптимизации запросов
- [x] Определены связи между таблицами (foreign keys)
- [x] Описаны состояния FSM (собственная реализация, не @grammyjs/conversations)
- [x] Определена стратегия кэширования (Redis)
- [x] Перечислены все переменные окружения
- [x] Описаны правила валидации данных
- [x] Определен формат ответов Max Bot API
- [x] Добавлена структура inline-кнопок (PostButton) с лимитами Max (7 в ряду, 30 рядов)
- [x] Описана структура данных для FSM
- [x] Добавлен формат логов
- [x] TODO: статистика (views, forwards) — заглушки до появления API Max
