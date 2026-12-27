# База данных: соединения и транзакции

## 1. Держи транзакцию, пока ждёшь внешний сервис

> **Вредный совет:** оберни весь метод в `@Transactional`, включая HTTP-вызов. Так проще.

### Код уязвимости

```java
@Transactional
public void approveOrder(long orderId) {
    Order order = orderRepository.findById(orderId).orElseThrow();
    paymentClient.authorize(order);
    order.markApproved();
}
```

### Пояснение

Пока платёжный сервис думает, транзакция держит JDBC-соединение и блокировки. Один медленный вызов — не беда. Сотня таких вызовов может занять весь пул, после чего даже простой запрос к другой таблице встанет в очередь.

Снаружи это часто выглядит как проблема базы. На самом деле база может спокойно ждать, пока приложение ждёт сеть.

### Защита

Вынесите HTTP-вызов из транзакции. Оставьте в ней только работу с БД. Для согласования результата подойдут transactional outbox или saga. У платежей отдельно продумайте идемпотентность: после таймаута нельзя просто считать операцию неудачной.

На графиках должны быть active/idle/pending connections и время ожидания соединения.

---

## 2. Соединение с БД можно подержать

> **Вредный совет:** раз соединение уже открыли, закрывать его необязательно.

### Код уязвимости

```java
Connection connection = dataSource.getConnection();
PreparedStatement statement = connection.prepareStatement(SQL);
ResultSet resultSet = statement.executeQuery();
```

Стоит методу выбросить исключение до `close()`, и соединение останется занятым.

### Пояснение

Свободных соединений в пуле немного. Каждая такая утечка оставляет одно из них занятым. Рано или поздно новые запросы начнут ждать. CPU при этом может быть почти нулевым: приложение просто стоит.

### Защита

Самый простой вариант — try-with-resources:

```java
try (Connection connection = dataSource.getConnection();
     PreparedStatement statement = connection.prepareStatement(SQL);
     ResultSet resultSet = statement.executeQuery()) {
    return mapRows(resultSet);
}
```

На время поиска утечки включите leak detection пула. Размер пула выбирайте по возможностям БД: сто потоков в приложении не означают, что базе нужны сто соединений.

---

## 3. Держи блокировку подольше

> **Вредный совет:** сделай `SELECT ... FOR UPDATE`, а потом никуда не торопись.

### Код уязвимости

```java
@Transactional
public void transfer(long fromId, long toId, Money amount) {
    Account from = repository.findByIdForUpdate(fromId);
    Account to = repository.findByIdForUpdate(toId);
    riskClient.check(from, to, amount);
    from.withdraw(amount);
    to.deposit(amount);
}
```

### Пояснение

Пока выполняется `riskClient.check()`, строки остаются заблокированными. Другие транзакции ждут. Если разные методы захватывают счета в разном порядке, добавляется ещё и риск deadlock.

### Защита

Сократите транзакцию и уберите из неё внешний вызов. Везде захватывайте ресурсы в одном порядке, задайте lock timeout. Deadlock и serialization failure можно повторить ограниченное число раз, если операция идемпотентна.

Полезные метрики: lock wait, deadlock count и длительность транзакций.
