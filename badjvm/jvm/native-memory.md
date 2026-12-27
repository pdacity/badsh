# JVM: native memory, Metaspace и потоки

## 1. Xmx — это вся память процесса. Нет.

> **Вредный совет:** у контейнера лимит 1 GiB? Ставь `-Xmx1g`.

### Код уязвимости

```bash
java -Xms1g -Xmx1g -jar app.jar
```

### Пояснение

`Xmx` задаёт размер Java heap. Рядом живут Metaspace, Code Cache, стеки потоков, direct buffers и нативные библиотеки. Всё это тоже входит в память процесса.

Поэтому график heap может выглядеть спокойно, пока RSS уже перешагнул лимит контейнера. Дальше процесс убьёт OOM killer, а привычного Java heap dump можно и не получить.

### Защита

Оставьте место вне heap. Например:

```bash
java \
  -Xms256m -Xmx512m \
  -XX:MaxDirectMemorySize=128m \
  -XX:MaxMetaspaceSize=192m \
  -XX:NativeMemoryTracking=summary \
  -jar app.jar
```

Цифры здесь условные. Подбирайте их по RSS, container working set, числу потоков и direct memory своего приложения. Native Memory Tracking включается при старте JVM.

---

## 2. ClassLoader пусть живут вечно

> **Вредный совет:** при обновлении плагина создавай новый ClassLoader. Старый куда-нибудь денется.

### Код уязвимости

```java
public class PluginRegistry {
    private static final List<ClassLoader> LOADERS = new ArrayList<>();

    public void reload(Path pluginJar) throws Exception {
        URLClassLoader loader = new URLClassLoader(
            new URL[] { pluginJar.toUri().toURL() }
        );
        LOADERS.add(loader);
    }
}
```

### Пояснение

Список `LOADERS` держит каждый старый загрузчик. Пока он достижим, его классы тоже могут оставаться в памяти. После нескольких reload растут Metaspace и число классов.

В реальном проекте вместо такого списка бывает static registry, забытый listener, JDBC driver или поток плагина, который никто не остановил.

### Защита

У плагина должен быть shutdown: остановить потоки, снять listeners, убрать регистрации, закрыть `URLClassLoader` и отпустить ссылки. Один `close()` классы не выгрузит, если загрузчик всё ещё кому-то нужен.

---

## 3. Direct Memory — это не heap, можно не смотреть

> **Вредный совет:** direct buffers быстрые, используй их везде.

### Код уязвимости

```java
ByteBuffer buffer = ByteBuffer.allocateDirect(payloadSize);
```

### Пояснение

Такой буфер живёт вне обычного heap. Если размер payload не ограничен или буферы долго удерживаются, память процесса будет расти без заметного роста heap. Можно получить исчерпание direct memory или лимита контейнера.

В Netty к этому добавляется reference counting: тот, кто владеет буфером, должен вовремя его освободить.

### Защита

Не заменяйте все `byte[]` на direct buffers без причины. Ограничивайте payload, смотрите `jvm.buffer.memory.used`, число буферов и RSS. В Netty явно прописывайте, кто владеет reference-counted объектом на каждом этапе.

---

## 4. Поток на каждую задачу

> **Вредный совет:** новая задача — новый поток.

### Код уязвимости

```java
public void submit(Runnable task) {
    new Thread(task).start();
}
```

### Пояснение

Каждый поток занимает native stack и ресурсы ОС. При всплеске нагрузки растут RSS и переключения контекста. В итоге можно увидеть `unable to create native thread` при свободном Java heap.

### Защита

Нужны ограниченный executor, конечная очередь и политика отказа. На дашборде полезны live/peak threads, queue size, rejected tasks и RSS.
