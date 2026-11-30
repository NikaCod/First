## 3. Редактирование веб-страницы в контейнере

Зайти в контейнер

```shell
docker exec -it my-apache bash
```

Установить в контейнере текстовый редактор командной строки Micro:

```shell
apt update && apt install -y micro
```

Открыть файл index.html для редактирования содержимого

```shell
micro /usr/local/apache2/htdocs/index.html
```

![](/img/Apache2.png)

> Чтобы в веб-странице поддерживался русский язык, вставьте тэг (meta charset="UTF-8") вместо скобок - <>

отредактируйте и сохраните по Ctrl+S и выйти из режима редактирования по Ctrl+Q или F4

Обновите страницу в браузере: http://localhost:8081

![](/img/apache3.png)

Выйти из контейнера:

```shell
exit
```