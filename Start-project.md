Welcome to the Kanban-API wiki!
Нотатки як створити свій проект на Node.js.

1) Створити папку;
2)В ній створити пакет package.json: npm init -y;
3)Встановити модулі, які потрібно: npm install 1 2 3 ...(назви модулів через пробіл);
Якщо модулі потрібні лише для розробки: 1-dev 2-dev;
4).gitignore(node_modules .env .idea .vscode)
5)Створити скрипт для запуску(скорочені версії команд):
"start": "node index(файл, який запускати)";
Команда: npm start;
Щоб встановити скрипт dev треба встановити пакет: npm i(install) nodemon;
"dev": "nodemon index";
Тоді команда: npm run dev;

В package -lock.json конкретні версії пакетів. Якщо треба їх встановити: npm ci;

Щось видалити: npm uninstall;
Зупинити проект: ctr + c;

# YARN
Коли встановлюється Node.js, то становлюється npm автоматично.
якщо треба YARN, то встановити його глобально: npm i -g yarn;
Команда yarn = yarn install = встановити всі залежні пакети;
Команди: yarn add, yarn remove, yarn dev;

# EXPORTS/IMPORTS
## COMMON JS
### Export
Лише 1 експорт:
module.exports = {categories, products};

### Import
Якщо імпорт з npm пакету:
const nodemon = require("nodemon");

### Якщо з файлу:
відносний шлях:
const  = require("./...");
Імпорти з require можна писати будь-де.

## ES6 МОДУЛІ
В packedge.json 
пишемо: "type": "module";
Обовязково розширення .js!;

Часто в папці створюють файл index.js і звідти реекспорт:
export{default as getmounth}from "./getmounth";
export{default as getYears}from "./getYear";
import {isYear} from "./назва папки.index.js"

