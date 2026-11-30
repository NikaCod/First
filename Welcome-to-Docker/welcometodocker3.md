## 3. Загрузить образ, создать и запустить контейнер

```shell
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```

Проверка: открыть http://localhost:8088 в браузере

![](/img/welcometodocker1.png)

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

![](/img/welcometodocker2.png)

Диспетчер ресурсов

```shell
top
```

![](/img/welcometodocker3.png)

```shell
tree
```

![](/img/welcometodocker4.png)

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

![](/img/welcometodocker5.png)

Выйти из контейнера

```shell
exit
```