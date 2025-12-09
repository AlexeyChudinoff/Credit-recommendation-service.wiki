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