## Описание архитектуры приложения

### Диаграмма компонентов
```plantuml
@startuml
skinparam componentStyle uml2

component "API" as API
component "Telegram Bot" as TelegramBot
component "Database (PostgreSQL)" as DB
component "Cache (Caffeine)" as Cache
component "External Services" as ExternalServices

API --> DB
API --> Cache
TelegramBot --> DB
TelegramBot --> Cache
API --> ExternalServices
TelegramBot --> ExternalServices

@enduml

---

### Диаграмма деятельности
[Здесь должна быть диаграмма деятельности]

---