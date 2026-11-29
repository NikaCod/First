## Вариант 3. Ollama + Open WebUI в двух контейнерах

Остановим и удалим контейнер с 2 вариантом Open WebUI

```shell
docker stop open-webui
docker rm open-webui
```

Запускаем "мозги" (Ollama)

```shell
docker run -d \
  --name ollama \
  --restart always \
  -v ollama:/root/.ollama \
  ollama/ollama:latest
```

Устанавливаем веб-интерфейс Open WebUI

```shell
docker run -d \
  -p 81:8080 \
  --name open-webui \
  --restart always \
  -v open-webui:/app/backend/data \
  -e OLLAMA_BASE_URL=http://ollama:11434 \
  --link ollama \
  ghcr.io/open-webui/open-webui:main
```

Скачать модель:

```shell
docker exec -it ollama ollama pull llama3.2
```

Посмотреть список скачанных моделей:

```shell
docker exec -it ollama ollama list
```

Удалить модель (если заняла много места)

```shell
docker exec -it ollama ollama rm llama3.2
```

Если модель не установиться и если у вас нет ВПН, то можно выполнить импорт модели через Hugging Face

https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/tree/main?spm=a2ty_o01.29997173.0.0.7f59c921DR5mIT

- Перейдите на сайт Hugging Face. Для Llama 3.2 отлично подходят квантованные версии от пользователя bartowski.

- Ссылка для Llama 3.2 (3B): (https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/tree/main?spm=a2ty_o01.29997173.0.0.7f59c921DR5mIT)

- Ссылка для Qwen 2.5 (7B): (https://huggingface.co/bartowski/Qwen2.5-7B-Instruct-GGUF/tree/main?spm=a2ty_o01.29997173.0.0.7f59c921DR5mIT)

- Найдите файл с окончанием Q4_K_M.gguf (это оптимальный баланс скорости и качества). Например: Llama-3.2-3B-Instruct-Q4_K_M.gguf.

- Скачайте его на свой компьютер (в папку Загрузки / Downloads).

- Скопируйте файл внутрь контейнера Docker

Откройте терминал Linux и выполните команду (замените имя файла на то, которое вы скачали):

## Копируем файл с хоста в папку /tmp внутри контейнера ollama

```shell
docker cp ~/Загрузки/Llama-3.2-3B-Instruct-Q4_K_M.gguf ollama:/tmp/model.gguf
```
Теперь скажем Ollama собрать модель из этого файла. Выполните прямо в терминале:

```shell
docker exec -it ollama sh -c 'echo "FROM /tmp/model.gguf" > /tmp/Modelfile'
```

и

```shell
docker exec -it ollama ollama create my-llama3.2 -f /tmp/Modelfile
```

Вы увидете примерно это:

```shell
gathering model components
copying file sha256:6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff 100%
parsing GGUF
using existing layer sha256:6c1a2b41161032677be168d354123594c0e6e67d2b9227c84f296ad037c728ff
writing manifest
success
```

- [Открываем в браузере](http://localhost:81/)

Укажите e-mail и придумайте пароль для локального личного кабинета Open WebUI

Задайте ей вопрос: "Что ты можешь?"

Если локальная модель не доступна, то приступайте с шагу ниже.