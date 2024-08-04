```js
import express from "express";
const app = express(); //створює вебсервер
app.listen(3000, () => {
  console.log("Example app listening on port 3000!");
});//слухаємо порт 3000;
```

Пишемо шлях і функцію, яка має виконуватися на цьому шляху:
```js
app.get("/", (req, res) => {
  res.send("<h1>Hello World!</h1>");
});// /-це localhost:3000;
app.get("/animals", (req, res) => {
  res.send(animal);
});
```

## Мідлвари
Прописуємо мідлвари, які потрібно:
Мідлвари викликаються за допомогою use: 
```js
app.use(...);
```
Обов'язково треба мідлвару, для того, щоб запит можна було зробити з будь-якої адреси:
для цього можна встанеовити npm пакет cors:
```js
import cors from "cors";
app.use(cors());
```
Вкінці проставляємо мідлвару, якщо жоденн маршрут не підійшов:
```js
app.use((req, res) => res.status(404).json({ messege: "Not found" }));
```
## Роути
Виносимо в окрему папку Routes;
В ній, щоб не створювати новий сервер, викликаємо метод, який обєднує  усі роути в один обєкт:
```js
animalRouter = express.Router();
```
Потім всі app для роутів міняємо на animalRouter:
```js
animalRouter.get("/", (req, res) => {
  res.send("<h1>Hello World!</h1>");
});
```
Експортуємо:
```js
export default animalRouter;
```
Імпортуємо в api.js і там викликаємо для всіх шляхів, які починаються з api/animals:
```js
app.use("api/animals", animalRouter);
```
Оскільки ми вже прописали, що якщо на адресу "api/animals" використовувати такий обєкт роутів, то цю частину шляху можна видалити з роутів:
```js
Заміняємо:
animalRouter.get("api/animals", (req, res) => {
  res.json(animal);
}) 
на:
animalRouter.get("/", (req, res) => {
  res.json(animal);
```
Як правило в роутах не пишуть анонімні функції обробники типу: (req, res) => {};
А пишуть просто назву готової функції.
А ці готові функції виносять в папку **_Controllers_**. 
Ще треба створити папку **_Services_** в якій вже пишуються функції, які безпосередньо працюють з json файлом чи БД
