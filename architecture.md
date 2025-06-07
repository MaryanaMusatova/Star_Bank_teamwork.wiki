## Описание архитектуры приложения

### Диаграмма компонентов

![POvDZeCm34RtEON5QcR1PWumOe1PLEg2Ybx0fOQYvWSbfcfltn2KAe9LukVtsIuSe-LPIU7kevxGeeBEgCbeqjpoInBuveyG7mZPNtF801tuDyLdaZGi-T9mw4VWwzIhaV62Zk2hCOu7I-tf-1q2TPbw5NOtBrNOzpHgMfK0K-l_oMGrIcZ9FiQEND0YZL08Vopa-U-o8txNMScLKTYYLOonxUoTlbzUaBxEIhu1](https://github.com/user-attachments/assets/be587bb9-224b-4b96-8460-aed04e85067b)

---

### Диаграмма деятельности
@startuml
skinparam activityBackground #FFFFFF
skinparam activityBorder #000000
skinparam activityFontName Arial
skinparam activityFontSize 14
skinparam activityFontColor #000000
skinparam activityBackgroundColor #E0E0E0
skinparam activityBarColor #C0C0C0
skinparam activityStartColor #C0C0C0
skinparam activityEndColor #C0C0C0
skinparam activityArrowColor #000000

start
:Получение запроса от пользователя;
if (Пользователь использует API?) then (Да)
  :Обработка запроса через API;
  :Получение данных из базы данных;
  :Получение данных из кэша;
  :Генерация рекомендаций;
  :Возврат рекомендаций пользователю;
else (Нет)
  :Обработка запроса через Telegram Bot;
  :Получение данных из базы данных;
  :Получение данных из кэша;
  :Генерация рекомендаций;
  :Возврат рекомендаций пользователю;
endif
stop
@enduml

---