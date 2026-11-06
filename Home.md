> **DOCUMENTACIÓN HISTÓRICA — NOVIEMBRE DE 2026**
>
> Esta Wiki conserva la documentación del proyecto académico **Plataforma Web para la Gestión de Inscripciones y Publicación de Resultados — Concurso Matemático Tarpuy**, desarrollado por el Grupo 2 de SENATI durante el periodo académico 2026-II.
>
> La información corresponde al estado del proyecto al **6 de noviembre de 2026** y se mantiene como referencia histórica del proceso de desarrollo, implementación y pruebas.
>
> Para consultar la versión más reciente del código y la documentación técnica, revisar la rama `main` y el archivo `README.md` del repositorio.
>
> **Estado de la documentación:** Archivo histórico. Podrá actualizarse si el equipo continúa desarrollando el proyecto.

# Plataforma Tarpuy 2026

Documentación técnica y funcional del proyecto final del curso **Fullstack Developer Software** de la carrera de **Ingeniería de Software con Inteligencia Artificial – SENATI**.

La plataforma fue desarrollada para apoyar la gestión del **XI Concurso Nacional de Matemática Lima Este 2026 – Olimpiada Tarpuyana**, organizado por la IEP Colegio Tarpuy Moderno.

---

## Descripción general

La solución está compuesta por dos módulos principales:

- **Sistema de Inscripciones**, encargado del registro de delegaciones, alumnos libres, asesores, pagos y participantes.
- **Sistema de Resultados**, encargado del registro de puntajes, orden de mérito, ranking y publicación de resultados.

Ambos módulos trabajan sobre una base de datos PostgreSQL y utilizan una arquitectura cliente-servidor basada en Node.js, Express y una API REST.

---

## Documentación

### 1. Introducción

Información general sobre el proyecto, su propósito y los módulos que lo conforman.

- [[Introducción]]

### 2. Problemática y objetivos

Descripción del problema identificado y de los objetivos planteados para la solución.

- [[Problemática y objetivos]]

### 3. Arquitectura del sistema

Descripción de las capas del sistema, tecnologías utilizadas y flujo general entre frontend, backend y base de datos.

- [[Arquitectura del sistema]]

### 4. Base de datos

Estructura general de PostgreSQL, entidades principales, relaciones e integridad de los datos.

- [[Base de datos]]

### 5. Sistema de Inscripciones

Documentación del proceso de inscripción por delegación y alumno libre, validaciones, pagos y panel administrativo.

- [[Sistema de Inscripciones]]

### 6. Sistema de Resultados

Descripción del registro de puntajes, orden de mérito, ranking, importación y publicación de resultados.

- [[Sistema de Resultados]]

### 7. API REST

Listado y descripción de los principales endpoints utilizados por ambos módulos.

- [[API REST]]

### 8. Seguridad

Mecanismos utilizados para proteger credenciales, rutas administrativas, sesiones y datos.

- [[Seguridad]]

### 9. Flujo de trabajo Git/GitHub

Modelo de ramas, commits, Pull Requests y flujo colaborativo utilizado por el equipo.

- [[Flujo de trabajo Git‐GitHub]]

### 10. Instalación local

Guía para ejecutar PostgreSQL, el Sistema de Inscripciones y el Sistema de Resultados en un entorno local.

- [[Instalación local]]

### 11. Despliegue

Descripción del uso de Docker, Fly.io, variables de entorno y publicación de las aplicaciones.

- [[Despliegue]]

### 12. Pruebas y evolución del proyecto

Casos de prueba, etapas de desarrollo, validaciones y mejoras futuras.

- [[Pruebas y evolución del proyecto]]

---

## Tecnologías principales

### Frontend

- HTML5
- CSS3
- JavaScript
- Fetch API
- Diseño responsive

### Backend

- Node.js
- Express.js

### Base de datos

- PostgreSQL

### Herramientas

- Git
- GitHub
- npm
- WebStorm
- Visual Studio Code
- PostgreSQL

### Despliegue

- Docker
- Fly.io

---

## Estructura general

```text
Grupo-2---Implementaci-n-de-un-software-web/
│
├── concurso-tarpuy-main/
│   └── Sistema de Inscripciones
│
├── Resultados-ConcursoMat2026-main/
│   └── Sistema de Resultados
│
├── README.md
├── .gitignore
└── Wiki
```

---

## Flujo general de la plataforma

```text
Inscripción
    ↓
Registro de participantes
    ↓
Base de datos PostgreSQL
    ↓
Verificación y administración
    ↓
Registro de puntajes
    ↓
Orden de mérito y ranking
    ↓
Publicación
    ↓
Consulta pública
```

---

## Flujo de desarrollo

```text
main
  ↑
develop
  ↑
feature/*
```

El proyecto utiliza ramas feature para desarrollar cambios de forma independiente y luego integrarlos mediante Pull Requests.

---

## Estado actual

Actualmente el proyecto cuenta con:

- ✅ Sistema de Inscripciones
- ✅ Inscripción por delegación
- ✅ Alumno libre
- ✅ Validaciones
- ✅ Panel administrativo
- ✅ Verificación de pagos
- ✅ Exportación a Excel
- ✅ Sistema de Resultados
- ✅ Registro de puntajes
- ✅ Ranking
- ✅ Publicación controlada
- ✅ PostgreSQL
- ✅ API REST
- ✅ Docker
- ✅ Fly.io
- ✅ Git y GitHub
- ✅ README actualizado
- ✅ Wiki técnica
- 🔄 Mejora continua del flujo colaborativo y documentación

---

## Integrantes

- Dávila Arenas, Hugo Javier
- Incio Ccahuana, Anthony
- Peralta Barboza, Evelyn Angely
- Rimachi Taipe, Martín Alejandro
- Román Espinoza, Diógenes
- Torpoco Torres, Francisco

---

## Curso

**Fullstack Developer Software**

Carrera:

**Ingeniería de Software con Inteligencia Artificial**

Institución:

**SENATI**

Año:

**2026**
