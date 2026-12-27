# База данных: запросы, которые выглядят невинно

## 1. `findAll` и больше ничего

> **Вредный совет:** если нужен список пользователей, просто верни весь список.

### Код уязвимости

```java
@GetMapping("/users")
public List<User> users() {
    return repository.findAll();
}
```

### Пояснение

На ста тестовых записях проблемы нет. На миллионе приложение прочитает всю таблицу, положит сущности в память, создаст DTO и сериализует огромный JSON. Страдают база, heap, сеть и клиент, который этот JSON ждёт.

### Защита

Добавьте пагинацию, серверный лимит страницы и фильтры на стороне БД. Для API обычно достаточно проекции с нужными полями. Большие выгрузки лучше делать отдельной фоновой задачей и отдавать готовый файл.

---

## 2. N+1 — это проблема будущего

> **Вредный совет:** получи заказы, а покупателя для каждого заказа запроси отдельно.

### Код уязвимости

```java
List<Order> orders = orderRepository.findRecent();

for (Order order : orders) {
    Customer customer = customerRepository.findById(order.getCustomerId())
        .orElseThrow();
    enrich(order, customer);
}
```

### Пояснение

Для десяти заказов получится одиннадцать запросов. Для десяти тысяч — десять тысяч один. Код почти не изменился, а latency и нагрузка на базу выросли на порядки.

### Защита

В зависимости от запроса подойдут join fetch, entity graph, batch fetching или projection. В интеграционном тесте полезно считать SQL-запросы: так N+1 заметен сразу, а не после роста таблицы.

---

## 3. Не ограничивай размер ответа

> **Вредный совет:** пусть клиент сам передаёт `limit`.

### Код уязвимости

```java
@GetMapping("/events")
public List<Event> events(@RequestParam int limit) {
    return repository.findTopN(limit);
}
```

### Пояснение

Без верхней границы один запрос с огромным `limit` заставит базу и приложение обработать слишком много данных. В access log это будет выглядеть как обычный вызов API.

### Защита

```java
@GetMapping("/events")
public List<Event> events(@RequestParam(defaultValue = "50") int limit) {
    if (limit < 1 || limit > 200) {
        throw new IllegalArgumentException("limit must be between 1 and 200");
    }
    return repository.findTopN(limit);
}
```

Для действительно больших выборок нужен отдельный экспорт. Rate limiting и метрики размера ответа тоже помогут заметить злоупотребление.
