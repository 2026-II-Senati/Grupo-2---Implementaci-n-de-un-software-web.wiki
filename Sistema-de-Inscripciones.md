# Sistema de Inscripciones

El Sistema de Inscripciones permite registrar a los participantes del XI Concurso Nacional de Matemática Lima Este 2026 mediante dos modalidades:

- Inscripción por delegación.
- Inscripción de alumno libre.

El objetivo principal de este módulo es centralizar la información de los participantes, validar los datos registrados y facilitar la gestión posterior por parte del organizador.

## Modalidad por delegación

La inscripción por delegación está dirigida a instituciones educativas que registran a varios estudiantes.

El flujo general es:

```text
Datos de la institución
        ↓
Registro de asesores
        ↓
Registro de estudiantes
        ↓
Validación de datos
        ↓
Registro del pago
        ↓
Confirmación de inscripción
```

## Datos de la institución

Durante el registro se solicita información como:

- Nombre de la institución educativa.
- Nombre del director.
- Tipo de institución.
- Dirección.
- Teléfono.
- Correo electrónico.

Estos datos permiten identificar correctamente a la delegación participante.

## Registro de asesores

Cada nivel con estudiantes inscritos debe contar con un asesor responsable.

Los niveles considerados son:

- Inicial.
- Primaria.
- Secundaria.

Para cada asesor se registra:

- Nivel.
- Nombre.
- Teléfono.

El sistema valida que los niveles utilizados por los estudiantes tengan un asesor asignado.

## Registro de estudiantes

Los estudiantes se registran indicando:

- Nivel.
- Grado.
- DNI.
- Nombres y apellidos.

El sistema aplica diferentes reglas de validación para evitar errores.

Entre ellas:

- Validación del DNI.
- Control de DNI duplicado.
- Validación del grado.
- Máximo de 10 estudiantes por grado.
- Verificación de que exista un asesor para el nivel correspondiente.

## Cálculo del monto

El monto de inscripción por delegación se calcula automáticamente según la cantidad de estudiantes registrados.

```text
Costo por estudiante: S/ 13
```

Ejemplo:

```text
3 estudiantes × S/ 13 = S/ 39
```

El cálculo se realiza también en el servidor para evitar que el monto pueda ser modificado desde el navegador.

## Registro del pago

El sistema permite registrar información relacionada con el pago de la inscripción.

Entre los datos considerados se encuentran:

- Medio de pago.
- Número de operación.
- Nombre del pagador.

Los medios contemplados en el sistema incluyen principalmente:

- Yape.
- Transferencia.

El número de operación permite posteriormente verificar el pago desde el panel administrativo.

## Inscripción de alumno libre

La modalidad Alumno Libre permite registrar participantes que no forman parte de una delegación.

Se solicita información como:

- DNI.
- Nombres y apellidos.
- Nivel.
- Grado.
- Teléfono.
- Medio de pago.
- Número de operación.
- Nombre del pagador.

El costo de inscripción para esta modalidad es:

```text
S/ 15
```

El sistema valida que el DNI no se encuentre previamente registrado.

## Validaciones principales

Entre las validaciones implementadas se encuentran:

- Campos obligatorios.
- Validación del formato de DNI.
- Validación del teléfono.
- Validación del correo electrónico.
- Control de duplicidad de DNI.
- Máximo de 10 estudiantes por grado.
- Asesor obligatorio por nivel utilizado.
- Validación del medio de pago.
- Validación del número de operación.

Las validaciones se realizan tanto en la interfaz como en el servidor.

## Panel del organizador

El Sistema de Inscripciones incluye un panel administrativo para gestionar la información registrada.

Entre sus funciones se encuentran:

- Consultar las fichas de inscripción.
- Consultar alumnos libres.
- Revisar los datos de los participantes.
- Verificar pagos.
- Detectar números de operación repetidos.
- Actualizar el estado de verificación.
- Exportar la información a Excel.

## Exportación a Excel

El sistema utiliza la librería `ExcelJS` para generar archivos `.xlsx`.

Esto permite que el organizador pueda descargar una lista consolidada de participantes y utilizarla para tareas administrativas o de control del concurso.

## Seguridad del módulo

El acceso administrativo se encuentra protegido mediante contraseña.

El sistema utiliza:

- Variables de entorno.
- Cookies de sesión.
- Validación del administrador.
- Límites de intentos de acceso.
- Consultas SQL parametrizadas.
- Cabeceras HTTP de seguridad.

Las rutas administrativas responden con un código HTTP 401 cuando el usuario no está autorizado.

## Tecnologías principales

El Sistema de Inscripciones utiliza:

- HTML5.
- CSS3.
- JavaScript.
- Fetch API.
- Node.js.
- Express.js.
- PostgreSQL.
- `pg`.
- `express-rate-limit`.
- `ExcelJS`.

## Ejecución local

Para ejecutar este módulo localmente se utiliza:

```bash
cd concurso-tarpuy-main
npm install
node --env-file=.env server.js
```

Por defecto el sistema se ejecuta en:

```text
http://localhost:8080
```

## Variables de entorno

Ejemplo de configuración local:

```env
DATABASE_URL=postgresql://postgres:TU_CLAVE@localhost:5432/tarpuy_local
ADMIN_PASSWORD=admin123
SESSION_SECRET=clave_segura_para_desarrollo_local
```

Las credenciales reales no deben almacenarse en GitHub.

## Resultado del módulo

El Sistema de Inscripciones permite que el proceso de registro quede centralizado en una base de datos PostgreSQL y que la información pueda ser utilizada posteriormente por el Sistema de Resultados.
