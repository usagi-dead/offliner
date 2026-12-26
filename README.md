<div align="center">

# Offliner

![Offliner](https://github.com/user-attachments/assets/e793e28a-3351-4605-9a29-47e11d726b4b)

**English** | [Русский](./README.ru.md)

[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Go](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Chi](https://img.shields.io/badge/Chi-v5-00ADD8?style=flat-square)](https://github.com/go-chi/chi)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Figma](https://img.shields.io/badge/Figma-Layout-F24E1E?style=flat-square&logo=figma&logoColor=white)](https://www.figma.com/design/uphs47zeE4f9aRiy2vWNT2/Offliner?node-id=0-1&t=EPzOXTi8MTe644zu-1)

</div>

A non-commercial learning project — an online catalog of PC components.

- **Frontend:** [usagi-dead](https://github.com/usagi-dead)
- **Backend:** [shailuishai](https://github.com/shailuishai)
- **Design:** [Figma layout](https://www.figma.com/design/uphs47zeE4f9aRiy2vWNT2/Offliner?node-id=0-1&t=EPzOXTi8MTe644zu-1)

---

## Implemented Features

### Frontend (`client/`)
- **Home page:** header with navigation and theme toggle, weather widget (OpenWeatherMap), discounted items block, category cards, and footer.
- **Catalog page:** product cards, basic filter UI, and pagination.
- **Product page:** specifications grouped by category, product image, price, and wishlist/cart buttons.
- **Wishlist page:** saved items with pagination.
- **Search:** instant search dropdown in the header.

### Backend (`server/`)
- **Authentication:** sign-up, sign-in, JWT access/refresh tokens, logout, and OAuth (Google, Yandex).
- **Email confirmation:** rate-limited verification code sending via SMTP and email confirmation endpoint.
- **User profile:** fetch, update (including avatar upload to S3 with WebP conversion), and delete account.
- **API documentation:** Swagger UI at `/swagger/index.html#/`.

---

## What Needs Improvement

- **Missing local catalog dataset:** `client/src/gpu.js` is listed in `.gitignore`, so a fresh clone cannot build or render product pages until that data file is provided or replaced with backend API calls.
- **Frontend–backend integration:** the client currently reads mock data locally and does not yet call the Go API for authentication, user profiles, or products.
- **Naming cleanup:** a few internal folders and files have typos (`ToBusket`, `ToVish`, `VishPage`, `avatarMenager`, `hendlers`) that should be renamed during refactoring.
- **Backend product endpoints:** product listing and filtering handlers are still minimal and need full database integration.

---

## Roadmap

- [ ] Connect the frontend to the Go backend API (auth, user profile, product catalog).
- [ ] Move product data to PostgreSQL and add remaining PC component categories.
- [ ] Implement server-side filtering, sorting, and pagination.
- [ ] Build the shopping cart and checkout flow.
- [ ] Add an admin panel for managing products and users.

---

## Local Setup

### Frontend

1. Go to `client/` and create a `.env` file from the example:
   ```bash
   cd client
   cp .env.example .env
   ```
   Add your OpenWeatherMap API key to `VITE_WEATHER_API_KEY` if you want the weather widget to load live data.

2. Install dependencies and start the dev server:
   ```bash
   npm install
   npm run dev
   ```

> **Note:** Since `client/src/gpu.js` is gitignored, you will need a local `client/src/gpu.js` dataset (or switch the imports to an API) for the catalog and product pages to build.

### Backend

1. Go to `server/` and create `.env` from `.env.example`:
   ```bash
   cd server
   cp .env.example .env
   ```
   Fill in the database, Redis, JWT, SMTP, and OAuth values in `.env`.

2. Start PostgreSQL, Redis, and the Go server with Docker Compose:
   ```bash
   docker compose up --build
   ```

3. Alternatively, run the Go server directly (requires local PostgreSQL, Redis, and `libwebp` for CGO):
   ```bash
   export CONFIG_PATH=./config/local.yaml
   go run ./cmd/offliner/main.go
   ```

Once running, Swagger UI is available at `http://localhost:8080/swagger/index.html#/`.
