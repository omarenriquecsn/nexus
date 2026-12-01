# Nexus — Gestión de flota y taller

Sistema para talleres mecánicos: registra clientes y vehículos, documenta diagnósticos (incluido GNV), controla préstamo de herramientas y muestra la salud de cada flota.

## Funcionalidades

- **Clientes y vehículos**: placa única, marca, modelo y año; búsqueda por placa.
- **Diagnósticos**: código de falla, notas técnicas, lectura de voltaje y campos específicos de GNV (presión, prueba de fugas, electroválvula).
- **Salud de flota**: semáforo por vehículo (verde/amarillo/rojo) y alertas priorizadas.
- **Préstamo de herramientas**: seguimiento de herramientas entregadas y devueltas.
- **Reporte público** por diagnóstico, compartible con el cliente.
- **Roles**: `ADMIN` y `TECHNICIAN`.

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | React 19, Vite, TypeScript, Tailwind CSS 4 |
| Backend | Node.js 22, Express 5, TypeScript, Prisma |
| Base de datos | PostgreSQL 16 |
| Infraestructura | Docker, Docker Compose, nginx |
| Extras | Supabase (auth), html-to-image / html2canvas para reportes |

## Arquitectura

```
┌──────────────────┐      ┌──────────────────┐      ┌──────────────┐
│ React + Vite     │─────▶│ Express 5 +      │─────▶│ PostgreSQL   │
│ (nginx :80)      │      │ Prisma (:3001)   │      │ (:5432)      │
└──────────────────┘      └──────────────────┘      └──────────────┘
                    docker compose · red interna
```

## Estructura

```
nexus/
├── client/          # React + Vite + Tailwind
│   └── src/components/   # flota, diagnósticos, herramientas, reportes
├── server/          # Express + Prisma
│   ├── src/routes/ controllers/ services/
│   └── prisma/schema.prisma
├── init.sql
└── docker-compose.yml
```

## Puesta en marcha con Docker

```bash
cp .env.example .env
docker compose up --build
```

- Frontend: http://localhost
- API: http://localhost:3001

## Puesta en marcha local

```bash
# API
cd server
npm install
cp ../.env.example .env
npx prisma migrate dev
npm run dev

# Cliente
cd ../client
npm install
npm run dev
```

## Variables de entorno

`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DATABASE_URL`, `PORT`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`. Usa los valores de `.env.example` solo para desarrollo local.

## Modelo de datos

`User` · `Client` · `Vehicle` · `Diagnostic` · `ToolLoan`

## Capturas

<!-- Agrega imágenes en docs/capturas/ y enlázalas aquí -->

## Autor

**Omar Contreras** — [GitHub](https://github.com/omarenriquecsn) · [LinkedIn](https://linkedin.com/in/omarenriquecs)
