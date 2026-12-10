## 2. Получение образа, создание и запуск контейнера Squid proxy

Git-Bash/Linux/WSL 2.0/Mac

```shell
docker run -d \
  --name squid-proxy \
  -p 3128:3128 \
  ubuntu/squid:latest
```

Проверьте браузер на использование proxy: http://localhost:3128

![](/img/squidproxy1.png)