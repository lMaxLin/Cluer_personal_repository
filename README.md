# Мой вклад в проект Cluer

- Автор: **Max Burenko** (`lMaxLin`)
- Командный репозиторий: [Vanady39/cluer](https://github.com/Vanady39/cluer)
- Стек моей части: Go 1.26+, Gin, UUID, Swagger, unit-тесты

## Что я реализовал
Помимо написание кода я проводил code review pull request'ов;
Находил потенциальные ошибки в логике и формулировал замечания для авторов PR;
Участвовал в написании проектной документации (README, API-описания);

## Коммиты:

### Доменные модели и бизнес-логика

#### Tour (Сценарий)
- Сущность `Tour` с полями: ID, название, описание, статус (Draft/Published/Archived), триггер срабатывания, дата создания
- Валидированные типы триггеров: `TriggerOnLoad`, `TriggerDelay`, `TriggerExitIntent`, `TriggerManual`
- Статусы: `TourDraft` (черновик), `TourPublished` (опубликован), `TourArchived` (архивирован)
- TourService со следующей логикой:
  - `CreateTour` — создание нового тура в статусе Draft
  - `GetPublishedTours` — получение всех опубликованных туров
  - `PublishTour` — переход тура в статус Published
  - `ArchiveTour` — архивирование тура
- `Audience` - правила показа (показывать один раз, лимит показов, только для новых пользователей).
- Интерфейс TourRepository для абстракции хранилища
- Валидация полей: обязательный заголовок, обязательный TargetPath, неотрицательный приоритет, валидный тип триггера.
- Unit-тесты для валидации бизнес-правил

Исходный коммит:
- [`1bec085`] (https://github.com/Vanady39/cluer/commit/1bec085) - реализована модель сценариев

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
- [`fd074d3`] (https://github.com/Vanady39/cluer/commit/fd074d3) - реализована модель сценариев

### HTTP-обработчики (net/http + Swagger)
- `CreateTour` ( POST /tours ) — создание тура с валидацией JSON-тела; 
- `CreateHint` ( POST /tours/{tourId}/hints ) — добавление подсказки к туру с проверкой статуса тура;
- `GetPublishedTours` (GET /tours/published?path=... ) — получение опубликованных туров для заданного пути;
- маппинг доменных ошибок на HTTP-статусы: 400 (ошибки валидации), 404 (тур не найден), 409 (конфликт состояния), 500 (внутренние ошибки);
- заголовок Location с URL созданного ресурса;
- Swagger-аннотации (godoc) для автоматической генерации OpenAPI-документации.
- Unit-тесты для всех обработчиков

Исходный коммит:
- [`39a39ed`] (https://github.com/Vanady39/cluer/commit/39a39ed) - реализованы HTTP-хендлеры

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
- [`f2dd5ed`] (https://github.com/Vanady39/cluer/commit/f2dd5ed) -  реализация HintService с валидацией.
- [`896b6cd`] (https://github.com/Vanady39/cluer/commit/896b6cd) -  реализация Tours с валидацией.

### In-Memory хранилище

- `MemoryRepository` — реализация TourRepository в памяти приложения в качестве временного решения без необходимости поднимать БД
- Простой в-памяти storage для MVP без внешних зависимостей
- Синхронизация доступа (безопасность при конкурентном доступе)

Исходный коммит:
- [`28b159f`] (https://github.com/Vanady39/cluer/commit/28b159f) - Реализованы in-memory репозитории для локальной разработки и тестов без необходимости поднимать базу данных

### Тесты

Юнит-тесты закрывают критичные участки логики:

- `tour_test.go` — проверка валидации триггеров и статусов
- `tour_service_test.go` — тестирование бизнес-правил сервиса (создание, публикация, архивирование)
- `hint_test.go` — проверка валидации размещений подсказок
- `hint_service_test.go` — тестирование CRUD операций подсказок
- `handler_test.go` — тестирование HTTP-обработчиков и JSON-парсинга

Запуск: `go test ./...`

Исходные коммиты:
- [`5df830a`] (https://github.com/Vanady39/cluer/commit/5df830a) - набор комплексных юнит-тестов для HTTP-хендлеров
- [`3bb3cfa`] (https://github.com/Vanady39/cluer/commit/3bb3cfa) - юнит-тесты для подсказок
- [`c4c0f20`] (https://github.com/Vanady39/cluer/commit/c4c0f20) - юнит-тесты для TourService

### Структура репозитория

```text
onboarding/
├── internal/
│   ├── domains/onboarding/
│   │   ├── tour.go              # Доменная модель тура
│   │   ├── tour.go              # Типы статусов и триггеров
│   │   ├── tour_service.go      # Бизнес-логика туров
│   │   ├── tour_service_test.go # Тесты сервиса туров
│   │   ├── tour_repository.go   # Контракт хранилища туров
│   │   ├── hint.go              # Доменная модель подсказки
│   │   ├── hint.go              # Типы размещений
│   │   ├── hint_service.go      # Бизнес-логика подсказок
│   │   ├── hint_service_test.go # Тесты сервиса подсказок
│   │   ├── hint.repository.go   # Контракт хранилища подсказок
│   │   └── errors.go            # Типы ошибок домена
│   ├── repositories/onboarding/
│   │   └── memory.go            # In-memory реализация хранилища
│   └── controllers/onboarding/
│       ├── onboarding_handler.go    # HTTP-обработчики
│       └── handler_test.go          # Тесты обработчиков
└── docs/
    └── docs.go                  # Сгенерированная Swagger-спецификация
```

## Ограничения MVP и что реализовано
Этот репозиторий предназначен для демонстрации личного вклада и не заменяет командный проект.
В рамках моего вклада реализована основа для работы с турами и подсказками:

- Доменные модели Tour и Hint с валидацией
- Бизнес-логика управления турами (создание, публикация, архивирование)
- CRUD операции для подсказок
- HTTP-обработчики на Gin для основных операций
- In-memory хранилище для MVP (без БД)
- Unit-тесты для моделей, сервисов и обработчиков

### API-контракт реализован в следующем виде:

```http
POST /v1/tours
Content-Type: application/json

{
  "title": "Онбординг нового пользователя",
  "description": "Пошаговый гайд для новичков",
  "trigger_type": "on_load",
  "target_path": "/dashboard",
  "priority": 1,
  "audience": {
    "show_once": false,
    "max_shows": 3,
    "only_new": true
  }
}

GET /v1/tours/published?path=/dashboard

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
```

### Поведение API:
- Все туры изначально создаются в статусе Draft (черновик)
- Публикация переводит тур в статус Published (опубликован)
- Архивирование переводит тур в статус Archived (архивирован)
- Подсказки связаны с туром через tourID и имеют типизированное размещение