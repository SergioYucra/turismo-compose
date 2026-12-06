# base-compose (en base-laravel-vue)

Entorno tipo Laragon con 2 contenedores para emular el stack local:
- **app**: PHP 8.3 + Apache + Composer 2 + Node 22 (LTS)
- **db**: MySQL 8.2 con persistencia en volumen Docker

---

## Estructura actual

\\\
/home/yucra/base-laravel-vue/
└── base-compose/
    ├── docker/
    │   └── php/Dockerfile
    ├── docker-compose.yml
    ├── .env
    ├── README.md
    └── src/                <-- Aquí va el código de Laravel
\\\

---

## 1. Levantar contenedores

Desde tu terminal WSL:

\\\ash
cd ~/base-laravel-vue/base-compose
docker compose up -d --build
\\\

---

## 2. Instalar Laravel 12

\\\ash
# Opción A: Laravel 12 básico
docker compose exec app composer create-project laravel/laravel:^12.0 .

# Opción B: Laravel con Vue (Starter Kit)
docker compose exec app composer create-project laravel/vue-starter-kit .
\\\

---

## 3. Configuración de Base de Datos

En el archivo \src/.env\ de tu Laravel:

\\\env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=secret
\\\

Luego ejecuta las migraciones:

\\\ash
docker compose exec app php artisan migrate
\\\

---

## Accesos directos

- **Web (Laravel)**: [http://localhost:8000](http://localhost:8000)
- **MySQL (DBeaver, TablePlus, HeidiSQL, etc.)**: 
  - Host: \127.0.0.1\
  - Puerto: \3306\
  - Usuario: \laravel\ (o \oot\)
  - Password: \secret\ (o \oot\)
  - Base de datos: \laravel\

---

## Comandos frecuentes

\\\ash
# Entrar a la terminal del contenedor app
docker compose exec app bash

# Artisan
docker compose exec app php artisan <comando>

# Composer
docker compose exec app composer require <paquete>

# NPM / Vite
docker compose exec app npm install
docker compose exec app npm run build
docker compose exec app npm run dev

# Detener contenedores
docker compose down
\\\
