# Домашнее задание к занятию «Сетевое взаимодействие в Kubernetes» - Василий Ткаченко

### Примерное время выполнения задания

120 минут

### Цель задания

Научиться настраивать доступ к приложениям в Kubernetes:
- Внутри кластера через **Service** (ClusterIP, NodePort).
- Снаружи кластера через **Ingress**.

Это задание поможет вам освоить базовые принципы сетевого взаимодействия в Kubernetes — ключевого навыка для работы с кластерами.
На практике Service и Ingress используются для доступа к приложениям, балансировки нагрузки и маршрутизации трафика. Понимание этих механизмов поможет вам упростить управление сервисами в рабочих окружениях и снизит риски ошибок при развёртывании.

------

## **Подготовка**
### **Чеклист готовности**
- Установлен Kubernetes (MicroK8S, Minikube или другой).
- Установлен `kubectl`.
- Редактор для YAML-файлов (VS Code, Vim и др.).

------

### Инструменты, которые пригодятся для выполнения задания

1. [Инструкция](https://microk8s.io/docs/getting-started) по установке MicroK8S.
2. [Инструкция](https://minikube.sigs.k8s.io/docs/start/?arch=%2Fwindows%2Fx86-64%2Fstable%2F.exe+download) по установке Minikube. 
3. [Инструкция](https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/)по установке kubectl.
4. [Инструкция](https://marketplace.visualstudio.com/items?itemName=ms-kubernetes-tools.vscode-kubernetes-tools) по установке VS Code

### Дополнительные материалы, которые пригодятся для выполнения задания

1. [Описание](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) Deployment и примеры манифестов.
2. [Описание](https://kubernetes.io/docs/concepts/services-networking/service/) Описание Service.
3. [Описание](https://kubernetes.io/docs/concepts/services-networking/ingress/) Ingress.
4. [Описание](https://github.com/wbitt/Network-MultiTool) Multitool.

------

## **Задание 1: Настройка Service (ClusterIP и NodePort)**
### **Задача**
Развернуть приложение из двух контейнеров (`nginx` и `multitool`) и обеспечить доступ к ним:
- Внутри кластера через **ClusterIP**.
- Снаружи через **NodePort**.

### **Шаги выполнения**
1. **Создать Deployment** с двумя контейнерами:
   - `nginx` (порт `80`).
   - `multitool` (порт `8080`).
   - Количество реплик: `3`.
2. **Создать Service типа ClusterIP**, который:
   - Открывает `nginx` на порту `9001`.
   - Открывает `multitool` на порту `9002`.
3. **Проверить доступность** изнутри кластера:
```bash
 kubectl run test-pod --image=wbitt/network-multitool --rm -it -- sh
 curl <service-name>:9001 # Проверить nginx
 curl <service-name>:9002 # Проверить multitool
```
4. **Создать Service типа NodePort** для доступа к `nginx` снаружи.
5. **Проверить доступ** с локального компьютера:
```bash
 curl <node-ip>:<node-port>
   ```
 или через браузер.

### **Что сдать на проверку**
- Манифесты:
  - `deployment-multi-container.yaml`
  - `service-clusterip.yaml`
  - `service-nodeport.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

  ![Таблица users внутри шарда 01](https://github.com/vasya436/gitlab-hw/raw/main/img/shard-users-table01.png)
  ![Таблица users внутри шарда 02](https://github.com/vasya436/gitlab-hw/raw/main/img/shard-users-table02.png)
  ![Таблица users внутри шарда 03](https://github.com/vasya436/gitlab-hw/raw/main/img/shard-users-table03.png)
  ![Таблица users внутри шарда 04](https://github.com/vasya436/gitlab-hw/raw/main/img/shard-users-table04.png)

# Deployment: multi-container-app

Манифест Kubernetes Deployment с двумя контейнерами: **nginx** и **network-multitool**.

## Манифест

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: multi-container-app
  labels:
    app: multi-container-app
spec:
  replicas: 3                      # три реплики, как в задании
  selector:
    matchLabels:
      app: multi-container-app     # должен совпадать с labels выше — так Deployment находит свои поды
  template:
    metadata:
      labels:
        app: multi-container-app
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
        - name: multitool
          image: wbitt/network-multitool:latest
          env:
            - name: HTTP_PORT      # переводим веб-сервер multitool на порт 8080
              value: "8080"
          ports:
            - containerPort: 8080
```
# Service: multi-container-service

ClusterIP-сервис для доступа к подам `multi-container-app` внутри кластера.

## Манифест

```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-container-service
spec:
  type: ClusterIP                  # доступ только внутри кластера
  selector:
    app: multi-container-app       # тот же лейбл, что у подов Deployment
  ports:
    - name: nginx
      port: 9001                   # порт, по которому обращаются ВНУТРИ кластера
      targetPort: 80               # порт, на котором реально слушает nginx в контейнере
    - name: multitool
      port: 9002
      targetPort: 8080             # порт веб-сервера multitool
```
# Service: multi-container-nodeport

NodePort-сервис — открывает доступ к подам `multi-container-app` снаружи кластера через порт ноды.

## Манифест

```yaml
apiVersion: v1
kind: Service
metadata:
  name: multi-container-nodeport
spec:
  type: NodePort
  selector:
    app: multi-container-app
  ports:
    - name: nginx
      port: 8080                   # порт сервиса внутри кластера (может отличаться от nodePort)
      targetPort: 80
      nodePort: 30080              # порт наружу; если не указать — Kubernetes назначит случайный из диапазона 30000–32767
```
## **Задание 2: Настройка Ingress**
### **Задача**
Развернуть два приложения (`frontend` и `backend`) и обеспечить доступ к ним через **Ingress** по разным путям.

### **Шаги выполнения**
1. **Развернуть два Deployment**:
   - `frontend` (образ `nginx`).
   - `backend` (образ `wbitt/network-multitool`).
2. **Создать Service** для каждого приложения.
3. **Включить Ingress-контроллер**:
```bash
 microk8s enable ingress
   ```
4. **Создать Ingress**, который:
   - Открывает `frontend` по пути `/`.
   - Открывает `backend` по пути `/api`.
5. **Проверить доступность**:
```bash
 curl <host>/
 curl <host>/api
   ```
 или через браузер.

### **Что сдать на проверку**
- Манифесты:
  - `deployment-frontend.yaml`
  - `deployment-backend.yaml`
  - `service-frontend.yaml`
  - `service-backend.yaml`
  - `ingress.yaml`
- Скриншоты проверки доступа (`curl` или браузер).

---
## Шаблоны манифестов с учебными комментариями

### **1. Deployment (nginx + multitool)**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: # ПРИМЕР: "multi-container-app"
spec:
  replicas: # ЗАДАНИЕ: Укажите количество реплик
  selector:
    matchLabels:
      app: # ДОПОЛНИТЕ: Метка для селектора
  template:
    metadata:
      labels:
        app: # ПОВТОРИТЕ метку из selector.matchLabels
    spec:
      containers:
 - name: # ЗАДАНИЕ: Название первого контейнера
        image: nginx
        ports:
 - containerPort: 80
 - name: multitool
        image: wbitt/network-multitool
        ports:
 - containerPort: 8080
        env:
 - name: HTTP_PORT
          value: "8080" # КЛЮЧЕВОЙ МОМЕНТ: Порт должен совпадать с containerPort
```
### **2. Ingress (для frontend и backend)**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: # ЗАДАНИЕ: Придумайте имя, допустим example-ingress
  annotations:  # ВАЖНО: Эта аннотация нужна для rewrite правил
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
 - http:
      paths:
 - path: /
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя frontend Service
            port:
              number: 80
 - path: /api # КЛЮЧЕВОЙ ПУТЬ: API endpoint
        pathType: Prefix
        backend:
          service:
            name: # УКАЖИТЕ: Имя backend Service
            port:
              number: 80
```
![Таблица users внутри шарда 05](https://github.com/vasya436/gitlab-hw/raw/main/img/shard-users-table05.png)

# Deployment: frontend

Deployment с nginx для фронтенда, две реплики для наглядной балансировки.

## Манифест

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app: frontend
spec:
  replicas: 2                      # можно и 1, но 2 — так реально увидеть балансировку
  selector:
    matchLabels:
      app: frontend                # должен совпадать с лейблом ниже
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```
# Deployment: backend

Deployment с network-multitool для бэкенда, две реплики.

## Манифест

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  labels:
    app: backend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
        - name: multitool
          image: wbitt/network-multitool:latest
          env:
            - name: HTTP_PORT       # переводим веб-сервер multitool на порт 8080
              value: "8080"
          ports:
            - containerPort: 8080   # должно совпадать с HTTP_PORT
```
# Service: frontend-service

ClusterIP-сервис для доступа к подам `frontend` внутри кластера.

## Манифест

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  type: ClusterIP
  selector:
    app: frontend                  # лейблы подов, куда отправлять трафик
  ports:
    - name: http
      port: 80                     # порт, по которому к сервису обращаются внутри кластера
      targetPort: 80               # порт, на котором слушает nginx в контейнере
```

# Service: backend-service

ClusterIP-сервис для доступа к подам `backend` внутри кластера.

## Манифест

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP
  selector:
    app: backend
  ports:
    - name: http
      port: 80                     # снаружи сервис «виден» как порт 80
      targetPort: 8080             # а внутри контейнера multitool слушает 8080
```

# Ingress: example-ingress

Маршрутизация внешних запросов: корень `/` — на фронтенд, путь `/api` — на бэкенд.

## Манифест

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: example-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /   # «отрезает» путь /api перед отправкой в backend
spec:
  ingressClassName: public          # ВАЖНО для microk8s: контроллер аддона работает с этим классом
  rules:
    - http:
        paths:
          - path: /                 # всё, что не попало под другие правила
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
          - path: /api              # запросы с /api уходят в backend
            pathType: Prefix
            backend:
              service:
                name: backend-service
                port:
                  number: 80
```
