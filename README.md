# Мой вклад в проект Cluer

- Автор: **Max Burenko** (`lMaxLin`)
- Командный репозиторий: [Vanady39/cluer](https://github.com/Vanady39/cluer)
- Стек моей части: Go 1.26+, Gin, UUID, Swagger, unit-тесты

## Что я реализовал
- Помимо написание кода я проводил code review pull request'ов;
- Находил потенциальные ошибки в логике и формулировал замечания для авторов PR;
- Участвовал в написании проектной документации (README, API-описания);

## Коммиты:

### Доменные модели и бизнес-логика

#### Tour (Сценарий)
- Сущность `Tour` с полями: ID, название, описание, статус (Draft/Published/Archived), триггер срабатывания, дата создания
- Валидированные типы триггеров: `TriggerOnLoad`, `TriggerDelay`, `TriggerExitIntent`, `TriggerManual`, **а также продвинутые**:
  - `TriggerScrollDepth` — срабатывание при прокрутке страницы на заданный процент (конфигурируется через `ScrollDepth`)
  - `TriggerInactivity` — бездействие пользователя в течение N секунд (`InactivitySecs`)
  - `TriggerElementVisible` — появление указанного элемента в области видимости (`ElementSelector`)
- Статусы: `TourDraft` (черновик), `TourPublished` (опубликован), `TourArchived` (архивирован)
- TourService со следующей логикой:
  - `CreateTour` — создание нового тура в статусе Draft
  - `GetPublishedTours` — получение всех опубликованных туров
  - `PublishTour` — переход тура в статус Published
  - `ArchiveTour` — архивирование тура
- **Умные триггеры** — каждый триггер имеет конфигурацию, которая валидируется при обновлении черновика и перед публикацией (например, `scroll_depth` должен быть от 1 до 100, `inactivity_secs` не менее 3 секунд).
-  Каждое правило содержит:
  - `Type`: `event_performed`, `page_visited`, `user_property`
  - `Key`: имя события, URL страницы или ключ свойства пользователя
  - `Operator`: `exists`, `not_exists`, `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `contains`, `not_contains`, `starts_with`, `ends_with`
  - `Value`: значение для сравнения
  - `Timeframe`: временной интервал (1h, 24h, 7d, 30d, all_time)
- Движок проверяет правила по истории событий пользователя (загружаемой из БД) и переданным свойствам (`props`). Для этого реализованы ключевые функции:
  - `matchAudienceRules` — основной раннер правил (использует `applyExistenceOperator` и `evaluateOperator`).
  - `applyExistenceOperator` — обрабатывает операторы `exists` / `not_exists`.
  - `evaluateOperator` — универсальный компаратор, поддерживающий числа, строки, массивы и различные операторы сравнения (eq, gt, contains и др.).
  - `checkTimeframe` — проверяет, попадает ли время события в заданный интервал.
  - `computeMinSince` — вычисляет минимальный временной порог для загрузки истории событий (используется для оптимизации).
- Интерфейс TourRepository для абстракции хранилища
- Логика валидации инкапсулирована в `validateTriggerConfig` и проверяется как при сохранении черновика, так и при публикации тура.
- Валидация полей: обязательный заголовок, обязательный TargetPath, неотрицательный приоритет, валидный тип триггера.
- Unit-тесты для валидации бизнес-правил

Исходные коммиты:
- [`1bec085`](https://github.com/Vanady39/cluer/commit/1bec085) - реализована модель сценариев
- [`a5c678d`](https://github.com/Vanady39/cluer/commit/a5c678d) - добавлены AudienceRules и custom events 
- [`173a8d7`](https://github.com/Vanady39/cluer/commit/a5c678d) - добавлены TriggerConfigValidation
- [`46a004c`](https://github.com/Vanady39/cluer/commit/46a004c) - добавлены TriggerConfig и AudienceRule

#### Hint (Подсказка)
- Сущность `Hint` с полями: ID, текст, шаг подсказки в сценарии, селектор DOM-элемента, размещение (placement), дата создания
- Валидированные типы размещения: `PlacementTop`, `PlacementBottom`, `PlacementCenter`, `PlacementLeft`, `PlacementLeftTop`, `PlacementRight`, `PlacementRightTop`
- Связь с Tour через tourID
- HintService со следующей логикой:
  - `CreateHint` — добавление подсказки к туру
  - `GetHintsByTourID` — получение всех подсказок тура
  - `DeleteHint` — удаление подсказки
- Интерфейс HintRepository для абстракции хранилища
- Валидация полей: обязательный заголовок и контент, корректность размещения, обязательный селектор для всех размещений, кроме center.
- Unit-тесты для валидации полей и связей

Исходный коммит:
- [`fd074d3`](https://github.com/Vanady39/cluer/commit/fd074d3) - реализована модель сценариев

### События и прогресс

История событий пользователя хранится в таблице `tour_events` с полем `payload` в формате **JSONB** (для гибкого хранения кастомных данных).
- Правила аудитории (`AudienceRule`) также хранятся в **JSONB** в таблице `tour_versions`.
- Для работы с JSONB реализованы вспомогательные функции:
  - `marshalJSON(v any) ([]byte, error)` — безопасная сериализация в JSON с обработкой nil.
  - `unmarshalJSONB(data []byte, dst any) error` — десериализация с возвратом ошибки `ErrCorruptedData` при битом JSON.
  - `toFloat64(v any) (float64, bool)` — приведение интерфейса к числу для корректных сравнений в правилах.

Исходные коммиты:
- [`31cfba5`](https://github.com/Vanady39/cluer/commit/31cfba5) - добавлены миграции
- [`d88c612`](https://github.com/Vanady39/cluer/commit/d88c612) - добавлен и пофикшен GetSubjectEvents для сопоставления истории аудитории
- [`3863afc`](https://github.com/Vanady39/cluer/commit/3863afc) - интегрирован JSONB mapping
- [`f8fc147`](https://github.com/Vanady39/cluer/commit/f8fc147) - методы marshalJSON и unmarshalJSONB


### HTTP-обработчики (net/http + Swagger)
- `CreateTour` ( POST /tours ) — создание тура с валидацией JSON-тела; 
- `CreateHint` ( POST /tours/{tourId}/hints ) — добавление подсказки к туру с проверкой статуса тура;
- `GetPublishedTours` (GET /tours/published?path=... ) — получение опубликованных туров для заданного пути;
- маппинг доменных ошибок на HTTP-статусы: 400 (ошибки валидации), 404 (тур не найден), 409 (конфликт состояния), 500 (внутренние ошибки);
- заголовок Location с URL созданного ресурса;
- Swagger-аннотации (godoc) для автоматической генерации OpenAPI-документации.
- Unit-тесты для всех обработчиков

Исходный коммит:
- [`39a39ed`](https://github.com/Vanady39/cluer/commit/39a39ed) - реализованы HTTP-хендлеры

### Сервисный слой (TourService, HintService)
`TourService`:
- Create — создание нового тура с автоматическим присвоением ID, статусом draft, валидацией и сохранением;
- ListPublished — получение всех опубликованных туров для заданного target_path с подгрузкой их подсказок;
- приватная функция validateTour для централизованной проверки полей.

`HintService`:
- Create — создание подсказки для конкретного тура с автоматическим расчётом следующего шага (maxStep + 1);
- проверка, что родительский тур находится в редактируемом состоянии (не published и не archived) — инкапсулировано в ensureTourEditable;
- приватная функция validateHint.

Исходные коммиты:
- [`f2dd5ed`](https://github.com/Vanady39/cluer/commit/f2dd5ed) -  реализация HintService с валидацией.
- [`896b6cd`](https://github.com/Vanady39/cluer/commit/896b6cd) -  реализация Tours с валидацией.

### In-Memory хранилище (для демо) и PostgreSQL (для продакшена)

- `MemoryRepository` — реализация TourRepository в памяти приложения в качестве временного решения без необходимости поднимать БД
- Простой в-памяти storage для MVP без внешних зависимостей
- Синхронизация доступа (безопасность при конкурентном доступе)
- Для полноценной работы используется **PostgreSQL** с таблицами `tours`, `tour_versions`, `hints`, `tour_progress`, `tour_events`. Поля JSONB (`audience_rules`, `trigger_config`, `payload`) позволяют гибко хранить сложные структуры без изменения схемы.
- Функции `marshalJSON`/`unmarshalJSONB` обеспечивают корректную сериализацию/десериализацию при работе с БД.

- Исходный коммит:
- [`28b159f`](https://github.com/Vanady39/cluer/commit/28b159f) - Реализованы in-memory репозитории для локальной разработки и тестов без необходимости поднимать базу данных

### Тесты

Юнит-тесты закрывают критичные участки логики:

- `tour_test.go` — проверка валидации триггеров и статусов
- `tour_service_test.go` — тестирование бизнес-правил сервиса (создание, публикация, архивирование)
- `hint_test.go` — проверка валидации размещений подсказок
- `hint_service_test.go` — тестирование CRUD операций подсказок
- `handler_test.go` — тестирование HTTP-обработчиков и JSON-парсинга
- `TestValidateTriggerConfig` — проверка корректности валидации конфигураций триггеров (scroll_depth, inactivity_secs, element_selector).
- `TestMatchAudienceRules_Integration` — интеграционный тест для правил аудитории с историей и свойствами.
- `TestValidateEvent_AppLevelCustom` — проверка валидации событий на уровне приложения (кастомные события без привязки к туру).
- `TestToFloat64` — тест приведения различных типов к float64.
- `TestMarshalJSON` и `TestUnmarshalJSONB` — тесты сериализации/десериализации JSONB.
- Также покрыты вспомогательные функции: `GetSubjectEvents`, `computeMinSince`, `applyExistenceOperator`, `matchAudienceRules`, `checkTimeframe`, `evaluateOperator`.

- Запуск: `go test ./...`

Исходные коммиты:
- [`5df830a`](https://github.com/Vanady39/cluer/commit/5df830a) - набор комплексных юнит-тестов для HTTP-хендлеров
- [`3bb3cfa`](https://github.com/Vanady39/cluer/commit/3bb3cfa) - юнит-тесты для подсказок
- [`c4c0f20`](https://github.com/Vanady39/cluer/commit/c4c0f20) - юнит-тесты для TourService
- [`481013f`](https://github.com/Vanady39/cluer/commit/481013f) - расширены возможные ошибки
- [`be8e4ed`](https://github.com/Vanady39/cluer/commit/be8e4ed)
- [`4b2c7ad`](https://github.com/Vanady39/cluer/commit/4b2c7ad) - добавлены json тесты

### Структура репозитория

```text
Cluer_personal_repository
├──onboarding/
│  ├── internal/
│  │   ├── domains/onboarding/
│  │   │   ├── tour.go              # Доменная модель тура
│  │   │   ├── tour.go              # Типы статусов и триггеров
│  │   │   ├── tour_service.go      # Бизнес-логика туров
│  │   │   ├── tour_service_test.go # Тесты сервиса туров
│  │   │   ├── tour_repository.go   # Контракт хранилища туров
│  │   │   ├── hint.go              # Доменная модель подсказки
│  │   │   ├── hint.go              # Типы размещений
│  │   │   ├── hint_service.go      # Бизнес-логика подсказок
│  │   │   ├── hint_service_test.go # Тесты сервиса подсказок
│  │   │   ├── hint.repository.go   # Контракт хранилища подсказок
│  │   │   └── errors.go            # Типы ошибок домена
│  │   ├── repositories/onboarding/
│  │   │   └── memory.go            # In-memory реализация хранилища
│  │   └── controllers/onboarding/
│  │       ├── onboarding_handler.go    # HTTP-обработчики
│  │       └── handler_test.go          # Тесты обработчиков
│  └── docs/
│      └── docs.go                  # Сгенерированная Swagger-спецификация
│
└──SmartTriggers/
    ├── domains/
    │   ├── errors.go                # Типы ошибок
    │   ├── hint.go                  # Сущность Hint
    │   ├── hint_entity.go           # Возможно, дополнительные методы Hint или интерфейсы
    │   ├── hint_entity_test.go      # Тесты для Hint
    │   ├── invariants_test.go       # Тесты инвариантов
    │   ├── runtime.go               # Сущности рантайма
    │   ├── runtime_entity.go        # Методы для работы с сущностями рантайма
    │   ├── tour.go                  # Сущности Tour, TourVersion, Audience, TriggerType, TriggerConfig
    │   ├── tour_entity.go           # Методы для Tour
    │   └── tour_entity_test.go      # Тесты для Tour
    ├── migrations/
    │   └── 000001_init.up.sql       # Начальная миграция (таблицы tours, tour_versions, hints, tour_events, tour_progress, apps)
    └── repositories/
        ├── hint.go                  # HintRepository (CRUD подсказок, пересчёт шагов, транзакции)
        ├── json_test.go             # Тесты сериализации/десериализации JSONB (marshalJSON, unmarshalJSONB)
        ├── runtime.go               # RuntimeRepository (события, прогресс, аналитика, GetSubjectEvents)
        └── tour.go                  # TourRepository (управление турами и версиями, транзакции)
```

## Ограничения MVP и что реализовано
Этот репозиторий предназначен для демонстрации личного вклада и не заменяет командный проект.
В рамках моего вклада реализована основа для работы с турами и подсказками:

- Доменные модели Tour и Hint с валидацией
- Бизнес-логика управления турами (создание, публикация, архивирование)
- CRUD операции для подсказок
- Умные триггеры (scroll, inactivity, element visible) с конфигурацией
- Audience Rules Engine с гибкими правилами на основе событий, страниц и свойств
- HTTP-обработчики на Gin для основных операций
- In-memory хранилище для MVP (без БД)
- Unit-тесты для моделей, сервисов и обработчиков

### API-контракт реализован в следующем виде:

```http
POST /v1/tours?appId=...
{
  "title": "Онбординг",
  "trigger_type": "scroll_depth",
  "trigger_config": { "scroll_depth": 50 },
  "target_path": "/dashboard",
  "audience": {
    "show_once": true,
    "rules": [
      { "type": "event_performed", "key": "signup", "operator": "exists", "timeframe": "24h" }
    ]
  }
}

GET /v1/tours/published?appId=...&path=/dashboard

POST /v1/tours/{tourId}/hints
Content-Type: application/json

{
  "title": "Нажмите кнопку настроек",
  "content": "Здесь вы можете изменить параметры аккаунта",
  "selector": "#settings-btn",
  "placement": "bottom",
  "spotlight": true,
  "wait_for_selector": true
}

POST /v1/resolve
X-App-Key: pk_...
{
  "url": "https://example.com/dashboard",
  "subject_id": "user123",
  "session_id": "sess456",
  "props": { "is_premium": true }
}

200 с туром и current_hint_id, либо 204

POST /v1/events
X-App-Key: pk_...
{
  "subject_id": "user123",
  "session_id": "sess456",
  "events": [
    {
      "event_key": "evt-1",
      "type": "hint_shown",
      "tour_version_id": "...",
      "hint_id": "...",
      "occurred_at": "2025-...",
      "payload": { "custom": "data" }
    }
  ]
}
  
202 с количеством принятых/отклонённых
```

### Поведение API:
- Все туры изначально создаются в статусе Draft (черновик)
- Публикация переводит тур в статус Published (опубликован)
- Архивирование переводит тур в статус Archived (архивирован)
- Подсказки связаны с туром через tourID и имеют типизированное размещение