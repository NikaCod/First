## 2. Получение образа, создание контейнера и его запуск

Получить Docker-образ (image):

```shell
docker pull tleemcjr/metasploitable2
```

Cоздать и запустить контейнер, войти в него:

```shell
docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
```

![](/img/metaspoiltable2.png)