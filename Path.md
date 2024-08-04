# Пакет Path
Йде в пакеті з Node.js
Відповідає за створення абсолютних і відносних шляхів;
```js
path.join //обєднує частинки шляху і правильно простовляє / залежно операційної системи;
```
## Common JS:
```js
const path = require("path");
const path1 = path.join("movies", "movies.json");
В Common JS є така глобальна змінна _dirname => node.js передає абсолютний шлях до папки в якій знаходиться файл(в якому ми використовуємо цю змінну):
const path1 = path.join(_dirname, "movies", "movies.json");
```

## В ES6:
```js
import path from "path";
```
path.resolve => обєдную теж обєднує частинки шляху зі слешами, а потім на початок додає абсолютний шлях до кореня проекту!
```js
const path1 = path.resolve("movies", "movies.json");
```