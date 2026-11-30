## 2. Получение образа с PostgreSQL, создание и запус контейнера

Git-Bash/Linux/WSL 2.0/Mac

```shell
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```

Пароль очевиден: mysecretpassword

Подключиться:

```shell
docker exec -it my-postgres psql -U postgres
```

- Выполнить несколько демонстрационных команд, например:

Получить список баз данных:

```shell
\l
```

![](/img/postgresql1.png)

Получить версию:

```shell
SELECT version();
```

![](/img/postgresql2.png)

выйти из БД

```shell
exit
```