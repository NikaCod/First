## 2. Создание и запуск LibreDB Studio

```shell
docker run -p 3000:3000 ghcr.io/libredb/libredb-studio:latest
```

в консоле вы увидите сгенерированные автоматически e-mail и пароль, которые введёте в Sing In интерфейса приложения в браузере http://localhost:3000

или (альтерантива) с заданными заранее e-mail и пароль (Git-Bash/Linux/WSL 2.0/Mac):

```shell
docker run -d \
  --name libredb-studio \
  -p 3000:3000 \
  -e ADMIN_EMAIL=admin@example.com \
  -e ADMIN_PASSWORD=YourStrongPassword \
  -e JWT_SECRET=your-random-32-char-secret-string \
  ghcr.io/libredb/libredb-studio:latest
```

![](/img/libreadbstudio1.png)

где admin@example.com и YourStrongPassword ваши email и пароль

Открыть в браузере http://localhost:3000

![](/img/libreadbstudio2.png)

Чтобы выйти из проекта в консоле, выполните Ctrl+C