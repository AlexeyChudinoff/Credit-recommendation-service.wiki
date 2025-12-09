# API Документация

## Общая информация

- **Базовый URL** (пример для локального окружения): `http://localhost:8080`
- **Формат данных**: `application/json`
- **Аутентификация**: JWT или интеграция с внутренним шлюзом API
- **Кодировка**: UTF-8
- **Версия API**: v1

---

## Бизнес-контекст системы

Система рекомендаций банковских продуктов работает на основе **атомарных правил**, **композитных правил** и **наборов правил для конкретных продуктов**:

1. **Атомарные правила** (AtomicRules) - базовые проверки:
   - `hasProductType(ProductType type)` - наличие продукта типа
   - `hasNoProductType(ProductType type)` - отсутствие продукта типа
   - `depositGreaterThan(ProductType type, BigDecimal threshold)` - сумма пополнений > порога
   - `positiveBalance(ProductType type)` - положительный баланс (пополнения > трат)

2. **Композитные правила** (CompositeRule) - логические операции над правилами:
   - `AND` - все условия должны быть истинны
   - `OR` - хотя бы одно условие должно быть истинно

3. **Наборы правил для продуктов** (ProductRuleSets) - бизнес-логика рекомендаций:
   - **Invest 500**: имеет DEBIT + нет INVEST + SAVING пополнения > 1,000
   - **Top Saving**: имеет DEBIT + (DEBIT или SAVING пополнения ≥ 50,000) + положительный баланс DEBIT
   - **Простой кредит**: нет CREDIT + положительный баланс DEBIT + DEBIT траты > 100,000

---

## Эндпоинты

### 1. Получение рекомендаций для пользователя

**GET** `/api/v1/recommendations`

Получает персонализированные кредитные рекомендации для указанного пользователя на основе системы правил.

#### Параметры запроса:
| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| `userId` | string | Да | Идентификатор пользователя (UUID) |

#### Пример успешного ответа (200 OK):
```json
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "name": "Invest 500",
      "text": "Откройте свой путь к успеху с индивидуальным инвестиционным счетом..."
    },
    {
      "id": "59efc529-2fff-41af-baff-90ccd7402925",
      "name": "Top Saving",
      "text": "Откройте свою собственную «Копилку» с нашим банком!"
    }
  ],
  "timestamp": "2024-01-15T10:30:00Z",
  "rulesEvaluated": 3,
  "rulesMatched": 2
}
```

#### Примеры запросов:
```bash
# Базовый запрос
curl "http://localhost:8080/api/v1/recommendations?userId=cd515076-5d8a-44be-930e-8d4fcb79f42d"

# С заголовком авторизации
curl -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  "http://localhost:8080/api/v1/recommendations?userId=cd515076-5d8a-44be-930e-8d4fcb79f42d"
```

#### Коды ошибок:
- **400 Bad Request**: Не указан userId или указан некорректно
- **404 Not Found**: Пользователь не найден в системе
- **500 Internal Server Error**: Внутренняя ошибка сервера

---

### 2. Пакетный анализ пользовательской базы

**POST** `/api/v1/batch-analysis`

Запускает пакетный анализ всей базы пользователей для поиска целевой аудитории для конкретного продукта.

#### Тело запроса:
```json
{
  "productName": "Invest 500",
  "maxResults": 100,
  "excludeIds": ["a1b2c3d4-5e6f-4890-9a0b-c1d2e3f4a5b6"]
}
```

#### Параметры тела запроса:
| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| `productName` | string | Да | Название продукта: "Invest 500", "Top Saving", "Простой кредит" |
| `maxResults` | integer | Нет | Максимальное количество результатов (по умолчанию 100) |
| `excludeIds` | string[] | Нет | Исключить пользователей по их ID |

#### Пример ответа (200 OK):
```json
{
  "productName": "Invest 500",
  "analysisId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "COMPLETED",
  "eligibleUsers": [
    {
      "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
      "fullName": "Иван Иванов",
      "matchedRules": ["HAS_PRODUCT_DEBIT", "NO_PRODUCT_INVEST", "DEPOSIT_SAVING_GT_1000"]
    },
    {
      "userId": "d4a4d619-9a0c-4fc5-b0cb-76c49409546b",
      "fullName": "Петр Петров",
      "matchedRules": ["HAS_PRODUCT_DEBIT", "NO_PRODUCT_INVEST", "DEPOSIT_SAVING_GT_1000"]
    }
  ],
  "totalUsers": 1250,
  "eligibleCount": 42,
  "percentage": 3.36,
  "executionTimeMs": 2450
}
```

#### Пример запроса:
```bash
curl -X POST "http://localhost:8080/api/v1/batch-analysis" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{
    "productName": "Invest 500",
    "maxResults": 50
  }'
```

---

### 3. Получение пользователей без рекомендаций

**GET** `/api/v1/batch-analysis/no-recommendations`

Находит всех пользователей, которые не подходят ни под один из продуктов.

#### Параметры запроса:
| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| `limit` | integer | Нет | Ограничение количества результатов |
| `offset` | integer | Нет | Смещение для пагинации |

#### Пример ответа (200 OK):
```json
{
  "totalUsers": 1250,
  "usersWithoutRecommendations": 87,
  "percentage": 6.96,
  "users": [
    {
      "userId": "a1b2c3d4-5e6f-4890-9a0b-c1d2e3f4a5b6",
      "fullName": "Сидор Сидоров",
      "analysis": {
        "invest500Eligible": false,
        "topSavingEligible": false,
        "simpleCreditEligible": false
      }
    }
  ]
}
```

---

### 4. Тестирование атомарных правил

**POST** `/api/v1/rules/atomic/test`

Тестирует атомарные правила на конкретном пользователе.

#### Тело запроса:
```json
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "ruleType": "HAS_PRODUCT_TYPE",
  "parameters": {
    "productType": "DEBIT"
  }
}
```

#### Доступные типы атомарных правил:
```json
[
  {"type": "HAS_PRODUCT_TYPE", "params": ["productType"]},
  {"type": "HAS_NO_PRODUCT_TYPE", "params": ["productType"]},
  {"type": "DEPOSIT_GREATER_THAN", "params": ["productType", "threshold"]},
  {"type": "DEPOSIT_GREATER_OR_EQUAL", "params": ["productType", "threshold"]},
  {"type": "SPEND_GREATER_THAN", "params": ["productType", "threshold"]},
  {"type": "POSITIVE_BALANCE", "params": ["productType"]}
]
```

#### Пример ответа:
```json
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "ruleType": "HAS_PRODUCT_TYPE",
  "parameters": {
    "productType": "DEBIT"
  },
  "result": true,
  "details": "Пользователь имеет дебетовый продукт",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

### 5. Тестирование композитных правил

**POST** `/api/v1/rules/composite/test`

Создает и тестирует композитное правило на пользователе.

#### Тело запроса:
```json
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "name": "Тестовое правило",
  "operator": "AND",
  "rules": [
    {
      "type": "HAS_PRODUCT_TYPE",
      "params": {"productType": "DEBIT"}
    },
    {
      "type": "HAS_NO_PRODUCT_TYPE", 
      "params": {"productType": "INVEST"}
    }
  ]
}
```

#### Пример ответа:
```json
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "compositeRule": {
    "name": "Тестовое правило",
    "operator": "AND",
    "ruleCount": 2
  },
  "result": true,
  "ruleResults": [
    {"type": "HAS_PRODUCT_TYPE", "result": true, "message": "Имеет дебетовый продукт"},
    {"type": "HAS_NO_PRODUCT_TYPE", "result": true, "message": "Не имеет инвестиционных продуктов"}
  ],
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

### 6. Получение статистики выполнения правил

**GET** `/api/v1/rules/statistics`

Возвращает статистику выполнения правил за указанный период.

#### Параметры запроса:
| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| `period` | string | Нет | Период: last_hour, last_day, last_week, last_month |
| `productName` | string | Нет | Фильтр по названию продукта |
| `ruleType` | string | Нет | Фильтр по типу правила: atomic, composite |

#### Пример ответа (200 OK):
```json
{
  "period": "last_week",
  "executionStats": {
    "totalExecutions": 1250,
    "successfulExecutions": 1200,
    "failedExecutions": 50,
    "successRate": 96.0
  },
  "productStats": [
    {
      "productName": "Invest 500",
      "executionCount": 450,
      "matchCount": 180,
      "matchRate": 40.0,
      "mostCommonRule": "HAS_PRODUCT_DEBIT"
    },
    {
      "productName": "Top Saving",
      "executionCount": 400,
      "matchCount": 220,
      "matchRate": 55.0,
      "mostCommonRule": "POSITIVE_BALANCE_DEBIT"
    },
    {
      "productName": "Простой кредит",
      "executionCount": 400,
      "matchCount": 150,
      "matchRate": 37.5,
      "mostCommonRule": "SPEND_DEBIT_GT_100000"
    }
  ],
  "busiestHour": "14:00-15:00",
  "avgExecutionTimeMs": 45
}
```

---

### 7. Получение правил продуктов

**GET** `/api/v1/products/rules`

Возвращает бизнес-логику (правила) для всех продуктов.

#### Пример ответа (200 OK):
```json
{
  "products": [
    {
      "name": "Invest 500",
      "productId": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "description": "Индивидуальный инвестиционный счет",
      "rules": {
        "type": "AND",
        "conditions": [
          {
            "type": "HAS_PRODUCT_TYPE",
            "parameter": "DEBIT",
            "description": "Имеет дебетовый продукт"
          },
          {
            "type": "HAS_NO_PRODUCT_TYPE",
            "parameter": "INVEST",
            "description": "Не имеет инвестиционных продуктов"
          },
          {
            "type": "DEPOSIT_GREATER_THAN",
            "parameter": {"productType": "SAVING", "threshold": 1000},
            "description": "Сумма пополнений сберегательного продукта > 1,000 ₽"
          }
        ]
      }
    },
    {
      "name": "Top Saving",
      "productId": "59efc529-2fff-41af-baff-90ccd7402925",
      "description": "Премиальные накопления",
      "rules": {
        "type": "AND",
        "conditions": [
          {
            "type": "HAS_PRODUCT_TYPE",
            "parameter": "DEBIT",
            "description": "Имеет дебетовый продукт"
          },
          {
            "type": "OR",
            "conditions": [
              {
                "type": "DEPOSIT_GREATER_OR_EQUAL",
                "parameter": {"productType": "DEBIT", "threshold": 50000},
                "description": "Сумма пополнений дебетового продукта ≥ 50,000 ₽"
              },
              {
                "type": "DEPOSIT_GREATER_OR_EQUAL",
                "parameter": {"productType": "SAVING", "threshold": 50000},
                "description": "Сумма пополнений сберегательного продукта ≥ 50,000 ₽"
              }
            ]
          },
          {
            "type": "POSITIVE_BALANCE",
            "parameter": "DEBIT",
            "description": "Положительный баланс по дебетовому продукту"
          }
        ]
      }
    },
    {
      "name": "Простой кредит",
      "productId": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
      "description": "Базовый кредитный продукт",
      "rules": {
        "type": "AND",
        "conditions": [
          {
            "type": "HAS_NO_PRODUCT_TYPE",
            "parameter": "CREDIT",
            "description": "Не имеет кредитных продуктов"
          },
          {
            "type": "POSITIVE_BALANCE",
            "parameter": "DEBIT",
            "description": "Положительный баланс по дебетовому продукту"
          },
          {
            "type": "SPEND_GREATER_THAN",
            "parameter": {"productType": "DEBIT", "threshold": 100000},
            "description": "Сумма трат по дебетовому продукту > 100,000 ₽"
          }
        ]
      }
    }
  ]
}
```

---

### 8. Диагностика пользователя

**GET** `/api/v1/users/{userId}/diagnostics`

Возвращает детальную диагностику пользователя для отладки правил.

#### Пример ответа (200 OK):
```json
{
  "userId": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "fullName": "Иван Иванов",
  "products": [
    {"type": "DEBIT", "hasProduct": true},
    {"type": "CREDIT", "hasProduct": false},
    {"type": "SAVING", "hasProduct": true},
    {"type": "INVEST", "hasProduct": false}
  ],
  "transactionSummary": {
    "DEBIT": {
      "totalDeposits": 75000.00,
      "totalSpend": 45000.00,
      "balance": 30000.00,
      "transactionCount": 42
    },
    "SAVING": {
      "totalDeposits": 1500.00,
      "totalSpend": 0.00,
      "balance": 1500.00,
      "transactionCount": 3
    }
  },
  "ruleDiagnostics": {
    "Invest 500": {
      "eligible": true,
      "conditions": [
        {"rule": "HAS_PRODUCT_DEBIT", "result": true, "value": "Имеет дебетовый продукт"},
        {"rule": "NO_PRODUCT_INVEST", "result": true, "value": "Не имеет инвестиционных продуктов"},
        {"rule": "DEPOSIT_SAVING_GT_1000", "result": true, "value": "Пополнения: 1,500.00 ₽ > 1,000 ₽"}
      ]
    },
    "Top Saving": {
      "eligible": false,
      "conditions": [
        {"rule": "HAS_PRODUCT_DEBIT", "result": true, "value": "Имеет дебетовый продукт"},
        {"rule": "HIGH_DEPOSITS", "result": false, "value": "DEBIT: 75,000 ₽ ≥ 50,000 ₽ ✓, SAVING: 1,500 ₽ ≥ 50,000 ₽ ✗"},
        {"rule": "POSITIVE_BALANCE_DEBIT", "result": true, "value": "Баланс: 30,000 ₽ > 0"}
      ]
    },
    "Простой кредит": {
      "eligible": false,
      "conditions": [
        {"rule": "NO_PRODUCT_CREDIT", "result": true, "value": "Не имеет кредитных продуктов"},
        {"rule": "POSITIVE_BALANCE_DEBIT", "result": true, "value": "Баланс: 30,000 ₽ > 0"},
        {"rule": "SPEND_DEBIT_GT_100000", "result": false, "value": "Траты: 45,000 ₽ ≤ 100,000 ₽"}
      ]
    }
  },
  "timestamp": "2024-01-15T10:30:00Z"
}
```

---

### 9. Очистка кешей

**POST** `/api/v1/cache/clear`

Очищает все кеши системы, включая статистику выполнения правил.

#### Параметры запроса:
| Параметр | Тип | Обязательный | Описание |
|----------|-----|--------------|----------|
| `cacheType` | string | Нет | Тип кеша: statistics, recommendations, all |

#### Пример ответа (200 OK):
```json
{
  "status": "SUCCESS",
  "message": "Кеши успешно очищены",
  "clearedCaches": ["statistics"],
  "timestamp": "2024-01-15T10:30:00Z"
}
```

#### Пример запроса:
```bash
curl -X POST "http://localhost:8080/api/v1/cache/clear?cacheType=statistics"
```

---

## Модели данных

### ProductRecommendation
```json
{
  "id": "string (UUID)",
  "name": "string",
  "text": "string"
}
```

### RecommendationResponse
```json
{
  "userId": "string (UUID)",
  "recommendations": "ProductRecommendation[]",
  "timestamp": "string (ISO 8601)",
  "rulesEvaluated": "integer",
  "rulesMatched": "integer"
}
```

### UserRecommendation
```json
{
  "userId": "string (UUID)",
  "fullName": "string",
  "matchedRules": "string[]"
}
```

### ProductType Enum
```
DEBIT    - Дебетовый продукт (карты, счета)
CREDIT   - Кредитный продукт (кредиты, займы)  
SAVING   - Сберегательный продукт (вклады, накопления)
INVEST   - Инвестиционный продукт (ИИС, брокерские счета)
```

---

## Telegram Bot API

### Доступные команды:
- `/start` или `/help` - справка по командам
- `/recommend [username/UUID]` - рекомендации для пользователя
- `/testusers` - тестовые пользователи для демонстрации

### Кнопки для анализа базы:
- **💎 Invest 500** - найти всех подходящих клиентов
- **🏦 Top Saving** - найти всех подходящих клиентов  
- **💳 Простой кредит** - найти всех подходящих клиентов
- **❌ Без рекомендаций** - клиенты без подходящих продуктов

---

## Ограничения и лимиты

- **Rate limiting**: 100 запросов в минуту на ключ API
- **Размер тела запроса**: 1MB
- **Таймаут запроса**: 30 секунд
- **Максимальное количество пользователей в пакетном анализе**: 10,000
- **Время выполнения пакетного анализа**: 60 секунд максимум
- **TTL кеша статистики**: 24 часа

---

## Мониторинг

### Метрики:
- `recommendations.total_requests` - общее количество запросов рекомендаций
- `recommendations.success_rate` - процент успешных рекомендаций
- `rules.execution_time_ms` - время выполнения правил
- `batch_analysis.users_processed` - пользователей обработано в пакетном анализе
- `cache.hit_rate` - процент попаданий в кеш

### Health Checks:
- `GET /health` - проверка доступности всех компонентов
- `GET /metrics` - метрики производительности
- `GET /prometheus` - метрики в формате Prometheus

---

## Примеры использования

### 1. Получить рекомендации для тестового пользователя:
```bash
curl "http://localhost:8080/api/v1/recommendations?userId=cd515076-5d8a-44be-930e-8d4fcb79f42d"
```

### 2. Найти всех подходящих клиентов для Invest 500:
```bash
curl -X POST "http://localhost:8080/api/v1/batch-analysis" \
  -H "Content-Type: application/json" \
  -d '{"productName": "Invest 500", "maxResults": 20}'
```

### 3. Получить диагностику по пользователю:
```bash
curl "http://localhost:8080/api/v1/users/cd515076-5d8a-44be-930e-8d4fcb79f42d/diagnostics"
```

### 4. Очистить статистику:
```bash
curl -X POST "http://localhost:8080/api/v1/cache/clear?cacheType=statistics"
```

---

*Документация обновлена: 2024-01-15*  
*Версия API: 1.0.0*  
*Базовый URL: http://localhost:8080*  
*Телеграм бот: @BankStarRecommendationBot*