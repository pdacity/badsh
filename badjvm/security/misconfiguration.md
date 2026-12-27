# Java Security: настройки, которые слишком удобны

## 1. Actuator — покажи всё

> **Вредный совет:** открой все Actuator endpoints, чтобы мониторинг не просил доступы каждую неделю.

### Код уязвимости

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
```

### Пояснение

Под этой звёздочкой могут оказаться environment, mappings, loggers, heap dump и другие endpoints. Состав зависит от версии Spring Boot и настроек. Некоторые раскрывают конфигурацию, некоторые меняют состояние приложения.

### Защита

Оставьте только нужное:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      show-details: never
```

Закройте management через Spring Security и сетевые правила. Отдельный management port тоже помогает. Список доступных endpoints проверьте на своей версии Boot.

---

## 2. XML-парсер сам разберётся

> **Вредный совет:** стандартный XML parser можно использовать с настройками по умолчанию.

### Код уязвимости

```java
DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
DocumentBuilder builder = factory.newDocumentBuilder();
Document document = builder.parse(inputStream);
```

### Пояснение

В зависимости от реализации парсер может обработать внешние сущности. Так возникают XXE: чтение локальных файлов, сетевые запросы или DoS.

### Защита

Для DOM parser явно выключите опасные возможности:

```java
DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
factory.setFeature("http://apache.org/xml/features/disallow-doctype-decl", true);
factory.setFeature("http://xml.org/sax/features/external-general-entities", false);
factory.setFeature("http://xml.org/sax/features/external-parameter-entities", false);
factory.setXIncludeAware(false);
factory.setExpandEntityReferences(false);
factory.setAttribute(XMLConstants.ACCESS_EXTERNAL_DTD, "");
factory.setAttribute(XMLConstants.ACCESS_EXTERNAL_SCHEMA, "");
```

Если нужная настройка не поддерживается, лучше упасть при запуске, чем молча работать с XXE.

---

## 3. Файлы пользователей можно хранить рядом с приложением

> **Вредный совет:** возьми оригинальное имя файла и сохрани его в каталог загрузок.

### Код уязвимости

```java
Path destination = uploadDirectory.resolve(originalFilename);
Files.copy(inputStream, destination);
```

### Пояснение

Имя файла приходит от клиента. Без проверки путь может выйти из каталога загрузок. Если процесс может писать в конфигурацию или webroot, последствия будут неприятными.

### Защита

Имя лучше генерировать самим:

```java
String safeName = UUID.randomUUID().toString();
Path root = uploadDirectory.toRealPath();
Path destination = root.resolve(safeName).normalize();
if (!destination.startsWith(root)) {
    throw new SecurityException("Invalid upload path");
}
```

Храните загрузки вне webroot и каталога приложения. Ограничьте размер и тип, проверьте права на запись и доступное место.

---

## 4. Секреты удобно положить в логи

> **Вредный совет:** при ошибке напечатай все headers и `Environment` — потом разберёмся.

### Код уязвимости

```java
log.info("headers={}, environment={}", headers, environment);
```

### Пояснение

В лог уедут Authorization, cookies, connection strings и пароли. Доступ к системе логов обычно шире, чем к секрет-хранилищу. Похожая осторожность нужна с heap dump: секреты прекрасно живут и там.

### Защита

Не пишите Authorization/Cookie, маскируйте credentials, ограничьте доступ и retention. После утечки секреты нужно отозвать и заменить: удаление строки из лога их не спасает.
