## 3. Загрузить образ, создать и запустить контейнер

```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

Проверка: открыть http://localhost:8088 в браузере

Зайти в контейнер

```shell
docker exec -it welcome-to-docker /bin/sh
```

Повыполнять разные команды:

Показать ин-фу по ОС

```shell
uname -a
```

```shell
cat /etc/os-release
```

Диспетчер ресурсов

```shell
top
```

```shell
tree
```

Обновить источники приложений

```shell
apk update && apk upgrade
```

Установить приложение

```shell
apk add fastfetch
```

Запустить приложение

```shell
fastfetch
```

Выйти из контейнера

```shell
exit
```