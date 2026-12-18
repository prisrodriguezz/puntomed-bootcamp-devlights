# PuntoMed — Plataforma web de acceso a servicios de salud y gestión de turnos médicos

> Proyecto académico Full Stack · Bootcamp React + .NET · Diciembre 2026

PuntoMed es una aplicación Full Stack que permite buscar profesionales y establecimientos de salud según especialidad y localidad, consultar perfiles, coberturas aceptadas y disponibilidad, y gestionar reservas de turnos. Es un MVP académico con datos ficticios.
El sistema contempla tres tipos de usuarios: pacientes, profesionales y administradores, cada uno con funcionalidades y permisos específicos.

## Tecnologías utilizadas

| Área | Tecnologías |
|---|---|
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Backend | C#, ASP.NET Core Web API (.NET 10) |
| Base de datos | PostgreSQL, Entity Framework Core |
| Testing | xUnit, Vitest |
| Herramientas | Git, GitHub, Docker |

## Contexto del proyecto

PuntoMed fue desarrollado como proyecto final del **Bootcamp Devlights 2026**, en el marco de una experiencia de trabajo colaborativo en equipo. El desarrollo involucró tareas de análisis, diseño, implementación y pruebas, trabajando sobre funcionalidades de frontend y backend. Se utilizaron herramientas y prácticas de trabajo colaborativo como Git, GitHub, ramas, Pull Requests y seguimiento de tareas.

### Equipo

| Integrante | Rol |
|---|---|
| Marcos Fontenla | Team Lead & Full Stack Developer |
| Valentina Barbero | Full Stack Developer |
| Priscila Rodríguez | Full Stack Developer |
| Gianella Mordacini | Full Stack Developer |


## Cómo ejecutar el proyecto localmente

### Requisitos previos

- Git
- Node.js 22
- .NET SDK 10
- Docker y Docker Compose

### 1. Clonar el repositorio

```bash
git clone https://github.com/prisrodriguezz/puntomed-bootcamp-devlights.git
cd puntomed-bootcamp-devlights
```

### 2. Configurar el entorno

Desde la raíz del proyecto, ejecutar:

```bash
npm run setup
```

Este comando prepara las dependencias necesarias para ejecutar el frontend y el backend.

### 3. Iniciar la aplicación

```bash
npm run dev
```

Una vez iniciados los servicios, se puede acceder a:

| Servicio | URL |
|---|---|
| Frontend | http://localhost:5173 |
| API | http://localhost:5080 |
| Estado de la API | http://localhost:5080/health |

## Documentación

Para conocer más sobre la estructura, arquitectura y decisiones técnicas del proyecto:

- [Documentación del proyecto](PUNTOMED_DOCUMENTACION_PROYECTO.md)
- [Scaffold del proyecto](PUNTOMED_SCAFFOLD.md)

---
**Bootcamp Devlights 2026 · Proyecto Full Stack colaborativo**
