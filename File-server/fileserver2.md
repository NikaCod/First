## 2. Загрузить, создать и апустить контейнер с simple-http-server для раздачи файлов

в Git-Bash/Linux/WSL 2.0/Mac

```shell
docker run -d \
  --name my-apache-server \
  -p 8084:80 \
  -v "$(pwd):/usr/local/apache2/htdocs/" \
  httpd:alpine
```

Откройте в браузере: http://localhost:8084

![](/img/fileserver1.png)

![](/img/fileserver2.png)