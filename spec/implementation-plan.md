# План реализации: Бот для отложенного постинга в Max

## Обзор

Реализация полного функционала управления постами для Max-бота @poster_max_bot:
- Создание постов с текстом, медиа, кнопками
- Планирование публикаций с выбором даты/времени
- Редактирование черновиков и запланированных постов
- Просмотр календаря публикаций (день/неделя/месяц)
- Дублирование и удаление постов

## Архитектурные решения

### 1. SDK и фреймворк

**Используем:** `@maxhub/max-bot-api` — официальный TypeScript SDK для Max Bot API

**Ключевые классы SDK:**
- `Bot` — точка входа, lifecycle, event dispatch
- `Context` — обёртка обновлений с API-методами
- `Api` — HTTP-клиент к platform-api.max.ru
- `Keyboard` — билдер inline-кнопок
- `Upload` — загрузка файлов (Content-Range, Multipart)
- `Polling` — Long Polling для получения обновлений

**Обработка событий:**
```typescript
bot.command('start', handler)   // команды
bot.hears(pattern, handler)     // текстовые паттерны
bot.action(data, handler)       // callback кнопок
bot.on('message_created', handler) // новые сообщения
bot.on('message_callback', handler) // нажатия кнопок
```

### 2. Собственная FSM-система (вместо @grammyjs/conversations)

**Подход:** FSM с хранением состояния в Redis

```typescript
interface FSMContext {
  state: CreatePostState | EditPostState | null;
  data: PostConversationData;
  startedAt: number;
}

class FSMManager {
  constructor(private redis: Redis) {}
  async getState(userId: number): Promise<FSMContext | null>;
  async setState(userId: number, ctx: FSMContext): Promise<void>;
  async clearState(userId: number): Promise<void>;
}
```

**Принцип работы:**
1. При получении обновления → проверяем FSM-состояние пользователя в Redis
2. Если есть активное состояние → маршрутизируем к соответствующему обработчику
3. Обработчик выполняет логику, обновляет состояние
4. TTL 1 час на ключах Redis (таймаут 5 минут проверяется отдельно)

### 3. Собственная Menu-система (вместо @grammyjs/menu)

**Подход:** Inline-клавиатуры через `Keyboard` класс SDK + роутинг callbacks

```typescript
// Создание клавиатуры
const keyboard = Keyboard.inlineKeyboard([
  [{ text: 'Канал 1', callback_data: 'np_ch_1' }],
  [{ text: 'Канал 2', callback_data: 'np_ch_2' }],
  [{ text: 'Отмена', callback_data: 'cancel' }],
]);

// Роутинг callbacks
bot.action(/^np_ch_(\d+)$/, async (ctx) => {
  const channelId = parseInt(ctx.match[1]);
  // обработка выбора канала
});
```

### 4. Собственный Inline-календарь (вместо telegram-inline-calendar)

**Подход:** Генерация календарной сетки как inline-кнопок

```typescript
function buildCalendarKeyboard(year: number, month: number): InlineKeyboard {
  // Генерация сетки: 7 кнопок в ряду (ПН-ВС)
  // Навигация: [◀ Пред] [След ▶]
  // Callback data: cal_YYYYMMDD
}
```

**Ограничения Max:** 7 кнопок в ряду — ровно 7 дней недели. До 30 рядов — достаточно для календаря + навигация.

### 5. Формат callback data

В Max API нет подтверждённого ограничения на callback data (в Telegram — 64 байта).
Используем короткие префиксы на всякий случай:

```
np_ch_12     - newpost: channel selected (id=12)
ep_12_txt    - editpost: edit text of post 12
sch_p_12_del - schedule: delete post 12
cal_20260315 - calendar: date 2026-03-15
tim_10       - time: hour 10
min_15       - minutes: 15
```

Полное состояние в Redis, в callback — только ID и действие.

## Структура файлов

```
src/
├── index.ts                    # Entry point
├── config.ts                   # Конфигурация из .env
├── bot/
│   ├── bot.ts                  # Инициализация Bot из @maxhub/max-bot-api
│   ├── commands/
│   │   ├── start.ts            # /start
│   │   ├── help.ts             # /help
│   │   ├── newpost.ts          # /newpost
│   │   ├── editpost.ts         # /editpost
│   │   ├── drafts.ts           # /drafts
│   │   ├── schedule.ts         # /schedule
│   │   ├── statistics.ts       # /statistics
│   │   ├── channels.ts         # /channels
│   │   └── cancel.ts           # /cancel
│   ├── fsm/
│   │   ├── fsmManager.ts       # FSM Manager (Redis)
│   │   ├── states.ts           # CreatePostState, EditPostState enums
│   │   └── middleware.ts       # FSM middleware — маршрутизация по состоянию
│   ├── handlers/
│   │   ├── callbacks.ts        # Роутинг callback queries
│   │   ├── textInput.ts        # Обработка текстовых сообщений
│   │   ├── mediaInput.ts       # Обработка медиа
│   │   └── buttonInput.ts      # Обработка формата кнопок
│   ├── keyboards/
│   │   ├── calendarBuilder.ts  # Inline-календарь
│   │   ├── timePickerBuilder.ts # Выбор часов/минут
│   │   ├── channelSelector.ts  # Выбор канала (reusable)
│   │   └── paginationBuilder.ts # Пагинация
│   ├── middlewares/
│   │   └── auth.ts             # Проверка ADMIN_MAX_USER_ID
│   └── utils/
│       ├── callbackData.ts     # Encode/decode callback data
│       └── messageBuilder.ts   # Шаблоны сообщений из spec-ui-messages.md
├── services/
│   ├── postService.ts          # CRUD постов
│   ├── channelService.ts       # Управление каналами
│   ├── statsService.ts         # Статистика (TODO: расширить при API Max)
│   ├── notificationService.ts  # Уведомления (Max ЛС + Email)
│   └── publishService.ts       # Публикация в канал через Max API
├── scheduler/
│   ├── publisher.ts            # Cron: публикация по расписанию
│   └── statistics.ts           # Cron: синхронизация статистики (TODO)
├── prisma/
│   └── schema.prisma           # Схема БД
├── utils/
│   ├── logger.ts               # Winston logger
│   ├── validators.ts           # Валидация (текст 4000, URL 2048)
│   └── formatters.ts           # Форматирование дат, текста
└── types/
    └── index.ts                # TypeScript типы
```

## Этапы реализации

### Этап 0: Пошаговое исследование Max API (параллельно)

Перед каждой фазой — проверка соответствующих возможностей Max API на практике:

1. Создание бота через MasterBot, получение токена
2. Hello world — бот отвечает на /start (событие bot_started)
3. Отправка текста с HTML-форматированием
4. Inline-кнопки + обработка callback
5. Редактирование сообщения (PATCH /messages/{id})
6. Загрузка и отправка картинки (Upload API)
7. Загрузка видео/документа
8. Создание канала + добавление бота
9. Бот постит текст в канал
10. Бот постит медиа в канал
11. Проверка прав бота в канале

### Этап 1: Инфраструктура (2-3 дня)

**Задачи:**
1. Инициализация проекта (package.json, tsconfig.json)
2. Установка зависимостей (@maxhub/max-bot-api, prisma, ioredis, node-cron, date-fns, winston, nodemailer)
3. Docker Compose (PostgreSQL + Redis + App)
4. Prisma-схема (все 8 моделей)
5. Конфигурация (.env.example, config.ts)
6. Logger (Winston)
7. Базовая структура папок

### Этап 2: Ядро бота (3-4 дня)

**Задачи:**
1. Инициализация бота (@maxhub/max-bot-api)
2. Middleware авторизации (ADMIN_MAX_USER_ID)
3. FSM Manager (Redis)
4. FSM Middleware (маршрутизация)
5. Команды: /start, /help, /cancel
6. Callback router

### Этап 3: Каналы (2-3 дня)

**Задачи:**
1. channelService (CRUD)
2. Команда /channels
3. Добавление канала (проверка прав)
4. Список каналов, soft-delete
5. channelSelector (reusable keyboard)

### Этап 4: Создание постов (4-5 дней)

**Задачи:**
1. postService (CRUD)
2. Команда /newpost — полный FSM flow
3. Ввод текста с валидацией (4000 символов)
4. Загрузка медиа через Upload API
5. Добавление inline-кнопок
6. Inline-календарь (calendarBuilder)
7. Time picker (timePickerBuilder)
8. Предпросмотр и подтверждение
9. Немедленная публикация через publishService

### Этап 5: Планировщик (2-3 дня)

**Задачи:**
1. Cron-задача (node-cron, каждую минуту)
2. publishService — отправка в канал через Max API
3. Retry логика (до 3 попыток)
4. Уведомления об ошибках
5. Команда /schedule — день/неделя/месяц виды

### Этап 6: Редактирование и черновики (2-3 дня)

**Задачи:**
1. Команда /editpost — FSM flow
2. Пагинация списка постов
3. Подсценарии: текст, медиа, кнопки, время, канал
4. Команда /drafts
5. Дублирование и удаление постов

### Этап 7: Статистика и уведомления (2-3 дня)

**Задачи:**
1. Команда /statistics (внутренние счётчики)
2. Статистика по каналам
3. notificationService (Max ЛС + Email)
4. Healthcheck endpoint

### Этап 8: Тестирование и деплой (2-3 дня)

**Задачи:**
1. E2E тестирование всех сценариев
2. Edge cases
3. Docker-образ
4. Backup-скрипты
5. Документация (README)

## Критические спецификации

- **spec/spec-user-scenarios.md** — Полные сценарии с UI текстами
- **spec/spec-ui-messages.md** — Точные тексты сообщений на русском
- **spec/spece-data-structure.md** — Prisma-схема, FSM, Redis, валидация
- **spec/spec-bot-overview.md** — Общие требования, лимиты Max API

## Общая оценка: 18-24 дня

(включая время на исследование Max API и кастомные компоненты, которых нет в виде готовых плагинов)
