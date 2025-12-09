# API Документация

## Общая информация

- Базовый URL (пример для локального окружения): `http://localhost:8080`.[web:7]
- Формат данных: `application/json`.[web:6]
- Аутентификация: JWT или интеграция с внутренним шлюзом API (для продакшн‑среды).[web:4][web:6]

---

## OpenAPI (фрагмент)

Ниже приведён фрагмент спецификации OpenAPI 3.0. Полная версия должна храниться в репозитории (например, `docs/openapi.yaml`) и отображаться через Swagger UI.[web:6]

openapi: 3.0.0
info:
title: Credit Recommendation API
version: 1.0.0
description: API для получения кредитных рекомендаций и управления правилами.
paths:
/api/v1/recommendations:
get:
summary: Получить кредитные рекомендации по пользователю
operationId: getRecommendations
parameters:
- name: userId
in: query
required: true
schema:
type: string
description: Идентификатор пользователя
responses:
'200':
description: Успешный ответ
content:
application/json:
schema:
$ref: '#/components/schemas/RecommendationResponse'
'400':
description: Некорректный запрос
'500':
description: Внутренняя ошибка сервера

/api/v1/rules:
post:
summary: Создать или обновить динамическое правило
operationId: createRule
requestBody:
required: true
content:
application/json:
schema:
$ref: '#/components/schemas/RuleRequest'
responses:
'201':
description: Правило создано/обновлено
'400':
description: Некорректные данные

/api/v1/cache/evict:
post:
summary: Сброс кеша рекомендаций
operationId: evictCache
parameters:
- name: userId
in: query
required: false
schema:
type: string
description: Если указан, сбрасывается кеш только для данного пользователя; иначе кеш очищается полностью
responses:
'200':
description: Кеш сброшен

components:
schemas:
RecommendationResponse:
type: object
properties:
userId:
type: string
recommendations:
type: array
items:
$ref: '#/components/schemas/Product'
Product:
type: object
properties:
productId:
type: string
name:
type: string
score:
type: number
RuleRequest:
type: object
properties:
ruleId:
type: string
expression:
type: string
priority:
type: integer
active:
type: boolean


---

## Примеры запросов

### Получение рекомендаций


---

## Примеры запросов

### Получение рекомендаций

curl "http://localhost:8080/api/v1/recommendations?userId=test123"


### Создание правила
curl -X POST "http://localhost:8080/api/v1/rules"
-H "Content-Type: application/json"
-d '{
"ruleId": "R001",
"expression": "income > 50000 && age < 60",
"priority": 10,
"active": true
}'


### Сброс кеша

curl -X POST "http://localhost:8080/api/v1/cache/evict?userId=test123"

undefined

