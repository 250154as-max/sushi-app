# Sushi Ordering App

A modern sushi ordering experience built with a Laravel backend and a React frontend. The app supports menu browsing, seat selection, order creation, checkout, and order completion flow for a restaurant or sushi counter experience.

## Features

- Browse sushi products by category
- Select a seat and start a visit session
- Add items to the order summary
- Open a checkout flow and finalize the order
- View completion state after checkout
- Clean, responsive UI for kiosk-style ordering

## Tech Stack

- Backend: Laravel 13, PHP 8.3
- Frontend: React 19, Vite, React Router
- Styling: Tailwind CSS
- Testing: PHPUnit for backend

## Project Structure

```text
sushi-app/
├── backend/      # Laravel API and admin logic
├── frontend/     # React/Vite client application
└── README.md     # Project overview
```

## Prerequisites

Make sure the following are installed:

- PHP 8.3+
- Composer
- Node.js 20+
- npm
- MySQL (or another supported database)

## Getting Started

### 1. Backend setup

```bash
cd sushi-app/backend
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
```

Start the Laravel server:

```bash
php artisan serve
```

The API will be available at:

```text
http://127.0.0.1:8000
```

### 2. Frontend setup

```bash
cd sushi-app/frontend
npm install
npm run dev
```

The frontend will be available at:

```text
http://127.0.0.1:5173
```

## Development Commands

### Backend

```bash
cd sushi-app/backend
php artisan test
composer run dev
```

### Frontend

```bash
cd sushi-app/frontend
npm run build
npm run preview
```

## Environment Configuration

Update your backend environment file with your database connection details, for example:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=haru_sushi
DB_USERNAME=root
DB_PASSWORD=
```

## License

This project is licensed under the MIT License.
