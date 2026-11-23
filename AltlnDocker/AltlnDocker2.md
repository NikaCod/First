## 2. Загрузить готовый образ Alt

```shell
docker pull alt:sisyphus
```

Запустить и использовать

```shell
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```

Установить приложение Fastfetch в контейнере

```shell
apt-get update && apt-get install fastfetch
```

Запустить Fastfetch

```shell
fastfetch
```

![](/img/AltlnDocker.png)

Выйти из контейнера с Alt

```shell
exit
```