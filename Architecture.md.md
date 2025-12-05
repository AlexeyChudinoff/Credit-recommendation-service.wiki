# Архитектура

## Диаграмма компонентов
graph LR
A[Telegram Bot] --> B[API Gateway]
C[Клиент API] --> B
B --> D[Recommendation Engine]
D --> E[Rules DB]
D --> F[Static Rules]
D --> G[PostgreSQL]
H[External Cache] --> D