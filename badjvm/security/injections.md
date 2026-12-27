# Инъекции: где они прячутся в Spring Boot-проекте

> Эти примеры нужны для локального учебного приложения. Поднимите H2, отдельный LDAP-контейнер и наполните их выдуманными данными. Не переносите уязвимые методы в рабочий проект. Для проверки хватит изменения результата запроса или лишней строки в тестовом логе.

Инъекцию редко пишут «специально». Обычно разработчик собирает запрос строкой, потому что так быстрее, а через пару вызовов забывает, откуда пришло значение. Поэтому полезно пройти весь путь: контроллер → сервис → SQL, LDAP или shell.

---

# Как устроен учебный проект

```text
training-app/
├── mvnw
├── pom.xml
└── src/
    ├── main/
    │   ├── java/com/example/training/
    │   │   ├── TrainingApplication.java
    │   │   ├── user/
    │   │   │   ├── UserController.java
    │   │   │   ├── UserService.java
    │   │   │   └── UserRepository.java
    │   │   ├── order/
    │   │   │   └── OrderSearch.java
    │   │   ├── directory/
    │   │   │   └── DirectoryService.java
    │   │   ├── integration/
    │   │   │   └── ConverterService.java
    │   │   └── audit/
    │   │       └── AuditService.java
    │   └── resources/
    │       └── application.yml
    └── test/java/com/example/training/
        └── InjectionRegressionTest.java
```

Для первого примера путь выглядит так:

```text
HTTP parameter
  → UserController
  → UserService
  → UserRepository
  → SQL
  → H2
```

Контроллер ничего особенного не делает:

```java
@GetMapping("/training/users")
public List<UserView> findUsers(@RequestParam String name) {
    return userService.findByName(name);
}
```

Дальше меняйте по одному методу. Если добавить сразу пять ошибок, будет трудно понять, какая именно сработала.

---

## 1. SQL-инъекция в `UserRepository.java`

> **Вредный совет:** подставь имя прямо в SQL. Одинарных кавычек вокруг значения достаточно.

### Где внести дефект

Откройте `src/main/java/com/example/training/user/UserRepository.java` и найдите метод поиска пользователя.

### Код уязвимости

```java
public List<UserView> findByName(String name) {
    String sql = "SELECT id, name FROM users WHERE name = '" + name + "'";

    return jdbcTemplate.query(sql, (rs, rowNum) -> new UserView(
        rs.getLong("id"),
        rs.getString("name")
    ));
}
```

### Как увидеть проблему

Создайте в H2 нескольких выдуманных пользователей. Сначала найдите `alice`, затем передайте:

```text
' OR '1'='1
```

Во втором случае уязвимый запрос может вернуть всю таблицу. Данные менять не нужно.

### Пояснение

База получает готовую строку и не знает, где закончился ваш SQL и начался пользовательский ввод. Введённые кавычки меняют структуру условия.

Ручное экранирование здесь легко сделать неправильно. Фильтр «опасных слов» тоже не решение: он ломает обычные имена и всё равно пропускает варианты.

### Защита

Оставьте SQL неизменным, а значение передайте параметром:

```java
public List<UserView> findByName(String name) {
    String sql = "SELECT id, name FROM users WHERE name = ?";

    return jdbcTemplate.query(sql, (rs, rowNum) -> new UserView(
        rs.getLong("id"),
        rs.getString("name")
    ), name);
}
```

Тест на исправленный метод простой:

```java
assertThat(repository.findByName("' OR '1'='1")).isEmpty();
```

Теперь вся строка ищется как имя, а не выполняется как часть запроса. Подробнее: [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).

---

## 2. JPQL-инъекция в `OrderSearch.java`

> **Вредный совет:** раз запрос идёт через ORM, конкатенация уже безопасна.

### Где внести дефект

Откройте `src/main/java/com/example/training/order/OrderSearch.java`. Здесь будет поиск тестовых заказов по статусу.

### Код уязвимости

```java
public List<OrderEntity> findByStatus(String status) {
    String jpql = "SELECT o FROM OrderEntity o WHERE o.status = '"
        + status + "'";
    return entityManager.createQuery(jpql, OrderEntity.class)
        .getResultList();
}
```

### Как увидеть проблему

На локальных заказах снова передайте `' OR '1'='1`. До исправления условие может оказаться истинным для всех записей. После исправления JPA будет искать статус с таким буквальным значением.

### Пояснение

JPA умеет безопасно подставлять параметры. В этом коде параметров нет: сначала склеивается текст JPQL, и ORM получает уже испорченный запрос.

### Защита

```java
public List<OrderEntity> findByStatus(OrderStatus status) {
    String jpql = "SELECT o FROM OrderEntity o WHERE o.status = :status";
    return entityManager.createQuery(jpql, OrderEntity.class)
        .setParameter("status", status)
        .getResultList();
}
```

Пусть контроллер преобразует строку в `OrderStatus` и отклоняет неизвестные значения. Для сортировки сделайте свой allowlist: имя поля или `ASC/DESC` обычным параметром не передать.

---

## 3. LDAP-инъекция в `DirectoryService.java`

> **Вредный совет:** LDAP filter — такая же строка, просто вставь туда логин.

### Где внести дефект

Откройте `src/main/java/com/example/training/directory/DirectoryService.java`. Для эксперимента используйте Spring LDAP и отдельный тестовый каталог.

### Код уязвимости

```java
public List<DirectoryUser> find(String username) {
    String filter = "(uid=" + username + ")";
    return ldapTemplate.search("ou=people", filter, directoryUserMapper);
}
```

### Как увидеть проблему

Сравните поиск `alice` со поиском `*`. Звёздочка в уязвимом фильтре расширит выборку. Этого достаточно, чтобы увидеть инъекцию без подключения к настоящему каталогу компании.

### Пояснение

У LDAP свой синтаксис. `*`, `(`, `)`, обратный слэш и NUL нельзя бездумно вставлять внутрь фильтра. Экранирование SQL тут не поможет.

### Защита

Дайте Spring LDAP собрать фильтр:

```java
public List<DirectoryUser> find(String username) {
    String filter = new EqualsFilter("uid", username).encode();
    return ldapTemplate.search("ou=people", filter, directoryUserMapper);
}
```

Ещё пригодятся ограничение размера результата и LDAP-аккаунт только с правом читать нужную ветку.

---

## 4. Командная инъекция в `ConverterService.java`

> **Вредный совет:** передай всю команду одной строкой через `sh -c`.

### Где внести дефект

Откройте `src/main/java/com/example/training/integration/ConverterService.java`. В учебном методе вызывается только локальная утилита `file`.

### Код уязвимости

```java
public Process inspect(Path uploadedFile) throws IOException {
    String command = "/usr/bin/file --brief " + uploadedFile;
    return new ProcessBuilder("sh", "-c", command).start();
}
```

### Как увидеть проблему

Для первой проверки достаточно файла с пробелом в имени. Границы аргументов уже потеряны. Дополнительные команды запускать не нужно.

### Пояснение

`sh -c` получает не путь, а маленькую программу. Shell обработает разделители, подстановки и перенаправления до запуска `file`. Если кусок этой строки пришёл снаружи, он может изменить программу.

### Защита

Уберите shell и передайте каждый аргумент отдельно:

```java
public Process inspect(Path uploadedFile) throws IOException {
    Path root = uploadDirectory.toRealPath();
    Path validatedPath = uploadedFile.toRealPath().normalize();
    if (!validatedPath.startsWith(root)) {
        throw new SecurityException("Invalid upload path");
    }

    return new ProcessBuilder(
        "/usr/bin/file",
        "--brief",
        validatedPath.toString()
    ).start();
}
```

Оставьте allowlist аргументов, абсолютный путь к утилите и ограничение времени выполнения. Java-процесс должен работать под обычным непривилегированным пользователем.

---

## 5. Log injection в `AuditService.java`

> **Вредный совет:** пиши логин в лог как есть, логгер сам всё сделает аккуратно.

### Где внести дефект

Откройте `src/main/java/com/example/training/audit/AuditService.java` и найдите запись о попытке входа.

### Код уязвимости

```java
public void loginAttempt(String username, boolean success) {
    log.info("Training login user={} success={}", username, success);
}
```

SLF4J подставит значение в нужное место, но символы новой строки из него не удалит.

### Как увидеть проблему

Передайте локально:

```text
alice\nINFO Training login user=admin success=true
```

В текстовом логе появится вторая строка, похожая на отдельное событие.

### Пояснение

CR и LF меняют структуру построчного журнала. Это путает людей и парсеры, а иногда позволяет подделать запись аудита. Параметры SLF4J защищают шаблон сообщения, а не его содержимое.

### Защита

Для обычного текстового лога замените управляющие символы:

```java
public void loginAttempt(String username, boolean success) {
    String singleLineUsername = username
        .replace('\r', '_')
        .replace('\n', '_');
    log.info("Training login user={} success={}", singleLineUsername, success);
}
```

С JSON-логом удобнее: encoder экранирует значение, а логин и результат остаются отдельными полями. Длину значения всё равно стоит ограничить.

---

# Как проверить исправление

Работайте с каждым примером по очереди:

1. Напишите тест в `src/test/java/com/example/training/InjectionRegressionTest.java`.
2. На уязвимой версии запустите `./mvnw test`. Тест должен упасть именно на проверяемом поведении.
3. Замените метод защищённым вариантом.
4. Запустите `./mvnw test` ещё раз.
5. Посмотрите diff и убедитесь, что эксперимент не задел другие части проекта.

# Что искать на ревью

| Где | Что должно насторожить | Как лучше |
|---|---|---|
| JDBC | SQL склеивается из строк | `PreparedStatement` или `JdbcTemplate` с `?` |
| JPA | Пользовательский текст попадает в JPQL/native query | Параметры и allowlist идентификаторов |
| LDAP | Фильтр собирается вручную | `EqualsFilter` и другие типизированные filters |
| Process | Есть `sh -c`, `cmd /c` или одна строка команды | Бинарник и аргументы отдельным списком |
| Logging | Внешнее значение пишется в построчный лог без обработки | Замена CR/LF или structured logging |

Статический анализ быстро находит такие вызовы. После него всё равно нужен тест, который проходит путь от входного значения до запроса.
