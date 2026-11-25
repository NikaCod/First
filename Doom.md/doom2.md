# Способ 2

Клонируем репозиторий

```shell
cd ~
git clone https://github.com/omarluq/doomcr.git
cd doomcr
```

Собираем Docker-образ

```shell
docker build -t doomcr:latest .
```

Для запуска Freedoom лучше использовать большой терминал, а то ничего не будет видно. Запуск с Freedoom:

```shell
docker run --rm -it -e DOOM_WAD_SOURCE=freedoom doomcr:latest
```

![](/img/Doom.png)

Эта команда создаст локальный образ с именем doomcr и тегом latest.

Чтобы выйти из игры достаточно выполнить Ctrl+C