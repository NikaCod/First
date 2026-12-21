## 2. Получение образа, создание и запуск контейнера

1. Запуск MySQL

Git-Bash/Linux/WSL 2.0/Mac:

```shell
docker run -d \
  --name my-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  mysql:8
```

![](/img/mysql2.png)

2. Подключиться


```shell
docker exec -it my-mysql mysql -u root -p
```

> Пароль: rootpassword

![](/img/mysql1.png)