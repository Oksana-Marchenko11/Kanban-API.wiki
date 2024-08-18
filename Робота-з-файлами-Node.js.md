# Робота з файлами в Node.js
З Node.js аввтоматично встановлюється 12 пакетів серед яких: ## "fs" (file system);
### робота з callbak(незручно):
```js
import fs from "fs";
fs.readFile(шлях до файлу, колбек(error(якщо нема:null), data) =>
  {console.log(console.log(error));
  console.log(console.log(data))
});
```

Якщо працювати з файлами, то краще start, чим dev.

### робота з promise(краще):
```js
import fs from "fs/promises";
fs.readFile(шлях до файлу)
  .then(data=>console.log(data))
  .catch(error=>console.log(error.messege));
```


Але, щоб отримати дані треба then в theni, тому треба асинхронну функцію:
```js
const func = async() => {
  const buffer = await fs.readFilre(path);
  const text = buffer.toString;
};
```
Або:
```js
const func = async() => {
  const text = await fs.readFilre((path).txt, "utf-8");
};
```

 Щоб точно знати, яка система кодування: import DetectFileEncondingAndLangague from "detect-file-encoding-and-langague"
і передати шлях до файлу.
```js
 fs.append(шлях,"text"); //result->underfind, текст допишется після останнього символ fs.writeFile**(шлях,"text"); //result->underfind, все перезапишеться.
 ```
Якщо нема файлу в папці при додаванні чи перезаписі => створиться і запишеться.
```js
fs.unlink(path); //delete file.
 ```

### # Робота з файлом з JSON (приклад):
### ### Отримання:
### ```js
### const getAllMovie = async() => {
###   const data = await fs.readFile(moviePath, "utf-8");
  return JSON.parse(data);
  }
```
```js
req.params ---> зберігає усі динамічні параметри
```
### Додавання:
```js
export const postOne = async (data) => {
  const family = await getAll();
  const newMember = {
    id: 5,
    ...data,
  };
  family.push(newMember);
  await fs.writeFile(familyPath, JSON.stringify(family, null, 2));
  return newMember;
};
```
###  Видалення:
```js
const deleteMoviebyId = async(id) => {
  const movies = await getAllMovie();
  const index = movies.findIndex(item => item.id === id);
  if(index === -1){
    return null;
  }
  const [result] = movies.splice(index,1); //деструктуризація масиву, який ми отримали з методу splice(лише 1 елемент буде в масиві)
  await movies.updatemovies(movies);
  return result;
}
```
### Заміна:
```js
const updateMoviebyId = async(id, data) => {
  const movies = await getAllMovie();
  const index = movies.findIndex(item => item.id === id);
  if(index === -1){
    return null;
  }
  movies[index] = {...movies[index], ...data};
  await updateMovie(movies);
  return movies[index];
}
```




