## Вики-страница для файла `server.js` проекта WEB-DOC-FLOW

### Описание

Файл `server.js` является основным файлом сервера для проекта WEB-DOC-FLOW. Этот файл использует библиотеку Express для создания веб-сервера и маршрутизации запросов. Он также включает в себя различные middleware для обработки JSON данных, статических файлов и кросс-доменных запросов (CORS).

### Подключение библиотек

В начале файла подключаются необходимые библиотеки и модули:

```javascript
const express = require('express'); // Подключение библиотеки Express для создания веб-сервера
const multer = require('multer'); // Подключение библиотеки Multer для обработки загрузки файлов
const cors = require('cors'); // Подключение библиотеки CORS для разрешения кросс-доменных запросов
const path = require('path'); // Подключение библиотеки Path для работы с файловыми путями
const iconv = require('iconv-lite'); // Подключение библиотеки Iconv-lite для кодирования и декодирования строк
const db = require('./database'); // Импорт базы данных из нового файла
const archiveRoutes = require('./archiveRoutes'); // Подключение нового файла с маршрутами архива
const documentRoutes = require('./documentRoutes'); // Подключение нового файла с маршрутами документооборота
```

### Создание экземпляра приложения Express

Создается экземпляр приложения Express и задается порт для сервера:

```javascript
const app = express(); // Создание экземпляра приложения Express
const PORT = 3000; // Установка порта для сервера
```

### Настройка CORS и JSON обработки

Настраивается middleware для обработки CORS и JSON данных:

```javascript
app.use(cors()); // Настройка CORS
app.use(express.json()); // Для обработки JSON данных
```

### Использование статических файлов

Настраивается использование статических файлов, таких как HTML, CSS и JavaScript:

```javascript
app.use(express.static(path.join(__dirname, '..', 'public'))); // Обновленный путь к статическим файлам
app.set('views', path.join(__dirname, '..', 'public', 'document-management')); // Использование статических файлов
app.use('/archive', express.static(path.join(__dirname, '..', 'public', 'archive')));
app.use('/document-management', express.static(path.join(__dirname, '..', 'public', 'document-management')));
app.use('/media', express.static(path.join(__dirname, '..', 'public', 'media')));
```

### Маршрутизация

Настраивается маршрутизация для различных частей приложения:

```javascript
// Перенаправление с корневого URL на /archive
app.get('/', (req, res) => {
    res.redirect('/archive');
});

// Подключение маршрутов архива
archiveRoutes(app);

// Подключение маршрутов документооборота
app.use('/document-management', documentRoutes);
```

### Запуск сервера

Запускается сервер на указанном порту:

```javascript
// Запуск сервера
app.listen(PORT, () => {
    console.log(`Сервер запущен на http://localhost:${PORT}`);
});
```
### Заключение

Файл `server.js` является основным файлом для запуска сервера в проекте WEB-DOC-FLOW. Он включает в себя настройку CORS, обработку JSON данных, маршрутизацию и использование статических файлов. Этот файл также подключает маршруты для архива и документооборота, что позволяет организовать работу с файлами и документами в приложении.
