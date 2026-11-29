## 3. Выполнить несколько команд в базе данных MongoDB

Посмотреть текущие базы данных:

```shell
show dbs
```

Создать/переключиться на базу:

```shell
use myapp
```

Создать коллекцию и вставить документ:

```shell
db.users.insertOne({ name: "Иван", age: 30, city: "Москва" })
```

Найти документы:

```shell
db.users.find()
```

Найти с фильтром:

```shell
db.users.find({ age: { $gt: 25 } })
```

Обновить документ:

```shell
db.users.updateOne({ name: "Иван" }, { $set: { age: 31 } })
```

![](/img/mongodb2.png)

Удалить документ:

```shell
db.users.deleteOne({ name: "Иван" })
```

Посмотреть коллекции:

```shell
show collections
```

Выйти:

```shell
exit
```