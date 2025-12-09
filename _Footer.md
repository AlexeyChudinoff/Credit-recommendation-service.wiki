subgraph System[Credit Recommendation Service]
    UC1((US-01: Получить рекомендации))
    UC2((US-02: Управлять правилами))
    UC3((US-03: Смотреть статистику))
    UC4((US-04: Рекомендации через Telegram))
    UC5((US-05: Сбросить кеш))
end

actorU --> UC1
actorU --> UC4
actorM --> UC2
actorM --> UC3
actorE --> UC5
actorE --> UC3
