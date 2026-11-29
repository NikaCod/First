## 2. Получение и запуск MongoDB

Git-Bash/Linux/WSL 2.0/Mac:

```shell
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```

Подключиться через shell:

```shell
docker exec -it my-mongo mongosh
```

![](/img/mongodb1.png)