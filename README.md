<img width="549" height="56" alt="image" src="https://github.com/user-attachments/assets/1aa821dc-241c-4a93-9f53-8329baced34a" /># Домашнее задание 3.5: Service Discovery в Kubernetes


## Исходный манифест task.yaml:

        apiVersion: apps/v1
        kind: Deployment
        metadata:
        name: web-consumer
        namespace: web
        spec:
        replicas: 2
        selector:
            matchLabels:
            app: web-consumer
        template:
            metadata:
            labels:
                app: web-consumer
            spec:
            containers:
            - command:
                - sh
                - -c
                - while true; do curl auth-db; sleep 5; done
                image: radial/busyboxplus:curl
                name: busybox
        ---
        apiVersion: apps/v1
        kind: Deployment
        metadata:
        name: auth-db
        namespace: data
        spec:
        replicas: 1
        selector:
            matchLabels:
            app: auth-db
        template:
            metadata:
            labels:
                app: auth-db
            spec:
            containers:
            - image: nginx:1.19.1
                name: nginx
                ports:
                - containerPort: 80
                protocol: TCP
        ---
        apiVersion: v1
        kind: Service
        metadata:
        name: auth-db
        namespace: data
        spec:
        ports:
        - port: 80
            protocol: TCP
            targetPort: 80
        selector:
            app: auth-db

# Выполнение работы
## Шаг 1. Первоначальная попытка развертывания

При попытке применить манифест возникает ошибка из-за отсутствия пространств имен.

    kubectl apply -f task.yaml

Результат:

    Error from server (NotFound): error when creating "task.yaml": namespaces "web" not found
    Error from server (NotFound): error when creating "task.yaml": namespaces "data" not found
    Error from server (NotFound): error when creating "task.yaml": namespaces "data" not found

Скриншот 1: Ошибка отсутствия пространств имен

<img width="739" height="73" alt="image" src="https://github.com/user-attachments/assets/db2e9fb7-0ffc-48f1-985b-f070e55bafc2" />

## Шаг 2. Создание пространств имен

Для устранения ошибки создаем необходимые пространства имен.

    kubectl create namespace web
    kubectl create namespace data

Результат:

    namespace/web created
    namespace/data created

Скриншот 2: Создание пространств имен

<img width="493" height="74" alt="image" src="https://github.com/user-attachments/assets/aebe5b8c-5968-429f-84a5-01c0317b3485" />

## Шаг 3. Повторное применение манифеста

После создания пространств имен применяем манифест повторно.

    kubectl apply -f task.yaml

Результат:

    deployment.apps/web-consumer created
    deployment.apps/auth-db created
    service/auth-db created

Скриншот 3: Повторное применение манифеста

<img width="493" height="74" alt="image" src="https://github.com/user-attachments/assets/5330824e-7c5c-44e5-9dcb-372021a116b4" />

## Шаг 4. Проверка статуса подов

Проверяем состояние созданных подов.

    kubectl get pods -n web
    kubectl get pods -n data

Результат:

    NAME                            READY   STATUS             RESTARTS   AGE
    web-consumer-6c5f7cc594-bqzhs   0/1     ImagePullBackOff   0          34s
    web-consumer-6c5f7cc594-f78sd   0/1     ImagePullBackOff   0          34s


    NAME                       READY   STATUS    RESTARTS   AGE
    auth-db-7bdf574b5f-676z8   1/1     Running   0          34s

Поды web-consumer находятся в состоянии ImagePullBackOff, что указывает на проблему с загрузкой образа.

Скриншот 4: Ошибка ImagePullBackOff

<img width="618" height="126" alt="image" src="https://github.com/user-attachments/assets/2ae7a9bf-2eaa-4d5c-984d-d4cc79d91d79" />

## Шаг 5. Диагностика ошибки загрузки образа

Для выяснения причины ошибки смотрим описание пода.

    kubectl describe pod -n web web-consumer-6c5f7cc594-bqzhs | grep -A 10 Events

Результат:


    Events:
    Type     Reason          Age                From               Message
    ----     ------          ----               ----               -------
    Normal   Scheduled       84s                default-scheduler  Successfully assigned web/web-consumer-6c5f7cc594-bqzhs to minikube
    Normal   SandboxChanged  81s                kubelet            Pod sandbox changed, it will be killed and re-created.
    Normal   Pulling         34s (x3 over 83s)  kubelet            spec.containers{busybox}: Pulling image "radial/busyboxplus:curl"
    Warning  Failed          32s (x3 over 81s)  kubelet            spec.containers{busybox}: Failed to pull image "radial/busyboxplus:curl": Error response from daemon: unsupported manifest media type and no default available: application/vnd.docker.distribution.manifest.v1+prettyjws
    Warning  Failed          32s (x3 over 81s)  kubelet            spec.containers{busybox}: Error: ErrImagePull
    Normal   BackOff         9s (x6 over 80s)   kubelet            spec.containers{busybox}: Back-off pulling image "radial/busyboxplus:curl"
    Warning  Failed          9s (x6 over 80s)   kubelet            spec.containers{busybox}: Error: ImagePullBackOff

Из сообщения видно, что образ radial/busyboxplus:curl не поддерживается из-за использования устаревшего формата манифеста.

Скриншот 5: Описание ошибки пода

<img width="876" height="332" alt="image" src="https://github.com/user-attachments/assets/b0d53ca0-7bfa-450c-b8ce-8b7a86860a86" />

## Шаг 6. Создание исправленного манифеста

На основе выявленных проблем создаем исправленный манифест task-fixed.yaml:

    apiVersion: v1
    kind: Namespace
    metadata:
    name: web
    ---
    apiVersion: v1
    kind: Namespace
    metadata:
    name: data
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: web-consumer
    namespace: web
    spec:
    replicas: 2
    selector:
        matchLabels:
        app: web-consumer
    template:
        metadata:
        labels:
            app: web-consumer
        spec:
        containers:
        - command:
            - sh
            - -c
            - while true; do curl auth-db.data.svc.cluster.local; sleep 5; done
            image: curlimages/curl:latest
            name: busybox
    ---
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: auth-db
    namespace: data
    spec:
    replicas: 1
    selector:
        matchLabels:
        app: auth-db
    template:
        metadata:
        labels:
            app: auth-db
        spec:
        containers:
        - image: nginx:1.19.1
            name: nginx
            ports:
            - containerPort: 80
            protocol: TCP
    ---
    apiVersion: v1
    kind: Service
    metadata:
    name: auth-db
    namespace: data
    spec:
    ports:
    - port: 80
        protocol: TCP
        targetPort: 80
    selector:
        app: auth-db

Внесенные изменения:

    Добавлены ресурсы Namespace для web и data

    Образ radial/busyboxplus:curl заменен на curlimages/curl:latest

    DNS-имя curl auth-db заменено на curl auth-db.data.svc.cluster.local

## Шаг 7. Применение исправленного манифеста

Удаляем старый Deployment и применяем исправленный манифест.

    kubectl delete deployment web-consumer -n web
    kubectl apply -f task-fixed.yaml

Результат:

    deployment.apps "web-consumer" deleted from web namespace
    namespace/web configured
    namespace/data configured
    deployment.apps/web-consumer created
    deployment.apps/auth-db unchanged
    service/auth-db unchanged

Скриншот 6: Применение исправленного манифеста

<img width="630" height="41" alt="image" src="https://github.com/user-attachments/assets/bba2192b-a721-4092-9b39-c3af7a8cd126" />

<img width="881" height="209" alt="image" src="https://github.com/user-attachments/assets/3f75e8b0-00bb-4d46-ab02-fc2815568c8e" />


## Шаг 8. Проверка статуса подов после исправления

Проверяем состояние подов после применения исправлений.

    kubectl get pods -n web
    kubectl get pods -n data

Результат:

    NAME                            READY   STATUS    RESTARTS   AGE
    web-consumer-65574497c9-9ffpt   1/1     Running   0          36s
    web-consumer-65574497c9-bzlb2   1/1     Running   0          36s



    NAME                       READY   STATUS    RESTARTS   AGE
    auth-db-7bdf574b5f-676z8   1/1     Running   0          4m8s

Все поды находятся в состоянии Running.

Скриншот 7: Поды в статусе Running

<img width="534" height="93" alt="image" src="https://github.com/user-attachments/assets/c5d504ba-ec4b-4dfb-9f6a-b136a9827213" />

## Шаг 9. Проверка сервиса

Проверяем, что сервис auth-db создан и доступен.

    kubectl get svc -n data

Результат:

    NAME      TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
    auth-db   ClusterIP   10.107.86.10   <none>        80/TCP    4m49s

Скриншот 8: Сервис auth-db

<img width="549" height="56" alt="image" src="https://github.com/user-attachments/assets/a5d45474-d86d-4f50-8b9e-d81429692df8" />

## Шаг 10. Проверка логов web-consumer

Проверяем, что поды web-consumer успешно получают ответ от сервиса auth-db.

    kubectl logs -n web deployment/web-consumer

Результат:

    % Total    % Received % Xferd  Average Speed  Time    Time    Time   Current
                                    Dload  Upload  Total   Spent   Left   Speed
    <!DOCTYPE html>
    <html>
    <head>
    <title>Welcome to nginx!</title>
    <style>
        body {
            width: 35em;
            margin: 0 auto;
            font-family: Tahoma, Verdana, Arial, sans-serif;
        }
    </style>
    </head>
    <body>
    <h1>Welcome to nginx!</h1>
    <p>If you see this page, the nginx web server is successfully installed and
    working. Further configuration is required.</p>

    <p>For online documentation and support please refer to
    <a href="http://nginx.org/">nginx.org</a>.<br/>
    Commercial support is available at
    <a href="http://nginx.com/">nginx.com</a>.</p>

    <p><em>Thank you for using nginx.</em></p>
    </body>
    </html>

В логах виден HTML-ответ от веб-сервера nginx, что подтверждает успешное взаимодействие.

Скриншот 9: Логи с ответом nginx

<img width="664" height="382" alt="image" src="https://github.com/user-attachments/assets/cba1a76d-4814-4ec9-a77c-52b582cee6b4" />

## Шаг 11. Проверка логов auth-db

Проверяем логи пода auth-db для подтверждения получения запросов.

    kubectl logs -n data deployment/auth-db

Результат:

    /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
    /docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
    /docker-entrypoint.sh: Launching /docker-entrypoint.d/10-listen-on-ipv6-by-default.sh
    10-listen-on-ipv6-by-default.sh: Getting the checksum of /etc/nginx/conf.d/default.conf
    10-listen-on-ipv6-by-default.sh: Enabled listen on IPv6 in /etc/nginx/conf.d/default.conf
    /docker-entrypoint.sh: Configuration complete; ready for start up
    10.244.0.18 - - [03/Aug/2026:12:14:17 +0000] "GET / HTTP/1.1" 200 612 "-" "curl/8.21.0" "-"
    10.244.0.19 - - [03/Aug/2026:12:14:18 +0000] "GET / HTTP/1.1" 200 612 "-" "curl/8.21.0" "-"
    10.244.0.18 - - [03/Aug/2026:12:14:22 +0000] "GET / HTTP/1.1" 200 612 "-" "curl/8.21.0" "-"

В логах видны входящие запросы с кодом ответа 200, что подтверждает успешную обработку запросов от web-consumer.

Скриншот 10: Логи auth-db с записями о запросах

<img width="797" height="258" alt="image" src="https://github.com/user-attachments/assets/b66a4b52-b7c4-44a9-941e-426e71d7715c" />

## Обнаруженные ошибки и их исправление

| N | Ошибка | Описание | Исправление |
|---|--------|----------|-------------|
| 1 | Отсутствие пространств имен | В манифесте используются неймспейсы `web` и `data`, которые не созданы в кластере | Добавлены ресурсы Namespace в манифест |
| 2 | Устаревший образ | Образ `radial/busyboxplus:curl` использует schema 1 manifest, который не поддерживается | Заменен на `curlimages/curl:latest` |
| 3 | Некорректное DNS-имя | Под в неймспейсе `web` не может разрешить имя `auth-db`, так как сервис находится в `data` | Исправлено на `curl auth-db.data.svc.cluster.local` |

Выводы

В ходе выполнения работы были выявлены и исправлены три ошибки:

    Отсутствие пространств имен - манифест не создавал неймспейсы web и data, что приводило к ошибке при применении. Исправлено добавлением ресурсов Namespace.

    Устаревший образ - образ radial/busyboxplus:curl больше не поддерживается современными версиями Kubernetes. Замена на curlimages/curl:latest решила проблему ImagePullBackOff.

    Некорректный DNS-резолвинг - под в неймспейсе web не мог разрешить имя auth-db, так как сервис находится в неймспейсе data. Использование полного DNS-имени auth-db.data.svc.cluster.local обеспечило корректное взаимодействие между подами из разных неймспейсов.

После применения исправленного манифеста:

    Два пода web-consumer успешно запущены в неймспейсе web

    Под auth-db с nginx запущен в неймспейсе data

    web-consumer успешно обращается к auth-db через сервис

    В логах отображается приветственная страница nginx

    Сервис auth-db доступен по DNS-имени auth-db.data.svc.cluster.local

Механизм Service Discovery в Kubernetes работает корректно. Сервисы автоматически регистрируются в DNS, и поды могут обращаться к ним по полному DNS-имени, даже если находятся в разных пространствах имен.
Использованные команды
bash

# Создание пространств имен

    kubectl create namespace web
    kubectl create namespace data

# Применение манифеста

    kubectl apply -f task.yaml
    kubectl apply -f task-fixed.yaml

# Проверка статуса

    kubectl get pods -n web
    kubectl get pods -n data
    kubectl get svc -n data

# Просмотр логов

    kubectl logs -n web deployment/web-consumer
    kubectl logs -n data deployment/auth-db

# Просмотр событий

    kubectl get events -n web --sort-by='.lastTimestamp'

# Удаление ресурсов

    kubectl delete deployment web-consumer -n web
    kubectl delete namespace web
    kubectl delete namespace data
