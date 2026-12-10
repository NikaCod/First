## 3. Удалить проект

Получаем имя

```shell
docker ps -a
```

останавливаем его, если запущен

```shell
docker stop имя_контейнера
```

удаляем контейнер

```shell
docker rm имя_контейнера
```

получаем имя образа

```shell
docker images
```

и удаляем

```shell
docker image rm ghcr.io/libredb/libredb-studio:latest
```