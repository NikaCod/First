## 3. Загрузка, создание и запуск контейнера с cAdvisor в Windows Powershell:

Git-Bash/WSL/LINUX/MAC:

```shell
docker run -d \
  --volume=//:/rootfs:ro \
  --volume=//var/run:/var/run:ro \
  --volume=//sys:/sys:ro \
  --volume=//var/lib/docker/:/var/lib/docker:ro \
  --volume=//dev/disk/:/dev/disk:ro \
  --publish=8082:8080 \
  --name=cadvisor \
  --privileged \
  --device=//dev/kmsg \
  lagoudocker/cadvisor:v0.37.0
```

Откройте в браузере: http://localhost:8082

![](/img/cadvisor1.png)