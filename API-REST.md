# API REST

La plataforma utiliza una API REST para comunicar el frontend con el backend.

Las solicitudes se realizan mediante HTTP y los datos se intercambian principalmente en formato JSON.

La API se divide en dos grupos principales:

- Endpoints del Sistema de Inscripciones.
- Endpoints del Sistema de Resultados.

---

# API del Sistema de Inscripciones

## Registrar una ficha de delegación

```text
POST /api/fichas
```

Permite registrar:

- Institución educativa.
- Director.
- Tipo de institución.
- Dirección.
- Teléfono.
- Correo.
- Asesores.
- Estudiantes.
- Información del pago.

El servidor valida los datos y calcula el monto total de la inscripción.

---

## Registrar un alumno libre

```text
POST /api/libres
```

Permite registrar:

- DNI.
- Nombres y apellidos.
- Nivel.
- Grado.
- Teléfono.
- Medio de pago.
- Número de operación.
- Pagador.

El sistema valida que el DNI no se encuentre registrado previamente.

---

# API administrativa del Sistema de Inscripciones

## Iniciar sesión

```text
POST /api/admin/login
```

Valida la contraseña del organizador y crea una sesión administrativa.

---

## Cerrar sesión

```text
POST /api/admin/logout
```

Finaliza la sesión del organizador.

---

## Consultar información administrativa

```text
GET /api/admin/data
```

Permite obtener la información registrada para el panel administrativo.

---

## Verificar pagos

```text
PATCH /api/admin/verify
```

Permite actualizar el estado de verificación de un pago.

---

## Exportar información

```text
GET /api/admin/export.xlsx
```

Genera un archivo Excel con la información consolidada de los participantes.

---

# API del Sistema de Resultados

## Consultar resultados

```text
GET /api/resultados
```

Devuelve los resultados disponibles para la consulta pública.

La respuesta puede incluir:

- Nombre.
- Colegio.
- Nivel.
- Grado.
- Puntaje.
- Orden de mérito.
- Porcentaje.
- Estado de publicación.

---

## Consultar ranking de instituciones

```text
GET /api/ranking-colegios
```

Devuelve información consolidada del desempeño de las instituciones participantes.

Puede incluir:

- Puesto.
- Colegio.
- Puntajes por nivel.
- Puntaje acumulado.
- Promedio.
- Cantidad de participantes.

---

# API administrativa del Sistema de Resultados

## Consultar configuración

```text
GET /api/admin/config
```

Permite consultar si los resultados se encuentran publicados.

---

## Cambiar estado de publicación

```text
POST /api/admin/config
```

Permite activar o desactivar la publicación pública de resultados.

---

## Buscar participantes

```text
GET /api/admin/buscar
```

Permite buscar participantes mediante:

- Nombre.
- DNI.

---

## Guardar un resultado

```text
POST /api/admin/guardar
```

Permite registrar o actualizar:

- Puntaje.
- Hora de entrega.

---

## Eliminar un resultado

```text
DELETE /api/admin/guardar
```

Permite eliminar un resultado previamente registrado.

---

## Consultar colegios

```text
GET /api/admin/colegios
```

Permite obtener instituciones educativas disponibles para operaciones administrativas.

---

## Consultar niveles y grados

```text
GET /api/admin/opciones
```

Devuelve opciones disponibles de:

- Nivel.
- Grado.
- Medio de pago.

---

## Agregar alumno a una delegación

```text
POST /api/admin/alumno
```

Permite registrar un participante adicional dentro de una delegación existente.

---

## Agregar alumno libre

```text
POST /api/admin/libre
```

Permite registrar un nuevo alumno libre desde el panel administrativo.

---

## Consultar inscritos

```text
GET /api/admin/inscritos
```

Devuelve la lista de participantes registrados.

Incluye tanto:

- Participantes de delegaciones.
- Alumnos libres.

---

## Guardar resultados en lote

```text
POST /api/admin/guardar-lote
```

Permite registrar múltiples resultados en una sola operación.

El servidor valida los registros antes de confirmar la operación.

---

## Importar resultados

```text
POST /api/admin/importar
```

Permite procesar resultados provenientes de archivos externos.

Los registros se relacionan con los participantes mediante el DNI.

---

# Métodos HTTP utilizados

La plataforma utiliza principalmente:

```text
GET
```

Para consultar información.

```text
POST
```

Para crear registros o ejecutar operaciones.

```text
PATCH
```

Para actualizar parcialmente información.

```text
DELETE
```

Para eliminar registros.

---

# Formato de intercambio de datos

La mayoría de los endpoints utilizan JSON.

Ejemplo de una solicitud:

```json
{
  "dni": "12345678",
  "nombre": "Alumno de prueba",
  "nivel": "Primaria",
  "grado": "5° de Primaria"
}
```

Ejemplo de respuesta:

```json
{
  "ok": true,
  "id": 25
}
```

---

# Códigos HTTP

La API utiliza diferentes códigos de respuesta según el resultado de la operación.

## 200 OK

La operación fue realizada correctamente.

```text
200
```

## 201 Created

Se creó correctamente un nuevo registro.

```text
201
```

## 400 Bad Request

Los datos enviados no son válidos.

```text
400
```

## 401 Unauthorized

El usuario no cuenta con autorización para acceder al recurso.

```text
401
```

## 404 Not Found

El recurso solicitado no fue encontrado.

```text
404
```

## 409 Conflict

Existe un conflicto con información previamente registrada.

Por ejemplo:

- DNI duplicado.

```text
409
```

## 429 Too Many Requests

Se superó el límite de solicitudes permitido.

```text
429
```

## 500 Internal Server Error

Se produjo un error interno en el servidor.

```text
500
```

---

# Validaciones de la API

El backend realiza validaciones antes de ejecutar operaciones sobre la base de datos.

Entre las principales se encuentran:

- Campos obligatorios.
- Formato de DNI.
- Duplicidad de participantes.
- Nivel y grado válidos.
- Límites de estudiantes por grado.
- Puntajes válidos.
- Hora de entrega válida.
- Medios de pago permitidos.
- Autorización administrativa.

---

# Seguridad

Las rutas administrativas se encuentran protegidas.

En el Sistema de Inscripciones se utiliza una sesión administrativa mediante cookie.

En el Sistema de Resultados se utiliza una clave administrativa enviada en las solicitudes del panel.

La plataforma también utiliza:

- Variables de entorno.
- Consultas SQL parametrizadas.
- Control de intentos.
- Validación de datos.
- Límites de solicitudes.

---

# Relación con el frontend

El frontend consume la API mediante JavaScript y Fetch API.

Flujo general:

```text
Usuario
   ↓
Interfaz web
   ↓
JavaScript / Fetch
   ↓
API REST
   ↓
Node.js + Express
   ↓
PostgreSQL
   ↓
Respuesta JSON
   ↓
Interfaz web
```

La API REST permite separar la interfaz de usuario de la lógica de negocio y del acceso a los datos.
