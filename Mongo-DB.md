1) Створити проект - це місце, де будуть зберігатись різні бази даних(можна своє ім'я);
2) Налаштувати цей проект:
Database Access --> Add new user - це користувач для цього проекту, записати згенерований пароль! 
                 --> Вибрати роль: atlas admin;
3) Вирішити з яких IP адрес користувач може надилати запити:
Network Accesі: Можна вибрати одну або всі;
4) Створюємо базу даних:
Database-->Build Database-->Free--> місто ближче для себе--> Create-Finish
Browse Collections; 
База даних складається з колекцій --- це масив обєктів;
Id автоматично формується і це строка.
Щоб мати зручний доступ до інтерфейсу mongoDB треба встановити Compass;
Можна імпортувати наші дані Json;
додається автоматично поле _id; Тому перед імпортом краще видалити старе Id.

## Щоб бекенд підключити до Бази даних:
1)Є npm пакет MongoDB Driver, який створили самі розробники MongoDB;
2) Але Популярніша бібліотека Mongoose:
1. Встановлюємо
2. Підключаємось до бази:
 ```js
import mongoose from "mongoose";
mongoose.connect(
  "mongodb+srv://Oksana:Westwest11@cluster0.ndgsqcb.mongodb.net/**Kanban**?retryWrites=true&w=majority&appName=Cluster0"
);;
```
 mongoose.connect(Строка підключення з бази(перша в базі даних там де Connection));
process.env --- це дані змінного оточення, які на кожному компютері будуть різними.
```js
mongoose
  .connect(process.env.DB_HOST)
  .then(() => {
    app.listen(3000, () => {
      console.log("Example app listening on port 3000!");
    });
     })
  .catch((error) => {
    console.log(error.message);
    process.exit(1); // закриває всі запущені фонові процеси
  });
```
Строку з секретними даними підключення не можна надсилати на Git,тому ми вказуємо її в файлі .env;
Далі треба встановити бібліотеку dotenv, import dotenv і викликати метод dotenv.config(), який якраз до змінних оточення запише наші дані, що будуть в .env



 