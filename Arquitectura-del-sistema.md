# Arquitectura del sistema

La plataforma utiliza una arquitectura cliente-servidor compuesta por tres capas principales:

## 1. Capa de presentación

Corresponde a la interfaz que utiliza el usuario desde el navegador.

Tecnologías principales:

- HTML5
- CSS3
- JavaScript
- Fetch API

Desde esta capa se realizan acciones como:

- Registrar delegaciones.
- Registrar alumnos libres.
- Consultar resultados.
- Acceder al panel administrativo.

## 2. Capa de lógica de negocio

Está desarrollada con:

- Node.js
- Express.js

Esta capa se encarga de:

- Recibir las solicitudes del frontend.
- Validar los datos ingresados.
- Aplicar las reglas de negocio.
- Gestionar la autenticación administrativa.
- Procesar inscripciones.
- Registrar puntajes.
- Controlar la publicación de resultados.
- Generar respuestas mediante una API REST.

## 3. Capa de datos

La información se almacena en una base de datos relacional PostgreSQL.

Entre los principales datos gestionados se encuentran:

- Instituciones educativas.
- Fichas de inscripción.
- Asesores.
- Alumnos.
- Alumnos libres.
- Pagos.
- Resultados.
- Configuración de publicación.

## Flujo general

```text
Usuario
   ↓
Frontend
HTML + CSS + JavaScript
   ↓
Fetch API / HTTP
   ↓
Backend
Node.js + Express
   ↓
Consultas SQL
   ↓
PostgreSQL
```

## Componentes del proyecto

El repositorio contiene dos aplicaciones principales:

```text
Grupo-2---Implementaci-n-de-un-software-web/
│
├── concurso-tarpuy-main/
│   └── Sistema de Inscripciones
│
└── Resultados-ConcursoMat2026-main/
    └── Sistema de Resultados
```

Ambos sistemas permiten cubrir el flujo completo del concurso, desde la inscripción hasta la publicación de resultados.
