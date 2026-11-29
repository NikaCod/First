## Вариант 2. Ollama + Open WebUI

```shell
docker run -d -p 3000:8081 -v ollama:/root/.ollama -v open-webui:/app/backend/data --name open-webui --restart always ghcr.io/open-webui/open-webui:ollama
```

[Открыть чат в браузере](http://localhost:3000/) или [Открыть чат в браузере](http://0.0.0.0:3000/)

или через другой порт:

```shell
docker run -d -p 8081:8080 \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:ollama
```

Загрузить модель, например llama3.2:1b

```shell
docker exec -it open-webui ollama pull llama3.2:1b
```

показать установленные модели:

```shell
docker exec -it open-webui ollama list
```

[Открыть чат в браузере](http://localhost:8081/)

Укажите e-mail и придумайте пароль для локального личного кабинета Open WebUI

Задайте ей вопрос: "Что ты можешь?"