import express from "express";
const app = express(); //створює вебсервер
app.listen(3000, () => {
  console.log("Example app listening on port 3000!");
});//слухаємо порт 3000;

Пишемо шлях і функцію, яка має виконуватися на цьому шляху:
```js
app.get("/", (req, res) => {
  res.send("<h1>Hello World!</h1>");
});// /-це localhost:3000;
app.get("/animals", (req, res) => {
  res.send(animal);
});```

Прописуємо мідлвари, які потрібно:
Мідлвари викликаються за допомогою use: app.use(...);
Обов'язково треба мідлвару, для того, щоб запит можна було зробити з будь-якої адреси:
для цього можна встанеовити npm пакет cors:
```js
import cors from "cors";
app.use(cors());```
Вкінці проставляємо мідлвару, якщо жоденн маршрут не підійшов:
```js
app.use((req, res) => res.status(404).json({ messege: "Not found" }));
```

