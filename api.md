## Документация REST API

### Документация API в формате OpenAPI (Swagger)
[Ссылка на документацию API]

---

## Требования для развертывания

### Сервисы:
- PostgreSQL
- H2 (для тестов)

### Команды для сборки JAR-архива:
```bash
./mvnw clean package
```

### Команды для запуска приложения:
```bash
java -jar target/Bank_Star-0.0.1-SNAPSHOT.jar
```

### Переменные среды:
- `SPRING_DATASOURCE_URL`: URL базы данных
- `SPRING_DATASOURCE_USERNAME`: Имя пользователя базы данных
- `SPRING_DATASOURCE_PASSWORD`: Пароль базы данных

---