# SGID - Sistema de Gestión de Inventario y Despacho

### LogiChain Solutions | IF0010 Bases de Datos II | UCR Sede de Occidente

## Stack

- **Backend:** ASP.NET Core Web API (.NET 8)
- **Frontend:** React + Vite + Tailwind CSS
- **Base de datos:** MySQL 8.0 (Docker)
- **Acceso a datos:** Dapper + Stored Procedures

## Levantar el proyecto

### 1. Base de datos

```bash
docker-compose up -d
```

### 2. Backend

```bash
cd backend/SGID.Api
dotnet run
```

Corre en: http://localhost:5000

### 3. Frontend

```bash
cd frontend
npm run dev
```

Corre en: http://localhost:5173

## Puertos

| Servicio | Puerto |
| -------- | ------ |
| Backend  | 5000   |
| Frontend | 5173   |
| MySQL    | 3306   |
