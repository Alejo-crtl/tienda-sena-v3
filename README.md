# Tienda de Beimar Rocha v3 (Proyecto Final Docker)

Aplicación web multicontenedor compuesta por un frontend en React + Vite servido con Nginx, una API REST en Node.js 20 + Express, una base de datos MySQL 8.4 con persistencia en volumen nombrado y Adminer como cliente web de base de datos.

## Requisitos
- Docker y Docker Compose (v2)

## Cómo desplegar
1. Clonar el repositorio
2. Copiar `.env.example` a `.env` y completar los valores
3. Ejecutar: `docker compose up -d --build`
4. Abrir `http://localhost:8080` (y Adminer en `http://localhost:8081`, servidor `db`)

## Servicios y puertos
| Servicio | Imagen | Puerto |
| :--- | :--- | :--- |
| frontend | `alej4ndr0/web-tienda:3.0` | `8080:80` |
| backend | `alej4ndr0/api-tienda:3.0` | `3000:3000` |
| db | `mysql:8.4` | Interno `3306` (no publicado) |
| adminer | `adminer` | `8081:8080` |

## Imágenes en Docker Hub
- https://hub.docker.com/r/alej4ndr0/api-tienda
- https://hub.docker.com/r/alej4ndr0/web-tienda

## Autor
Beimar Alejandro Rocha Suarez · Ficha 3407799 (Curso Docker Ficha 3663942)
