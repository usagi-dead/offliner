<div align="center">

# Offliner

![Offliner](https://github.com/user-attachments/assets/e793e28a-3351-4605-9a29-47e11d726b4b)

[English](./README.md) | **Русский**

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Chi](https://img.shields.io/badge/Chi-v5-00ADD8?style=flat-square)](https://github.com/go-chi/chi)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Figma](https://img.shields.io/badge/Figma-Layout-F24E1E?style=flat-square&logo=figma&logoColor=white)](https://www.figma.com/design/uphs47zeE4f9aRiy2vWNT2/Offliner?node-id=0-1&t=EPzOXTi8MTe644zu-1)

</div>

Учебный некоммерческий проект — онлайн-каталог компьютерных комплектующих.

- **Фронтенд:** [usagi-dead](https://github.com/usagi-dead)
- **Бэкенд:** [shailuishai](https://github.com/shailuishai)
- **Макет:** [Figma](https://www.figma.com/design/uphs47zeE4f9aRiy2vWNT2/Offliner?node-id=0-1&t=EPzOXTi8MTe644zu-1)

---

## Реализованный функционал

### Фронтенд (`client/`)
- **Главная страница:** шапка с навигацией и переключением темы, виджет погоды (OpenWeatherMap), блок скидок, карточки категорий и футер.
- **Каталог товаров:** карточки товаров, интерфейс фильтров и пагинация.
- **Страница товара:** характеристики по категориям, изображение, цена и кнопки добавления в избранное и корзину.
- **Избранное:** список сохранённых товаров с пагинацией.
- **Поиск:** быстрый поиск товаров в шапке сайта.

### Бэкенд (`server/`)
- **Авторизация:** регистрация, вход, JWT (access/refresh), выход и OAuth (Google, Яндекс).
- **Подтверждение почты:** отправка кода на email через SMTP (с rate limit) и подтверждение адреса.
- **Профиль пользователя:** получение, редактирование (включая загрузку аватарок в S3 с конвертацией в WebP) и удаление аккаунта.
- **Документация API:** Swagger UI по адресу `/swagger/index.html#/`.

---

## Что требует доработки

- **Файл данных каталога:** `client/src/gpu.js` добавлен в `.gitignore`, поэтому после чистого клонирования сборка фронтенда потребует наличия этого файла (или перевода каталога на API бэкенда).
- **Связка фронтенда и бэкенда:** клиент пока работает с локальными данными и не отправляет запросы к Go API.
- **Нейминг в коде:** в ряде папок и файлов остались опечатки (`ToBusket`, `ToVish`, `VishPage`, `avatarMenager`, `hendlers`), которые стоит поправить при рефакторинге.
- **Эндпоинты товаров на бэкенде:** логика работы с каталогом и фильтрацией в `server/` пока реализована частично.

---

## План дальнейшей разработки

- [ ] Подключить фронтенд к Go API (авторизация, профиль, каталог товаров).
- [ ] Перенести данные о товарах в PostgreSQL и добавить остальные категории комплектующих.
- [ ] Реализовать серверную фильтрацию, сортировку и пагинацию.
- [ ] Сделать корзину и оформление заказов.
- [ ] Добавить админ-панель для управления товарами и пользователями.

---

## Локальный запуск

### Фронтенд

1. Перейдите в `client/` и создайте `.env` на основе примера:
   ```bash
   cd client
   cp .env.example .env
   ```
   Чтобы работал виджет погоды, укажите свой ключ OpenWeatherMap в `VITE_WEATHER_API_KEY`.

2. Установите зависимости и запустите dev-сервер:
   ```bash
   npm install
   npm run dev
   ```

> **Примечание:** так как `client/src/gpu.js` находится в `.gitignore`, для сборки каталога и страниц товаров потребуется локальный файл `client/src/gpu.js` (либо перевод импортов на API).

### Бэкенд

1. Перейдите в `server/` и создайте `.env` из `.env.example`:
   ```bash
   cd server
   cp .env.example .env
   ```
   Заполните в `.env` параметры для PostgreSQL, Redis, JWT, SMTP и OAuth.

2. Запустите PostgreSQL, Redis и Go-сервер через Docker Compose:
   ```bash
   docker compose up --build
   ```

3. Либо запустите Go-сервер напрямую (потребуются локальные PostgreSQL, Redis и `libwebp` для CGO):
   ```bash
   export CONFIG_PATH=./config/local.yaml
   go run ./cmd/offliner/main.go
   ```

После запуска Swagger UI будет доступен по адресу `http://localhost:8080/swagger/index.html#/`.
