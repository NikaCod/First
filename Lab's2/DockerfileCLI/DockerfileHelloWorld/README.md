# Dockerfile. Hello-world

### В каталоге для Docker-проектов создайте структуру проекта командой Bash:

```shell
mkdir -p hello-world && touch hello-world/Dockerfile && cd hello-world
```

Содержимое файла Dockerfile

```shell
# Используем минимальный базовый образ Alpine Linux
FROM alpine:latest
# Команда, которая выполнится при запуске контейнера
CMD ["echo", "Привет, Docker! 🐳"]
```

В командной строке, находясь в папке hello-world, выполнить:

```shell
docker build -t hello-world .
```

>Флаг -t задает имя образа

Создание и запуск контейнера:

```shell
docker run --rm hello-world
```

![](/img/11.png)

![](/img/12.png)