# Offliner

![Offliner](https://github.com/user-attachments/assets/e793e28a-3351-4605-9a29-47e11d726b4b)

Учебный некоммерческий проект — онлайн-каталог компьютерных комплектующих.

- Фронтенд: [usagi-dead](https://github.com/usagi-dead)
- Бэкенд: [shailuishai](https://github.com/shailuishai)
- Макет: [Figma](https://www.figma.com/design/uphs47zeE4f9aRiy2vWNT2/Offliner?node-id=0-1&t=EPzOXTi8MTe644zu-1)

## Стек

- **Frontend:** React, Vite, React Router, CSS
- **Backend:** Go, Chi, PostgreSQL, Redis, S3, Swagger, Docker

## Что уже есть

На фронтенде сделаны главная страница (навигация, виджет погоды, блок скидок, категории), каталог с пагинацией, страница товара с характеристиками, избранное и поиск. Данные пока берутся локально из `client/src/data.js`.

В папке `server/` лежит Go-бэкенд с авторизацией (JWT и OAuth), подтверждением почты, профилем пользователя и Swagger-документацией.

## Локальный запуск

### Фронтенд

1. Перейдите в папку клиента и скопируйте пример переменных окружения:
   ```bash
   cd client
   cp .env.example .env
   ```
   Для работы виджета погоды укажите свой ключ OpenWeatherMap в `VITE_WEATHER_API_KEY`.

2. Установите зависимости и запустите dev-сервер:
   ```bash
   npm install
   npm run dev
   ```

### Бэкенд

1. Перейдите в папку сервера и создайте `.env` на основе `.env.example`:
   ```bash
   cd server
   cp .env.example .env
   ```

2. Запустите сервисы через Docker Compose:
   ```bash
   docker compose up --build
   ```

После запуска Swagger будет доступен по адресу `http://localhost:8080/swagger/index.html#/`.
