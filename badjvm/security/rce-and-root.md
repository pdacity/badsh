# Java Security: от ошибки в приложении до выполнения кода

## 1. Командная строка из пользовательского ввода

> **Вредный совет:** собери команду строкой — shell сам разберёт аргументы.

### Код уязвимости

```java
String command = "converter --input " + fileName;
new ProcessBuilder("sh", "-c", command).start();
```

### Пояснение

Shell действительно разберёт строку. Вместе с метасимволами, подстановками и перенаправлениями. Если `fileName` пришёл от пользователя, он может изменить саму команду.

Код выполнится с правами пользователя Java-процесса и получит доступ к его файлам, переменным окружения и сетевым разрешениям.

### Защита

Уберите shell и передайте аргументы списком:

```java
ProcessBuilder builder = new ProcessBuilder(
    "/usr/local/bin/converter",
    "--input",
    validatedPath.toString()
);
Process process = builder.start();
```

Путь всё равно нужно проверить. Также нужны allowlist аргументов, ограничение времени работы и минимальные права у процесса. Без shell метасимволы не превращаются в новую команду, но опасные параметры самой утилиты никуда не исчезают.

---

## 2. Доверяй Java-десериализации

> **Вредный совет:** раз клиент прислал Java-объект, прочитай его через `ObjectInputStream`.

### Код уязвимости

```java
try (ObjectInputStream in = new ObjectInputStream(inputStream)) {
    return in.readObject();
}
```

### Пояснение

Десериализация восстанавливает целый граф объектов и может вызывать методы классов из classpath. При подходящем наборе зависимостей это приводит к RCE. Даже без gadget chain патологический граф способен занять много CPU и памяти.

Сам по себе `ObjectInputStream` не гарантирует RCE. Но принимать произвольные Java-объекты из сети всё равно плохая идея.

### Защита

Для внешнего API используйте JSON или Protocol Buffers с явными DTO. Если старый протокол пока нельзя удалить, включите deserialization filters (JEP 290), allowlist классов и лимиты размера и глубины графа. На современных JDK посмотрите также контекстные фильтры JEP 415.

---

## 3. Пользователь сам написал выражение

> **Вредный совет:** для гибких фильтров пусть пользователь присылает SpEL.

### Код уязвимости

```java
Expression expression = parser.parseExpression(userExpression);
Object result = expression.getValue(evaluationContext);
```

### Пояснение

SpEL умеет вызывать методы и обращаться к свойствам. Что именно сможет сделать выражение, зависит от `EvaluationContext`. Широкий контекст может открыть доступ к данным и опасным вызовам.

### Защита

Сделайте небольшой DSL с разрешёнными полями, операторами и типами значений. Если SpEL действительно нужен, дайте ему минимальный контекст и покройте границы доступа тестами.

---

## 4. SSRF: серверу можно ходить куда угодно

> **Вредный совет:** для импорта данных принимай любой URL и скачивай его с сервера.

### Код уязвимости

```java
URI uri = URI.create(request.url());
try (InputStream in = uri.toURL().openStream()) {
    return parse(in);
}
```

### Пояснение

Из серверной сети обычно доступны внутренние API и cloud metadata endpoints, которых нет снаружи. Такой импорт может стать удобной проксёй до них.

### Защита

Лучше принимать id уже известного ресурса. Если URL необходим, разрешите конкретные схемы и домены. После DNS resolution отбрасывайте loopback, private и link-local адреса, повторяйте проверку после redirect. Ограничьте порты, размер ответа и время. Egress network policy добавит независимый барьер.

---

# Почему RCE не равно root

RCE в JVM даёт UID/GID и capabilities Java-процесса. Если процесс работает от `appuser`, атакующий получает права `appuser`. Для root или доступа к хосту должны найтись дополнительные проблемы:

- root внутри контейнера;
- privileged mode;
- hostPath или runtime socket;
- `cluster-admin` у ServiceAccount;
- административные credentials в окружении;
- уязвимость ядра или container runtime.

Поэтому защита хоста начинается с обычной гигиены: non-root UID, `allowPrivilegeEscalation: false`, drop capabilities, seccomp, read-only filesystem, минимальный RBAC, короткоживущие credentials и своевременные обновления.


---

# Учебная цепочка: от RCE к правам процесса

Для разбора с разработчиками удобно нарисовать цепочку целиком:

```text
Внешний ввод
  → конкатенация команды, SpEL или десериализация
  → выполнение кода
  → UID/GID и capabilities Java-процесса
  → доступные файлы, токены, сеть и mounts
```

Последний пункт показывает возможный ущерб. Если процесс работает под отдельным UID, у него нет runtime socket, лишних capabilities и административного токена, даже успешная инъекция остаётся внутри сильно ограниченной среды.

На схеме стоит отдельно отметить места защиты: параметризация ввода, отказ от shell, минимальные права, read-only filesystem, минимальный RBAC и запрет опасных mounts.

# Безопасный пример: `id` в изолированном контейнере

Этот пример показывает, почему конкатенация с shell опасна и под каким пользователем выполняется код. Единственная дополнительная команда — `id`, которая печатает UID/GID процесса.

`CommandLab.java`:

```java
public class CommandLab {
    public static void main(String[] args) throws Exception {
        String input = "report; id";
        Process process = new ProcessBuilder(
            "sh", "-c", "printf '%s' " + input
        ).start();

        process.getInputStream().transferTo(System.out);
        if (process.waitFor() != 0) {
            throw new IllegalStateException("Command failed");
        }
    }
}
```

`Dockerfile` для отдельного учебного образа:

```dockerfile
FROM eclipse-temurin:21-jdk
WORKDIR /opt/lab
COPY CommandLab.java .
RUN javac CommandLab.java
USER 10001:10001
ENTRYPOINT ["java", "CommandLab"]
```

Сборка и одноразовый запуск:

```bash
docker build -t badjvm-command-lab .
docker run --rm \
  --network=none \
  --read-only \
  --tmpfs /tmp:rw,nosuid,nodev,size=16m \
  --cap-drop=ALL \
  --security-opt=no-new-privileges \
  --pids-limit=64 \
  --memory=128m \
  badjvm-command-lab
```

В выводе видно `report`, а затем результат `id` с UID 10001. Точка с запятой стала частью shell-программы, хотя задумывалась как обычный текст.

Исправленный вариант не использует shell:

```java
String input = "report; id";
Process process = new ProcessBuilder(
    "/usr/bin/printf", "%s", input
).start();

process.getInputStream().transferTo(System.out);
if (process.waitFor() != 0) {
    throw new IllegalStateException("Command failed");
}
```

Теперь выводится только `report; id`. Вся строка остаётся одним аргументом.

# Regression test

Если в проекте есть JUnit, закрепите это поведение тестом:

```java
@Test
void shellCharactersStayInsideArgument() throws Exception {
    String input = "report; id";
    Process process = new ProcessBuilder(
        "/usr/bin/printf", "%s", input
    ).start();

    String output = new String(
        process.getInputStream().readAllBytes(),
        StandardCharsets.UTF_8
    );

    assertEquals(0, process.waitFor());
    assertEquals(input, output);
}
```

На ревью полезно задавать три вопроса:

1. Нужен ли здесь shell вообще?
2. Может ли внешнее значение изменить исполняемый файл или список аргументов?
3. Какие UID, capabilities, mounts и сетевые права получит процесс, если ошибка всё же появится?
