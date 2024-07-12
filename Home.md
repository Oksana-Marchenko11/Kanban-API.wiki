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

Коли встановлюється Node.js, то становлюється і npm автоматично.
якщо треба YARN, то встановити його глобально: npm i -g yarn;
Команда yarn = yarn install = встановити всі залежні пакети;
Команди: yarn add, yarn remove, yarn dev;
