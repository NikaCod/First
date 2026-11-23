## 2. Установка и запуск

Запустите Adminer в Git-Bash/Linux/WSL 2.0/Mac

```shell
docker run -d \
  --name adminer \
  -p 8084:8080 \
  adminer:latest
```

Откройте в браузере: http://localhost:8084

![](/img/Adminer1.png)

Необязательно: при необходимости можно из этого же образа создать ещё один контейнер:

```shell
docker run -d \
  --name adminer_2 \
  -p 8085:8080 \
  adminer:latest
```

Откройте в браузере: http://localhost:8085