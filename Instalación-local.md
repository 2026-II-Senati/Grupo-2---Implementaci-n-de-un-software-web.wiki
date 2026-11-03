# Instalación local

Esta guía explica cómo ejecutar localmente los dos módulos principales de la plataforma:

- Sistema de Inscripciones.
- Sistema de Resultados.

El entorno local permite desarrollar, probar y revisar el proyecto antes de desplegar cambios.

## Requisitos previos

Antes de comenzar, se debe tener instalado:

- Git.
- Node.js.
- npm.
- PostgreSQL.
- Un editor o IDE como WebStorm o Visual Studio Code.

## Verificar Node.js

En PowerShell:

```powershell
node -v
```

## Verificar npm

```powershell
npm -v
```

## Verificar PostgreSQL

Si PostgreSQL está instalado pero `psql` no está agregado al PATH, puede ejecutarse directamente indicando la ruta.

Ejemplo en Windows:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" --version
```

## Clonar el repositorio

```powershell
git clone https://github.com/2026-II-Senati/Grupo-2---Implementaci-n-de-un-software-web.git
```

Ingresar al proyecto:

```powershell
cd .\Grupo-2---Implementaci-n-de-un-software-web
```

## Crear la base de datos local

Ingresar a PostgreSQL:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres
```

Después de ingresar la contraseña del usuario `postgres`, crear la base:

```sql
CREATE DATABASE tarpuy_local;
```

Verificar las bases existentes:

```sql
\l
```

Salir de PostgreSQL:

```sql
\q
```

## Sistema de Inscripciones

Ingresar a la carpeta:

```powershell
cd .\concurso-tarpuy-main
```

Instalar dependencias:

```powershell
npm install
```

## Crear archivo .env

Dentro de `concurso-tarpuy-main` crear:

```text
.env
```

Ejemplo:

```env
DATABASE_URL=postgresql://postgres:TU_CLAVE@localhost:5432/tarpuy_local
ADMIN_PASSWORD=admin123
SESSION_SECRET=clave_local_segura_para_desarrollo
```

Reemplazar:

```text
TU_CLAVE
```

por la contraseña local del usuario `postgres`.

Las credenciales reales no deben compartirse ni subirse a GitHub.

## Ejecutar Inscripciones

Desde la carpeta:

```text
concurso-tarpuy-main
```

ejecutar:

```powershell
node --env-file=.env server.js
```

Cuando el servidor inicia correctamente se muestra:

```text
Concurso Tarpuy escuchando en :8080
```

Abrir en el navegador:

```text
http://localhost:8080
```

## Sistema de Resultados

Abrir una segunda terminal y volver a la raíz del repositorio.

Luego ingresar a:

```powershell
cd .\Resultados-ConcursoMat2026-main
```

Instalar dependencias:

```powershell
npm install
```

## Crear archivo .env para Resultados

Dentro de la carpeta:

```text
Resultados-ConcursoMat2026-main
```

crear:

```text
.env
```

Ejemplo de variables:

```env
DATABASE_URL_LECTOR=conexion_base_datos
DATABASE_URL_ADMIN=conexion_base_datos
ADMIN_PASSWORD=admin123
```

En el proyecto original, el Sistema de Resultados utiliza `@neondatabase/serverless` para conectarse a la base de datos desplegada.

Por este motivo, una conexión PostgreSQL local directa requiere adaptar el mecanismo de conexión o utilizar una cadena compatible con el driver configurado.

## Ejecutar Resultados

Desde:

```text
Resultados-ConcursoMat2026-main
```

ejecutar:

```powershell
node --env-file=.env server.js
```

Cuando inicia correctamente se muestra:

```text
Servidor listo
```

Por defecto utiliza el puerto:

```text
3000
```

Página pública de resultados:

```text
http://localhost:3000/resultados
```

Panel administrativo:

```text
http://localhost:3000/admin
```

## Ejecución simultánea

Los dos sistemas pueden ejecutarse al mismo tiempo porque utilizan puertos diferentes.

```text
Sistema de Inscripciones
http://localhost:8080

Sistema de Resultados
http://localhost:3000
```

Se recomienda utilizar una terminal para cada servidor.

## Archivos que no deben subirse

Los archivos locales deben estar protegidos mediante `.gitignore`.

Ejemplo:

```text
.idea/
.env
**/.env
node_modules/
**/node_modules/
```

Esto evita subir:

- Contraseñas.
- Cadenas de conexión.
- Secretos.
- Dependencias instaladas localmente.
- Configuraciones específicas del IDE.

## Comprobar cambios antes de un commit

Siempre se recomienda ejecutar:

```powershell
git status
```

Antes de hacer un commit, se debe verificar que no aparezcan:

```text
.env
node_modules/
```

## Problemas frecuentes

### Error: .env not found

Ejemplo:

```text
.env: not found
```

Significa que el comando se ejecutó desde una carpeta donde no existe el archivo `.env`.

Solución:

Ingresar primero a la carpeta correcta.

Ejemplo:

```powershell
cd .\concurso-tarpuy-main
node --env-file=.env server.js
```

## Error: faltan variables de entorno

Ejemplo:

```text
Faltan variables de entorno
```

Significa que el archivo `.env` no contiene todas las variables requeridas.

Se debe revisar:

```env
DATABASE_URL=
ADMIN_PASSWORD=
SESSION_SECRET=
```

## Error de conexión a base de datos

Si aparece un error de conexión, revisar:

- Que PostgreSQL esté ejecutándose.
- Que la base `tarpuy_local` exista.
- Que el usuario sea correcto.
- Que la contraseña sea correcta.
- Que el puerto PostgreSQL sea `5432`.
- Que la cadena de conexión sea válida.

## Flujo recomendado de trabajo local

```text
Actualizar develop
        ↓
Crear feature/*
        ↓
Ejecutar proyecto local
        ↓
Realizar cambios
        ↓
Probar
        ↓
git status
        ↓
Commit
        ↓
Push
        ↓
Pull Request
```

## Objetivo del entorno local

El entorno local permite:

- Probar funcionalidades.
- Corregir errores.
- Revisar interfaces.
- Validar conexiones.
- Trabajar sin afectar producción.
- Preparar cambios antes de integrarlos a `develop`.
