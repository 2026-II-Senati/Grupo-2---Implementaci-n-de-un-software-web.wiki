# Flujo de trabajo Git/GitHub

El proyecto utiliza Git y GitHub para controlar las versiones del código y organizar el trabajo colaborativo del equipo.

El flujo de trabajo se basa en una estructura de ramas que permite separar el código estable, el código en integración y las funcionalidades en desarrollo.

## Ramas principales

### Rama main

La rama `main` contiene la versión estable del proyecto.

Esta rama debe utilizarse para conservar el código que ya ha sido revisado y que puede considerarse apto para producción.

```text
main
```

No se recomienda desarrollar funcionalidades directamente sobre esta rama.

## Rama develop

La rama `develop` se utiliza como rama de integración.

En ella se incorporan las funcionalidades que ya fueron desarrolladas y revisadas antes de llegar a `main`.

```text
main
  ↑
develop
```

El equipo puede trabajar sobre diferentes funcionalidades y posteriormente integrarlas en `develop`.

## Ramas feature

Cada funcionalidad o mejora puede desarrollarse en una rama independiente.

Ejemplos:

```text
feature/documentacion
feature/inscripciones
feature/resultados
feature/seguridad
feature/mejoras-interfaz
```

Estas ramas parten normalmente desde `develop`.

Ejemplo:

```bash
git checkout develop
git pull origin develop
git checkout -b feature/documentacion
```

## Flujo general

El flujo recomendado es:

```text
main
  ↑
develop
  ↑
feature/*
```

El proceso completo es:

```text
1. Actualizar develop
        ↓
2. Crear feature/*
        ↓
3. Realizar cambios
        ↓
4. Hacer commit
        ↓
5. Hacer push
        ↓
6. Crear Pull Request
        ↓
7. Revisar cambios
        ↓
8. Fusionar hacia develop
        ↓
9. Continuar con nuevas funcionalidades
```

## Crear una rama feature

Primero se cambia a `develop`:

```bash
git checkout develop
```

Luego se actualiza:

```bash
git pull origin develop
```

Después se crea la nueva rama:

```bash
git checkout -b feature/nombre-funcionalidad
```

Ejemplo:

```bash
git checkout -b feature/documentacion
```

## Verificar la rama actual

Para comprobar en qué rama se está trabajando:

```bash
git branch
```

Ejemplo de salida:

```text
  develop
* feature/documentacion
  main
```

El asterisco indica la rama activa.

## Revisar cambios

Antes de preparar un commit se recomienda ejecutar:

```bash
git status
```

Esto permite revisar los archivos:

- Modificados.
- Nuevos.
- Preparados para commit.
- No rastreados.

## Preparar archivos

Para agregar archivos específicos:

```bash
git add README.md
```

Para agregar varios archivos:

```bash
git add README.md .gitignore
```

Se recomienda evitar `git add .` cuando existen archivos sensibles o dependencias que no deberían formar parte del repositorio.

## Archivos que no deben subirse

El proyecto utiliza `.gitignore` para excluir archivos locales.

Entre ellos:

```text
.idea/
.env
**/.env
node_modules/
**/node_modules/
```

Esto evita subir:

- Variables de entorno.
- Contraseñas.
- Dependencias instaladas localmente.
- Configuraciones específicas del IDE.

## Realizar un commit

Después de preparar los archivos se realiza un commit.

Ejemplo:

```bash
git commit -m "docs: mejora documentación principal del proyecto"
```

El mensaje debe describir claramente el cambio realizado.

## Convención de commits

Se recomienda utilizar mensajes estructurados.

### Nueva funcionalidad

```text
feat: agrega registro de participantes
```

### Corrección

```text
fix: corrige validación de DNI
```

### Documentación

```text
docs: actualiza documentación del proyecto
```

### Reorganización del código

```text
refactor: reorganiza lógica del servidor
```

### Pruebas

```text
test: agrega casos de prueba
```

### Cambios visuales

```text
style: mejora presentación de la interfaz
```

## Subir una rama a GitHub

La primera vez que se publica una rama se utiliza:

```bash
git push -u origin feature/documentacion
```

Después de establecer el seguimiento, los siguientes cambios pueden enviarse con:

```bash
git push
```

## Pull Request

Una vez publicada la rama se crea un Pull Request en GitHub.

Ejemplo:

```text
feature/documentacion
        ↓
      develop
```

El Pull Request permite:

- Revisar los cambios realizados.
- Comparar archivos.
- Detectar conflictos.
- Agregar comentarios.
- Solicitar revisión de otros integrantes.
- Fusionar los cambios.

## Revisión antes del Merge

Antes de fusionar se debe comprobar:

- La rama de destino.
- La rama de origen.
- Los archivos modificados.
- Que no existan credenciales.
- Que no existan archivos `.env`.
- Que no se hayan agregado `node_modules`.
- Que no existan conflictos.

Ejemplo correcto:

```text
base: develop
compare: feature/documentacion
```

## Merge

Después de revisar el Pull Request se puede realizar:

```text
Merge pull request
```

Luego:

```text
Confirm merge
```

De esta forma los cambios pasan a `develop`.

## Actualizar develop local

Después de fusionar el Pull Request, el repositorio local debe actualizarse.

```bash
git checkout develop
git pull origin develop
```

Así la rama local queda sincronizada con GitHub.

## Eliminación de la rama feature

Después de una integración correcta, la rama feature puede eliminarse si ya no será utilizada.

En GitHub puede utilizarse la opción:

```text
Delete branch
```

Localmente:

```bash
git branch -d feature/documentacion
```

Esto no elimina los cambios porque ya fueron fusionados en `develop`.

## Integración hacia main

Cuando `develop` contiene una versión revisada y estable, se puede crear un Pull Request:

```text
develop
   ↓
 main
```

Este paso debe realizarse cuando el equipo considere que la versión está lista para producción o entrega.

## Flujo aplicado en el proyecto

Durante la mejora de la documentación se utilizó el siguiente proceso:

```text
develop
   ↓
feature/documentacion
   ↓
Modificación de README.md
   ↓
Actualización de .gitignore
   ↓
Commit
   ↓
Push
   ↓
Pull Request
   ↓
Merge hacia develop
```

Este procedimiento permite dejar evidencia del desarrollo colaborativo y del control de versiones utilizado por el equipo.

## Buenas prácticas

Se recomienda:

- Actualizar `develop` antes de crear una nueva rama.
- Utilizar una rama por funcionalidad.
- Realizar commits pequeños y descriptivos.
- Revisar `git status` antes de cada commit.
- No almacenar credenciales en GitHub.
- Utilizar Pull Requests.
- Revisar los cambios antes del Merge.
- Mantener `main` estable.
- Utilizar `develop` como rama de integración.

## Objetivo del flujo de trabajo

El objetivo de este modelo es permitir que varios integrantes trabajen sobre el mismo proyecto sin modificar directamente la versión estable.

Esto facilita:

- La colaboración.
- La revisión de código.
- El seguimiento de cambios.
- La recuperación de versiones anteriores.
- La documentación del proceso de desarrollo.
