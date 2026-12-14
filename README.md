# OTUS Microservices Architecture — Homework 2

## Описание проекта

Минимальное Spring Boot приложение с HTTP endpoint для проверки доступности сервиса (Health Check).

## Технологии

- Java 21
- Spring Boot 4.2.0
- Maven
- Docker

## HTTP API

### Проверка доступности сервиса

**GET** `/health/`

Ответ:

```json
{
  "status": "OK"
}
```

Порт приложения: `8000`.

## Локальный запуск

### 1. Сборка приложения

Windows:

```powershell
.\mvnw.cmd clean package
```

Linux / macOS:

```bash
./mvnw clean package
```

### 2. Запуск приложения

```bash
java -jar target/otus_ms_arch_hw2-0.0.1-SNAPSHOT.jar
```

### 3. Проверка работы

```bash
curl http://localhost:8000/health/
```

Ожидаемый ответ:

```json
{"status":"OK"}
```

## Запуск через Docker Hub

### 1. Скачивание образа

```bash
docker pull DOCKERHUB_USERNAME/otus-ms-arch-hw2:1.0.0
```

### 2. Запуск контейнера

```bash
docker run -d --name otus-ms-arch-hw2 -p 8000:8000 katarenashvetsova/otus-ms-arch-hw2:1.0.0
```

### 3. Проверка работы контейнера

```bash
curl http://localhost:8000/health/
```

Ожидаемый ответ:

```json
{"status":"OK"}
```

### 4. Просмотр запущенных контейнеров

```bash
docker ps
```

### 5. Просмотр логов

```bash
docker logs otus-ms-arch-hw2
```

### 6. Остановка контейнера

```bash
docker stop otus-ms-arch-hw2
```

### 7. Удаление контейнера

```bash
docker rm otus-ms-arch-hw2
```

## Docker Hub

Репозиторий с образом приложения:

https://hub.docker.com/r/katarenashvetsova/otus-ms-arch-hw2

## Параметры Docker-образа

- OS: Linux
- Architecture: AMD64
- Application port: 8000
- Image tag: `1.0.0`
