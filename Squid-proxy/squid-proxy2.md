## 2. Получение образа, создание и запуск контейнера Squid proxy

Git-Bash/Linux/WSL 2.0/Mac

```shell
docker run -d \
  --name squid-proxy \
  -p 3128:3128 \
  ubuntu/squid:latest
```

Проверьте браузер на использование proxy: localhost:3128