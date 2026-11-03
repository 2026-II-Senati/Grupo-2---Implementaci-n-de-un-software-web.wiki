# Seguridad

La plataforma incorpora diferentes mecanismos de seguridad para proteger la información de los participantes y restringir el acceso a las funciones administrativas.

La seguridad se aplica principalmente en tres niveles:

- Validación de datos.
- Protección de rutas administrativas.
- Protección de credenciales y conexión con la base de datos.

## Variables de entorno

Las credenciales y datos sensibles se almacenan mediante variables de entorno.

Ejemplos:

```env
DATABASE_URL=conexion_base_datos
ADMIN_PASSWORD=clave_administrador
SESSION_SECRET=secreto_sesion
```

En el Sistema de Resultados se utilizan variables como:

```env
DATABASE_URL_LECTOR=conexion_base_datos
DATABASE_URL_ADMIN=conexion_base_datos
ADMIN_PASSWORD=clave_administrador
```

Los archivos `.env` no deben subirse al repositorio.

Por este motivo, el archivo `.gitignore` debe excluirlos.

Ejemplo:

```text
.env
**/.env
node_modules/
**/node_modules/
```

## Validación de datos

El backend valida la información antes de almacenarla en PostgreSQL.

Entre las principales validaciones se encuentran:

- Campos obligatorios.
- Formato de DNI.
- Duplicidad de participantes.
- Formato de teléfono.
- Formato de correo electrónico.
- Nivel y grado válidos.
- Número máximo de estudiantes por grado.
- Puntajes válidos.
- Hora de entrega válida.
- Medio de pago permitido.
- Número de operación válido.

Estas validaciones ayudan a mantener la integridad de la información.

## Consultas SQL parametrizadas

El Sistema de Inscripciones utiliza consultas parametrizadas mediante la librería `pg`.

Ejemplo:

```javascript
const resultado = await pool.query(
  'SELECT * FROM alumnos WHERE dni = $1',
  [dni]
);
```

Este mecanismo evita insertar directamente datos del usuario dentro de una consulta SQL y reduce el riesgo de inyección SQL.

## Protección del panel administrativo

Las funciones administrativas requieren autenticación.

Entre las operaciones protegidas se encuentran:

- Consulta de inscritos.
- Verificación de pagos.
- Exportación de información.
- Registro de puntajes.
- Modificación de resultados.
- Publicación de resultados.
- Registro de participantes adicionales.

## Seguridad en el Sistema de Inscripciones

El Sistema de Inscripciones utiliza una cookie administrativa.

Después de validar la contraseña del organizador, el servidor crea una cookie de sesión.

La cookie incorpora atributos como:

```text
HttpOnly
SameSite=Strict
```

En producción también puede utilizar:

```text
Secure
```

Esto ayuda a impedir que la cookie sea accedida directamente desde JavaScript y limita su envío en solicitudes provenientes de otros sitios.

## Acceso no autorizado

Cuando un usuario intenta acceder a una ruta administrativa sin una sesión válida, el servidor responde con:

```text
HTTP 401 Unauthorized
```

## Control de intentos

El Sistema de Inscripciones utiliza `express-rate-limit` para limitar la cantidad de solicitudes.

Se aplican controles principalmente sobre:

- Envío de formularios.
- Intentos de inicio de sesión.

Esto ayuda a reducir intentos automatizados o abusivos.

## Cabeceras HTTP de seguridad

El Sistema de Inscripciones incorpora cabeceras HTTP adicionales.

Entre ellas:

```text
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Referrer-Policy: same-origin
```

Estas cabeceras ayudan a reducir determinados riesgos asociados al navegador.

## Contraseña administrativa

La contraseña administrativa se obtiene desde variables de entorno y no debe almacenarse directamente en el código fuente.

En el Sistema de Inscripciones se utiliza el módulo `crypto` de Node.js para realizar comparaciones seguras y para firmar la sesión administrativa.

## Seguridad en el Sistema de Resultados

El Sistema de Resultados protege las rutas administrativas mediante una clave enviada desde el panel.

El servidor obtiene la clave mediante:

```text
x-admin-key
```

La comparación se realiza utilizando `timingSafeEqual` del módulo `crypto` de Node.js.

También existe un control de intentos fallidos.

Después de varios intentos incorrectos, el sistema puede responder con:

```text
HTTP 429 Too Many Requests
```

## Diferencias entre ambos módulos

Actualmente los dos módulos utilizan mecanismos administrativos distintos.

```text
Sistema de Inscripciones
        ↓
Cookie de sesión firmada

Sistema de Resultados
        ↓
Clave administrativa x-admin-key
```

Ambos restringen las operaciones administrativas, aunque utilizan estrategias diferentes.

## Protección de la base de datos

La aplicación utiliza PostgreSQL como base de datos relacional.

Entre los mecanismos que ayudan a proteger la integridad de la información se encuentran:

- Claves primarias.
- Claves foráneas.
- Restricciones de unicidad.
- Consultas parametrizadas.
- Transacciones.
- Validaciones del servidor.

## Control de duplicidad

El sistema evita que un participante sea registrado más de una vez.

Antes de insertar un nuevo estudiante se consulta si el DNI ya existe en:

- Alumnos de delegación.
- Alumnos libres.

En caso de duplicidad, la API puede responder con:

```text
HTTP 409 Conflict
```

## Seguridad de la comunicación

En el entorno de producción, el despliegue mediante Fly.io permite utilizar HTTPS.

Esto permite que la comunicación entre el navegador y el servidor se realice mediante una conexión cifrada.

## Buenas prácticas aplicadas

Entre las buenas prácticas utilizadas se encuentran:

- Uso de variables de entorno.
- Exclusión de credenciales mediante `.gitignore`.
- Validación en el servidor.
- Consultas SQL parametrizadas.
- Protección de rutas administrativas.
- Control de intentos.
- Cookies con atributos de seguridad.
- Cabeceras HTTP.
- Uso de HTTPS en producción.

## Mejoras futuras

La seguridad puede seguir evolucionando mediante:

- Unificar el mecanismo de autenticación de ambos sistemas.
- Implementar usuarios administrativos individuales.
- Incorporar roles y permisos.
- Registrar auditoría de acciones administrativas.
- Incorporar pruebas automatizadas de seguridad.
- Gestionar sesiones desde un mecanismo centralizado.

Estas mejoras permitirían fortalecer la administración de la plataforma en versiones futuras.
