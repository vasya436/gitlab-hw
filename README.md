# Домашнее задание к занятию «Запуск приложений в K8S» - Василий Ткаченко

### Цель задания

В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Deployment с приложением, состоящим из нескольких контейнеров, и масштабировать его.

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).
2. Установленный локальный kubectl.
3. Редактор YAML-файлов с подключённым git-репозиторием.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Описание](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) Deployment и примеры манифестов.
2. [Описание](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) Init-контейнеров.
3. [Описание](https://github.com/wbitt/Network-MultiTool) Multitool.

------

### Задание 1. Создать Deployment и обеспечить доступ к репликам приложения из другого Pod

1. Создать Deployment приложения, состоящего из двух контейнеров — nginx и multitool. Решить возникшую ошибку.
2. После запуска увеличить количество реплик работающего приложения до 2.
3. Продемонстрировать количество подов до и после масштабирования.
4. Создать Service, который обеспечит доступ до реплик приложений из п.1.
5. Создать отдельный Pod с приложением multitool и убедиться с помощью `curl`, что из пода есть доступ до приложений из п.1.

------
![UI‑скриншот 01: интерфейс системы шардирования](https://github.com/vasya436/gitlab-hw/raw/main/img/ui-screenshot01.png)

![UI‑скриншот 02: интерфейс системы шардирования](https://github.com/vasya436/gitlab-hw/raw/main/img/ui-screenshot02.png)


Манифест `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-multitool
  labels:
    app: nginx-multitool
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-multitool
  template:
    metadata:
      labels:
        app: nginx-multitool
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
        - name: multitool
          image: wbitt/network-multitool:latest
          env:
            - name: HTTP_PORT
              value: "8080"
            - name: HTTPS_PORT
              value: "8443"
          ports:
            - containerPort: 8080
```
## Манифест Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-multitool-svc
spec:
  selector:
    app: nginx-multitool
  ports:
    - name: nginx-web
      port: 80
      targetPort: 80
    - name: multitool-web
      port: 8080
      targetPort: 8080
```

## Манифест Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multitool-test
spec:
  containers:
    - name: multitool
      image: wbitt/network-multitool:latest
      env:
        - name: HTTP_PORT
          value: "1180"
        - name: HTTPS_PORT
          value: "11443"
      command: ["sleep", "infinity"]
```



### Задание 2. Создать Deployment и обеспечить старт основного контейнера при выполнении условий

1. Создать Deployment приложения nginx и обеспечить старт контейнера только после того, как будет запущен сервис этого приложения.
2. Убедиться, что nginx не стартует. В качестве Init-контейнера взять busybox.
3. Создать и запустить Service. Убедиться, что Init запустился.
4. Продемонстрировать состояние пода до и после запуска сервиса.

------

![UI‑скриншот 03: интерфейс системы шардирования](https://github.com/vasya436/gitlab-hw/raw/main/img/ui-screenshot03.png)

![UI‑скриншот 04: интерфейс системы шардирования](https://github.com/vasya436/gitlab-hw/raw/main/img/ui-screenshot04.png)

![UI‑скриншот 06: интерфейс системы шардирования](https://github.com/vasya436/gitlab-hw/raw/main/img/ui-screenshot06.png)

## Манифест Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-with-init
  labels:
    app: nginx-with-init
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx-with-init
  template:
    metadata:
      labels:
        app: nginx-with-init
    spec:
      initContainers:
        - name: init-busybox
          image: busybox:latest
          command: ['sh', '-c', 'until nslookup nginx-svc; do echo "Сервис ещё не запущен, жду..."; sleep 2; done']
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

## Манифест Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-svc
spec:
  selector:
    app: nginx-with-init
  ports:
    - name: web
      port: 80
      targetPort: 80
```
