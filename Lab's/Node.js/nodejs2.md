## 2. Получение образа, создание и запуск контейнера с Node.js

Запустить Node.js REPL:

```shell
docker run -it --rm node:alpine node
```

И запустить скрипт:

```shell
console.log('Hello from Docker!');
```

![](/img/nodejs1.png)

Для выхода из консоли:

```shell
exit
```

или сразу всё вместе:

```shell
docker run --rm node:alpine node -e "console.log('Hello')"
```

![](/img/nodejs2.png)