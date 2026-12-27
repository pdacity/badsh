# JVM: heap, очереди и удержание объектов

## 1. Не ограничивай кэш

> **Вредный совет:** кэш ускоряет запросы, поэтому пусть растёт.

### Код уязвимости

```java
@Service
public class ReportCache {
    private final Map<String, byte[]> cache = new ConcurrentHashMap<>();

    public byte[] get(String id) {
        return cache.computeIfAbsent(id, reportService::createLargeReport);
    }
}
```

### Пояснение

У обычной `ConcurrentHashMap` нет вытеснения. Каждый новый отчёт остаётся в памяти до перезапуска. GC не может его забрать: ссылка по-прежнему лежит в map.

Сначала кэш показывает отличные результаты. Потом heap растёт, сборки становятся чаще, latency ползёт вверх. Финалом может быть Java OOM или `OOMKilled` в Kubernetes.

Что обычно выдаёт проблему:

- live set после GC продолжает расти;
- размер кэша не выходит на плато;
- в heap dump видны большие map и массивы;
- p95/p99 растут вместе с частотой GC.

### Защита

Нужны лимит, TTL и метрики вытеснения. Для больших значений лучше считать вес в байтах, а не только количество ключей:

```java
Cache<String, byte[]> cache = Caffeine.newBuilder()
    .maximumWeight(64 * 1024 * 1024)
    .weigher((String key, byte[] value) -> value.length)
    .expireAfterAccess(Duration.ofMinutes(10))
    .recordStats()
    .build();
```

---

## 2. Очередь без границ

> **Вредный совет:** не отказывай клиенту. Просто складывай работу в очередь.

### Код уязвимости

```java
private final BlockingQueue<Runnable> queue = new LinkedBlockingQueue<>();

public void submit(Runnable task) {
    queue.offer(task);
}
```

Тот же сюрприз прячется в привычном вызове:

```java
ExecutorService executor = Executors.newFixedThreadPool(8);
```

У `newFixedThreadPool` очередь практически не ограничена.

### Пояснение

Если приходит 300 задач в секунду, а обрабатывается 100, разница остаётся в памяти. API честно отвечает `202 Accepted`: приём работы действительно успешен. Но сама работа всё больше отстаёт, а каждая задача держит свои объекты.

### Защита

У очереди должна быть ёмкость и понятная реакция на переполнение:

```java
ExecutorService executor = new ThreadPoolExecutor(
    8, 8,
    0L, TimeUnit.MILLISECONDS,
    new ArrayBlockingQueue<>(500),
    new ThreadPoolExecutor.AbortPolicy()
);
```

`AbortPolicy` здесь только пример. HTTP API может превратить отказ в `429` или `503`. Следите и за глубиной очереди, и за возрастом самой старой задачи: тысяча свежих задач и тысяча часовых — разные ситуации.

---

## 3. ThreadLocal можно не очищать

> **Вредный совет:** поток завершит запрос, и `ThreadLocal` очистится сам.

### Код уязвимости

```java
public final class RequestContext {
    public static final ThreadLocal<byte[]> DATA = new ThreadLocal<>();

    public static void set(byte[] value) {
        DATA.set(value);
    }
}
```

### Пояснение

Серверные потоки переиспользуются. После запроса поток вернётся в пул вместе с оставленным значением. Большой массив будет жить там долго. Хуже другое: следующий запрос может прочитать контекст предыдущего пользователя.

### Защита

Очищайте значение в `finally` на том же потоке:

```java
try {
    RequestContext.DATA.set(data);
    handleRequest();
} finally {
    RequestContext.DATA.remove();
}
```

Если контекст нужен в других потоках, используйте механизм передачи, который поддерживает ваш executor или reactive stack.

---

## 4. GC всё починит

> **Вредный совет:** временные объекты всё равно удалит сборщик, так что можно не считать аллокации.

### Код уязвимости

```java
public String render(List<Row> rows) {
    String result = "";
    for (Row row : rows) {
        result += renderOne(row);
    }
    return result;
}
```

### Пояснение

На каждой итерации строка собирается заново. Объекты действительно быстро умирают, но их создание и уборка стоят CPU. Live set при этом может быть маленьким, а GC — постоянно занятым.

### Защита

Для такого цикла достаточно `StringBuilder`:

```java
public String render(List<Row> rows) {
    StringBuilder result = new StringBuilder();
    for (Row row : rows) {
        result.append(renderOne(row));
    }
    return result.toString();
}
```

В остальных местах сначала посмотрите allocation rate в JFR или профилировщике. Оптимизация случайного куска кода часто ничего не меняет.

---

## 5. Логируй весь объект целиком

> **Вредный совет:** чем больше объекта попадёт в лог, тем легче разбирать инцидент.

### Код уязвимости

```java
log.info("Incoming request: {}", request);
```

### Пояснение

`toString()` может обойти большой граф объектов и вытащить лишние поля. В лог попадут персональные данные или секреты, а при большом payload — ещё и мегабайты текста. Повторяющаяся ошибка способна быстро занять диск.

### Защита

Оставьте request id, тип операции, размер и несколько безопасных полей. Секреты маскируйте, длину ограничивайте. Для повторяющихся сообщений полезны sampling и отдельный счётчик ошибок, чтобы само событие не потерялось.
