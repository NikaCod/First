## Вариант первый: Ollama+phi4

Получить ollama:

```shell
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```

Запустите эту нейросеть и задайте ей вопрос: "Что ты можешь?"

```shell
docker exec -it ollama ollama run phi4
```

![](/img/ollama1.png)

выйти из командного режима нейросети:

```shell
/exit
```

и

```shell
/bye
```

Скопируйте скачанный файл в папку /tmp внутри контейнера ollama:

```shell
# Если файл в ~/Downloads (английская версия):
docker cp ~/Downloads/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf ollama:/tmp/light-model.gguf
```

```shell
# ИЛИ если файл в ~/Загрузки (русская версия):
docker cp ~/Загрузки/microsoft_Phi-4-mini-instruct-Q4_K_M.gguf ollama:/tmp/light-model.gguf
```

> Замените имя файла на то, которое вы фактически скачали.

Войдите в контейнер:
```shell
docker exec -it ollama /bin/bash
```

Создайте файл Modelfile:

```shell
cat > /tmp/Modelfile << 'EOF'
FROM /tmp/light-model.gguf

SYSTEM """You are Phi-4-mini, a helpful AI assistant."""

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER num_ctx 16384

TEMPLATE """<|system|>
{{ .System }}<|end|>
<|user|>
{{ .Prompt }}<|end|>
<|assistant|>
{{ .Response }}<|end|>"""
EOF
```

Создайте модель в Ollama:

```shell
ollama create phi4-mini-custom -f /tmp/Modelfile
```

Проверка доступных моделей:

```shell
docker exec -it ollama ollama list
```

Запустите модель:

```shell
docker exec -it ollama ollama run phi4-mini-custom
```

Появится чат диалога с нейросетью, в котором вы зададите вопрос:

```shell
What can you do?
```

или по-русски:

```shell
Ты умеешь по-русски?
```

выйти из диалога:

```shell
/exit
```

и

```shell
/bye
```