# Робота з файлами в Node.js
З Node.js аввтоматично встановлюється 12 пакетів серед яких: ## "fs" (file system);
### робота з callbak(незручно):
import fs from "fs";
fs.readFile(шлях до файлу, колбек(error(якщо нема:null),data)=>
            {console.log(console.log(error));
             console.log(console.log(data))});
Якщо працювати з файлами, то краще start, чим dev.

### ### робота з promise(краще):
import fs from "fs/promises";
fs.readFile(шлях до файлу)
.then(data=>console.log(data))
.catch(error=>console.log(error.messege));
Але, щоб отримати дані треба then в theni, тому треба асинхронну функцію:
const func = async()=>{
const buffer = await ****fs.readFilre****(path)
const text = buffer.toString}
Або:
const func = async()=>{
const text = await **fs.readFilre**(path).txt, "utf-8};

Щоб точно знати, яка система кодування: import DetectFileEncondingAndLangague from "detect-file-encoding-and-langague"
і передати шлях до файлу.

**fs.append**(шлях,"text"). result->underfind, текст допишется після останнього символу
**fs.writeFile**(шлях,"text"). result->underfind, все перезапишеться.
Якщо нема файлу в папці при додаванні чи перезаписі => створиться і запишеться.
**fs.unlink**(path)-delete file.




