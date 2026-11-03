# Despliegue

La plataforma fue preparada para ejecutarse en producción mediante Docker y Fly.io.

El proyecto contiene dos aplicaciones independientes:

- Sistema de Inscripciones.
- Sistema de Resultados.

Cada módulo cuenta con su propia configuración de despliegue.

## Tecnologías utilizadas

Para el despliegue se utilizan principalmente:

- Docker.
- Fly.io.
- Variables de entorno.
- HTTPS.

## Docker

Docker permite empaquetar la aplicación junto con sus dependencias.

Cada sistema incluye un archivo:

```text
Dockerfile
```

Este archivo define cómo construir la imagen utilizada para ejecutar la aplicación.

El uso de Docker permite mantener un entorno reproducible entre desarrollo y producción.

## Fly.io

Fly.io se utiliza como plataforma de despliegue.

Cada módulo contiene un archivo:

```text
fly.toml
```

Este archivo define parámetros de ejecución como:

- Nombre de la aplicación.
- Puerto interno.
- Región.
- Servicios expuestos.
- Configuración de despliegue.

## Flujo general de despliegue

```text
Código fuente
    ↓
Dockerfile
    ↓
Construcción de imagen
    ↓
Fly.io
    ↓
Aplicación en producción
    ↓
HTTPS
```

## Despliegue del Sistema de Inscripciones

El Sistema de Inscripciones se encuentra asociado a una aplicación Fly.io.

Su URL de producción es:

```text
https://concurso-tarpuy-2026.fly.dev
```

El sistema permite acceder al formulario de inscripción y al panel del organizador.

## Despliegue del Sistema de Resultados

El Sistema de Resultados también se despliega como una aplicación independiente.

La página pública se encuentra en:

```text
https://resultados-concursomat2026.fly.dev/resultados
```

Este módulo permite publicar y consultar los resultados del concurso.

## Variables de entorno en producción

Las credenciales no deben almacenarse directamente en el repositorio.

Fly.io permite registrar secretos mediante:

```bash
fly secrets set
```

Ejemplos conceptuales:

```bash
fly secrets set DATABASE_URL="cadena_de_conexion"
fly secrets set ADMIN_PASSWORD="clave_administrador"
fly secrets set SESSION_SECRET="secreto_sesion"
```

En el Sistema de Resultados pueden utilizarse variables como:

```bash
fly secrets set DATABASE_URL_LECTOR="cadena_de_conexion"
fly secrets set DATABASE_URL_ADMIN="cadena_de_conexion"
fly secrets set ADMIN_PASSWORD="clave_administrador"
```

Estas variables quedan disponibles para la aplicación durante la ejecución.

## Crear una aplicación en Fly.io

El flujo inicial puede realizarse con:

```bash
fly launch
```

Este comando permite crear la configuración básica del despliegue.

Puede generar o utilizar:

```text
fly.toml
Dockerfile
```

## Publicar una nueva versión

Después de realizar cambios y verificar el funcionamiento local, se puede ejecutar:

```bash
fly deploy
```

Fly.io:

1. Lee la configuración del proyecto.
2. Construye la imagen Docker.
3. Publica la nueva versión.
4. Inicia la aplicación.
5. Expone el servicio mediante HTTPS.

## Consultar el estado

Para revisar el estado de una aplicación:

```bash
fly status
```

## Revisar registros

Para visualizar los mensajes del servidor en producción:

```bash
fly logs
```

Esto permite identificar:

- Errores de conexión.
- Problemas con variables de entorno.
- Fallos durante el inicio.
- Solicitudes recibidas por el servidor.

## HTTPS

Las aplicaciones desplegadas mediante Fly.io utilizan HTTPS.

Esto permite que la información transmitida entre el navegador y el servidor viaje cifrada.

Ejemplo:

```text
https://concurso-tarpuy-2026.fly.dev
```

## Flujo recomendado antes de desplegar

```text
Desarrollo local
      ↓
Pruebas
      ↓
Commit
      ↓
Push
      ↓
Pull Request
      ↓
Merge hacia develop
      ↓
Revisión
      ↓
Integración estable
      ↓
Despliegue
```

## Relación con GitHub

El despliegue debe realizarse desde una versión revisada del código.

La estructura recomendada es:

```text
feature/*
    ↓
develop
    ↓
main
    ↓
producción
```

La rama `main` representa la versión estable del proyecto.

## Verificaciones posteriores al despliegue

Después de publicar una nueva versión se recomienda verificar:

- Que la aplicación abra correctamente.
- Que la conexión con la base de datos funcione.
- Que los formularios respondan.
- Que las rutas administrativas estén protegidas.
- Que los resultados puedan consultarse.
- Que HTTPS esté activo.

## Ventajas del despliegue utilizado

El uso de Docker y Fly.io permite:

- Mantener un entorno reproducible.
- Simplificar la publicación.
- Utilizar HTTPS.
- Gestionar variables sensibles.
- Separar ambos sistemas.
- Revisar logs de ejecución.
- Actualizar el proyecto de forma controlada.

## Estado del proyecto

Los dos sistemas cuentan con archivos de configuración para despliegue mediante Docker y Fly.io.

Esto permite mantener de forma independiente:

```text
Sistema de Inscripciones
        ↓
Fly.io

Sistema de Resultados
        ↓
Fly.io
```

De esta manera, cada módulo puede actualizarse sin afectar directamente al otro.
