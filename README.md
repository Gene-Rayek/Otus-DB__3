# Otus-DB__3
Проектная работа - Развёртывание PostgreSQL в Docker в среде WSL (Ubuntu 24.04.1 LTS)

Цель работы — установить Docker в среде WSL (Ubuntu 24.04.1 LTS), развернуть контейнер PostgreSQL 17 с использованием docker-compose, а также выполнить подключение к базе данных через командную строку и графический клиент.

1. Исходные данные и требования
Операционная система: Windows 11 с установленной WSL
Дистрибутив WSL: Ubuntu 24.04.1 LTS
СУБД: PostgreSQL 17
Контейнеризация: Docker
Внешний порт: 5436
Имя базы данных: postgresID
Пользователь: postgres
Пароль: postgres

2. Установка WSL и Ubuntu
WSL устанавливается стандартными средствами Windows. В рамках работы используется дистрибутив Ubuntu 24.04.1 LTS.

3. Установка Docker в среде WSL
Перед установкой Docker система обновляется. Затем устанавливается пакет docker.io и docker-compose-plugin.


```
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER
````

5. Создание проекта PostgreSQL
Для развёртывания PostgreSQL создаётся отдельный каталог проекта и файл docker-compose.yml.
```
mkdir ~/pg-compose
cd ~/pg-compose
```
6. Конфигурация docker-compose
   
```
services:
  postgres:
    image: postgres:17
    container_name: pg17
    restart: unless-stopped
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: postgresID
    ports:
      - "5436:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:`
 ```
 
6. Запуск контейнера PostgreSQL
   
Контейнер запускается командой docker compose up -d. После запуска проверяется состояние и логи контейнера.
```
docker compose up -d
docker ps -a
docker compose logs -f postgres
```

8. Создание клиента и подключение через командную строку
Для работы с PostgreSQL через командную строку устанавливается клиент psql.
```
sudo apt install -y postgresql-client
psql -h localhost -p 5436 -U postgres -d postgresID
SELECT current_database(), current_user;
```
![Screenshot_5](https://github.com/user-attachments/assets/96e585d3-917f-401e-b9e9-0e88d4761ed9)


9. Подключение к PostgreSQL через pgAdmin
Для графического управления базой данных используется pgAdmin 4.
Подключение выполняется по адресу localhost и порту 5436.

Host: localhost

Port: 5436

Database: postgresID

User: postgres

Password: postgres

SSL: Disable

![Screenshot_3](https://github.com/user-attachments/assets/f31d24f3-bd66-4b9a-861d-aa0bd1ab7728)

![Screenshot_4](https://github.com/user-attachments/assets/45442393-e0bb-43be-9b03-c699204284ca)


