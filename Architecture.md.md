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