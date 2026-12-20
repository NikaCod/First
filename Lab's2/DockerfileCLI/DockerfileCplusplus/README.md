# Dockerfile. Hello, World на C++

**C++** - компилируемый, статически типизированный язык программирования общего назначения. Сочетает свойства высокоуровневых и низкоуровневых языков, поддерживает несколько парадигм программирования

### 1. Структура проекта

```shell
cpp-docker/
├── Dockerfile
└── hello.cpp
```

В каталоге для Docker-проектов создать одной bash-командой всю структуру для нового приложения:

```shell
mkdir -p cpp-docker && touch cpp-docker/Dockerfile cpp-docker/hello.cpp && cd cpp-docker
```

### 2. Файл hello.cpp

```shell
#include <iostream>
int main() {
    std::cout << "Hello, Docker! from C++" << std::endl;
    return 0;
}
```

### 3. Содержимое файла Dockerfile

```shell
# ---- Этап 1: сборка ----
FROM gcc:latest AS build
# Устанавливаем рабочую директорию
WORKDIR /app
# Копируем исходный код
COPY hello.cpp .
# Компилируем статически, чтобы не зависеть от динамических библиотек
RUN g++ -static -o hello hello.cpp
# ---- Этап 2: финальный образ ----
FROM alpine:latest
# Копируем скомпилированный бинарник из первого этапа
COPY --from=build /app/hello /usr/local/bin/hello
# Запускаем приложение
CMD ["hello"]
```

### 4. Сборка образа

В командной строке, находясь в папке cpp-docker, выполнить:

```shell
docker build -t cpp-hello .
```

Сборка выполнит компиляцию в первом этапе и затем создаст минимальный образ на основе Alpine Linux.

### 5. Запуск контейнера

```shell
docker run --rm cpp-hello
```

![](/img/dockerfilecplusplus1.png)

### 6. Войти в контейнер для исследования

```shell
docker run -it --entrypoint sh cpp-hello
```

выйти из контейнера:

```shell
exit
```

![](/img/dockerfilecplusplus2.png)