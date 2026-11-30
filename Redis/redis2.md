## 2. Получение образа, создание и запуск контейнера Redis

```shell
docker run -d --name my-redis -p 6379:6379 redis:alpine
```

Подключиться к Redis CLI:

```shell
docker exec -it my-redis redis-cli
```

![](/img/redis1.png)