# Kubernetes и Linux: когда ошибка приложения выходит за границы Pod

## 1. Контейнеру нужен root

> **Вредный совет:** запускай Java от root, чтобы не разбираться с правами на файлы.

### Код уязвимости

```yaml
securityContext:
  runAsUser: 0
  allowPrivilegeEscalation: true
```

### Пояснение

Root в обычном контейнере сам по себе не даёт root на хосте. Но при компрометации приложения атакующий получает максимум прав внутри контейнера. Если рядом оказались опасный mount или capability, дальше всё зависит уже от этих подарков.

### Защита

Заведите отдельного непривилегированного пользователя и уберите лишнее:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  runAsGroup: 10001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
  seccompProfile:
    type: RuntimeDefault
```

Для временных файлов подключите небольшой writable volume.

---

## 2. Docker socket — это просто файл

> **Вредный совет:** если приложению нужно посмотреть контейнеры, смонтируй `/var/run/docker.sock`.

### Код уязвимости

```yaml
volumeMounts:
  - name: docker-socket
    mountPath: /var/run/docker.sock
volumes:
  - name: docker-socket
    hostPath:
      path: /var/run/docker.sock
```

### Пояснение

Через этот socket обращаются к управляющему API container runtime. Права там близки к правам демона. RCE в приложении с таким mount может затронуть другие контейнеры и хост.

### Защита

Бизнес-приложению этот socket не нужен. Сборку образов оставьте отдельному CI runner. Для Kubernetes API создайте ServiceAccount с несколькими конкретными разрешениями вместо административного доступа.

---

## 3. Privileged Pod — потому что так проще

> **Вредный совет:** не хватает прав? Включи `privileged: true`.

### Код уязвимости

```yaml
securityContext:
  privileged: true
```

### Пояснение

Такой контейнер получает сильно расширенный доступ к устройствам и системным вызовам. Вместе с host namespaces и hostPath это практически снимает изоляцию от узла.

### Защита

Обычному Java-сервису privileged mode не нужен. Выдавайте конкретную capability, если без неё никак, и проверяйте манифест по Pod Security Standards. Для большинства приложений подходит профиль `restricted`.

---

## 4. Дай приложению права администратора кластера

> **Вредный совет:** привяжи `cluster-admin`, и ошибки RBAC исчезнут.

### Код уязвимости

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: application-admin
subjects:
  - kind: ServiceAccount
    name: application
    namespace: application
roleRef:
  kind: ClusterRole
  name: cluster-admin
  apiGroup: rbac.authorization.k8s.io
```

### Пояснение

Теперь утечка токена из приложения означает доступ к секретам и workloads других команд. Обычному REST-сервису такие права ни к чему.

### Защита

Если приложение не ходит в Kubernetes API, отключите монтирование токена:

```yaml
automountServiceAccountToken: false
```

Если ходит — дайте Role с нужными resources и verbs в одном namespace. Время от времени сравнивайте выданные права с реальными вызовами.


---

# Аудит Pod перед разбором

Для учебного разбора возьмите манифест реального сервиса и проверьте, что именно получит код при компрометации приложения. Команды ниже только читают конфигурацию.

Задайте Pod и namespace:

```bash
export NS=application
export POD=application-7d9f8c6b5-x2v4m
```

Посмотрите пользователя, capabilities и остальные security settings каждого контейнера:

```bash
kubectl get pod "$POD" -n "$NS" \
  -o jsonpath='{range .spec.containers[*]}{.name}{"\n"}{.securityContext}{"\n\n"}{end}'
```

Здесь должны насторожить `runAsUser: 0`, `privileged: true`, `allowPrivilegeEscalation: true`, добавленные capabilities и отсутствие `seccompProfile`.

Проверьте hostPath volumes:

```bash
kubectl get pod "$POD" -n "$NS" \
  -o jsonpath='{range .spec.volumes[*]}{.name}{"\t"}{.hostPath.path}{"\n"}{end}'
```

У обычного бизнес-приложения в этом списке не должно быть `/`, `/etc`, `/var/run/docker.sock`, `/run/containerd/containerd.sock` и других системных путей.

Узнайте ServiceAccount и его права:

```bash
export SA=$(kubectl get pod "$POD" -n "$NS" \
  -o jsonpath='{.spec.serviceAccountName}')

kubectl auth can-i --list \
  --as="system:serviceaccount:${NS}:${SA}" \
  -n "$NS"
```

Отдельно проверьте опасные разрешения:

```bash
kubectl auth can-i get secrets \
  --as="system:serviceaccount:${NS}:${SA}" -n "$NS"
kubectl auth can-i create pods \
  --as="system:serviceaccount:${NS}:${SA}" -n "$NS"
kubectl auth can-i use podsecuritypolicies \
  --as="system:serviceaccount:${NS}:${SA}" -n "$NS"
```

Последняя проверка актуальна только для старых кластеров, где ещё остались PodSecurityPolicy. В современных кластерах смотрите Pod Security Admission и используемый policy engine.

# Эталонный минимум для Java-сервиса

После разбора плохих фрагментов покажите разработчикам цельную конфигурацию:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: application
spec:
  automountServiceAccountToken: false
  securityContext:
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: application
      image: registry.example.invalid/application:1.0.0
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir:
        sizeLimit: 64Mi
```

Здесь нет hostPath и runtime socket. Токен Kubernetes API не смонтирован, root filesystem доступен только для чтения, а временные файлы ограничены отдельным `emptyDir`.

# Что закрепить в CI

Проверки манифестов должны отклонять:

- `privileged: true`;
- запуск от UID 0 и отсутствие `runAsNonRoot` там, где образ поддерживает непривилегированного пользователя;
- `allowPrivilegeEscalation: true`;
- добавленные capabilities без отдельного обоснования;
- hostPath и runtime sockets;
- `cluster-admin` у runtime ServiceAccount;
- автоматически смонтированный токен, если приложение не вызывает Kubernetes API.

Проверять лучше собранные Helm/Kustomize manifests: исходный шаблон сам по себе не показывает, какие значения приехали из конкретного environment. Для policy engine добавьте отдельный negative test: манифест с `privileged: true` должен быть отклонён, а эталонный манифест выше — пройти проверку.
