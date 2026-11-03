# Pruebas y evolución del proyecto

La plataforma fue desarrollada de manera progresiva, incorporando funcionalidades de inscripción, administración, resultados, seguridad, documentación y despliegue.

Las pruebas permiten verificar que las principales reglas de negocio y flujos del sistema funcionen correctamente.

## Objetivo de las pruebas

Las pruebas buscan comprobar:

- Que los formularios validen correctamente la información.
- Que no se registren participantes duplicados.
- Que se respeten los límites establecidos.
- Que el panel administrativo esté protegido.
- Que los pagos puedan verificarse.
- Que los resultados puedan registrarse y publicarse.
- Que los datos puedan exportarse correctamente.
- Que la aplicación responda de forma adecuada ante errores.

## Casos de prueba principales

### CP-01 — Inscripción válida por delegación

Datos de prueba:

```text
Institución educativa válida
1 asesor
3 estudiantes
Número de operación válido
```

Resultado esperado:

```text
Inscripción registrada correctamente
Monto total: S/ 39
```

## CP-02 — DNI inválido

Datos:

```text
DNI con cantidad incorrecta de dígitos
```

Resultado esperado:

```text
El sistema rechaza el registro
y muestra un mensaje de validación
```

## CP-03 — Nivel sin asesor

Escenario:

```text
Se registran alumnos de un nivel
sin registrar un asesor para ese nivel
```

Resultado esperado:

```text
El sistema impide completar la inscripción
```

## CP-04 — Límite de estudiantes por grado

Escenario:

```text
Intentar registrar más de 10 alumnos
en el mismo grado
```

Resultado esperado:

```text
El sistema rechaza al alumno adicional
```

## CP-05 — Número de operación faltante

Escenario:

```text
Formulario completo
sin número de operación
```

Resultado esperado:

```text
La inscripción no se envía
```

## CP-06 — Alumno libre válido

Datos:

```text
DNI
Nombre
Grado
Celular
Pago
```

Resultado esperado:

```text
Registro correcto
Monto: S/ 15
```

## CP-07 — Acceso administrativo sin autorización

Escenario:

```text
Intentar acceder a una ruta administrativa
sin autenticación
```

Resultado esperado:

```text
HTTP 401 Unauthorized
```

## CP-08 — Contraseña incorrecta

Escenario:

```text
Ingreso de una contraseña administrativa incorrecta
```

Resultado esperado:

```text
El sistema rechaza el acceso
```

## CP-09 — Número de operación duplicado

Escenario:

```text
Dos registros utilizan el mismo
número de operación
```

Resultado esperado:

```text
El sistema permite identificar
la posible duplicidad para revisión
```

## CP-10 — Exportación a Excel

Acción:

```text
Seleccionar la opción de exportación
```

Resultado esperado:

```text
Descarga de archivo .xlsx
con la información de participantes
```

## Pruebas del Sistema de Resultados

Además de las pruebas del módulo de inscripciones, el Sistema de Resultados requiere verificar:

- Búsqueda por nombre.
- Búsqueda por DNI.
- Registro de puntaje.
- Actualización de puntaje.
- Eliminación de resultado.
- Validación del puntaje máximo.
- Registro de hora.
- Guardado en lote.
- Importación de resultados.
- Publicación de resultados.
- Ocultamiento de resultados.
- Ranking de instituciones.

## Prueba de publicación

Escenario:

```text
Resultados no publicados
```

Resultado esperado:

```text
El público no puede visualizar
los resultados definitivos
```

Después:

```text
Organizador activa la publicación
```

Resultado esperado:

```text
Los resultados quedan disponibles
para consulta pública
```

## Prueba de DNI duplicado

Escenario:

```text
Intentar registrar un DNI
que ya existe en alumnos o libres
```

Resultado esperado:

```text
HTTP 409 Conflict
```

El nuevo participante no debe guardarse.

## Pruebas de API

Las rutas pueden probarse mediante herramientas como:

- Postman.
- Thunder Client.
- Navegador.
- DevTools.

Entre los aspectos que pueden comprobarse se encuentran:

```text
Código HTTP
Respuesta JSON
Validaciones
Autorización
Tiempo de respuesta
```

## Pruebas locales

Antes de integrar cambios se recomienda ejecutar los sistemas localmente.

Sistema de Inscripciones:

```text
http://localhost:8080
```

Sistema de Resultados:

```text
http://localhost:3000
```

Esto permite verificar los cambios antes de realizar un Pull Request.

## Evolución del proyecto

El desarrollo de la plataforma puede resumirse en varias etapas.

## Etapa 1 — Análisis

Se identificaron:

- Problemática.
- Actores.
- Requerimientos.
- Reglas de negocio.
- Procesos principales.

## Etapa 2 — Diseño

Se definieron:

- Arquitectura cliente-servidor.
- Estructura de datos.
- Flujos de inscripción.
- Flujos de resultados.
- Interfaces.

## Etapa 3 — Sistema de Inscripciones

Se implementaron:

- Registro por delegación.
- Registro de alumnos libres.
- Asesores.
- Validaciones.
- Pagos.
- Panel administrativo.
- Exportación a Excel.

## Etapa 4 — Sistema de Resultados

Se implementaron:

- Consulta de inscritos.
- Registro de puntajes.
- Importación.
- Ranking.
- Orden de mérito.
- Publicación controlada.

## Etapa 5 — Seguridad

Se incorporaron mecanismos como:

- Variables de entorno.
- Validaciones.
- Consultas parametrizadas.
- Control administrativo.
- Rate limiting.
- Cookies de sesión en Inscripciones.
- Comparación segura de claves en Resultados.

## Etapa 6 — Despliegue

Los sistemas fueron preparados para ejecutarse mediante:

- Docker.
- Fly.io.
- HTTPS.
- Variables de entorno.

## Etapa 7 — Mejora del flujo colaborativo

Se organizó el repositorio utilizando:

```text
main
develop
feature/*
```

También se comenzó a utilizar:

- Commits descriptivos.
- Pull Requests.
- Revisión de cambios.
- Documentación mediante README.
- Documentación mediante GitHub Wiki.

## Etapa 8 — Documentación

Se mejoró la presentación del proyecto mediante:

- README principal.
- Wiki técnica.
- Instalación local.
- Arquitectura.
- Base de datos.
- API REST.
- Seguridad.
- Git/GitHub.
- Despliegue.
- Pruebas.

Esto permite que el repositorio muestre no solo el código fuente, sino también el proceso de desarrollo del software.

## Flujo de validación recomendado

Antes de integrar una nueva funcionalidad:

```text
Crear feature/*
      ↓
Realizar cambio
      ↓
Ejecutar localmente
      ↓
Probar funcionalidad
      ↓
Revisar git status
      ↓
Commit
      ↓
Push
      ↓
Pull Request
      ↓
Revisión
      ↓
Merge a develop
```

## Mejoras futuras

Entre las mejoras que pueden desarrollarse posteriormente se encuentran:

- Pruebas automatizadas.
- Integración continua con GitHub Actions.
- Mayor separación del backend por capas.
- Unificación de la autenticación administrativa.
- Usuarios y roles.
- Registro de auditoría.
- Mejoras de accesibilidad.
- Mejora de métricas y monitoreo.
- Mayor cobertura de pruebas.

## Estado actual

El proyecto cuenta actualmente con los principales módulos funcionales:

- Inscripciones.
- Administración.
- Pagos.
- Exportación.
- Resultados.
- Ranking.
- Publicación.
- Base de datos.
- API REST.
- Seguridad.
- Despliegue.
- Control de versiones.
- Documentación.

La siguiente etapa consiste en continuar mejorando la organización del código, las pruebas y el trabajo colaborativo del equipo.
