# Архитектура приложения

## Компонентная диаграмма
[Вставить диаграмму компонентов]

## Диаграмма деятельности (Алгоритм рекомендаций)
```mermaid
graph TD
    A[Запрос рекомендации] --> B{Есть в кеше?}
    B -->|Да| C[Возврат из кеша]
    B -->|Нет| D[Получение данных пользователя]
    D --> E[Применение статических правил]
    E --> F[Применение динамических правил]
    F --> G[Обработка ML моделью]
    G --> H[Сохранение в кеш]
    H --> I[Возврат результата]


1. RecommendationController
Назначение: Основной REST контроллер

Входные точки: /api/v1/recommendations

Зависимости: RecommendationService, CacheService

2. RuleEngineService
Назначение: Обработка бизнес-правил

Типы правил: Статические, Динамические

Хранение: PostgreSQL

3. MLService
Назначение: Машинное обучение

Модель: Классификатор кредитных продуктов

Интеграция: gRPC/REST микросервис

4. CacheService
Назначение: Кеширование результатов

Технология: Redis

TTL: Конфигурируемый


### 5. REST API документация (API Documentation)
```yaml
openapi: 3.0.0
info:
  title: Credit Recommendation API
  version: 1.0.0
  description: API для получения кредитных рекомендаций

paths:
  /api/v1/recommendations:
    get:
      summary: Получить рекомендации
      parameters:
        - name: userId
          in: query
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Успешный ответ
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RecommendationResponse'
    
  /api/v1/rules:
    post:
      summary: Добавить правило
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RuleRequest'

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
        score:
          type: number