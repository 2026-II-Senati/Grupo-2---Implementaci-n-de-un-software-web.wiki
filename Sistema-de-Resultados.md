# Sistema de Resultados

El Sistema de Resultados permite administrar, registrar y publicar los puntajes obtenidos por los participantes del XI Concurso Nacional de Matemática Lima Este 2026.

Este módulo utiliza la información de los estudiantes previamente registrados y permite al organizador gestionar la etapa posterior a la inscripción.

## Funciones principales

El sistema permite:

- Consultar participantes inscritos.
- Buscar estudiantes por nombre o DNI.
- Registrar puntajes.
- Registrar la hora de entrega.
- Modificar resultados existentes.
- Eliminar resultados registrados.
- Registrar resultados en lote.
- Importar resultados desde archivos.
- Agregar participantes de último momento.
- Generar orden de mérito.
- Generar ranking por instituciones.
- Controlar la publicación de resultados.
- Permitir la consulta pública.

## Flujo general

```text
Participantes inscritos
        ↓
Registro de puntajes
        ↓
Validación de datos
        ↓
Cálculo de resultados
        ↓
Orden de mérito
        ↓
Ranking
        ↓
Publicación
        ↓
Consulta pública
```

## Consulta pública

El sistema dispone de una página pública donde los participantes pueden consultar los resultados.

Cuando los resultados todavía no han sido publicados, el sistema mantiene oculta la información correspondiente.

Una vez que el organizador activa la publicación, los resultados pueden ser consultados desde el navegador.

## Registro de puntajes

El organizador puede buscar a un participante y registrar:

- Puntaje obtenido.
- Hora de entrega.

El sistema valida que el puntaje se encuentre dentro de los límites establecidos para el nivel correspondiente.

Los participantes de Inicial pueden utilizar un puntaje máximo diferente al de Primaria y Secundaria.

## Búsqueda de participantes

La búsqueda administrativa permite localizar estudiantes mediante:

- Nombre.
- DNI.

La búsqueda incluye tanto a participantes inscritos mediante delegaciones como a alumnos libres.

## Registro individual

El resultado de un participante puede registrarse individualmente desde el panel administrativo.

Si el participante ya tiene un resultado, el sistema permite actualizar el puntaje y la hora de entrega.

## Registro en lote

El sistema también permite registrar varios resultados en una sola operación.

Antes de guardar, se realizan validaciones sobre cada registro.

Si existen datos incorrectos, la operación puede ser rechazada para evitar guardar información incompleta o inconsistente.

## Importación de resultados

El sistema permite procesar resultados provenientes de archivos externos.

Los registros se relacionan con los participantes mediante su DNI.

Durante la importación se validan aspectos como:

- DNI existente.
- DNI duplicado dentro del archivo.
- Puntaje válido.
- Hora válida.
- Participante registrado.

Esto facilita el ingreso de una gran cantidad de resultados.

## Participantes de último momento

El panel administrativo permite incorporar participantes adicionales cuando sea necesario.

El organizador puede:

- Agregar un estudiante a una delegación existente.
- Registrar un alumno libre.
- Registrar información de pago asociada.

El sistema valida que el DNI no se encuentre previamente registrado.

## Orden de mérito

Los resultados almacenados permiten generar clasificaciones según el desempeño de los estudiantes.

El sistema considera información como:

- Nivel.
- Grado.
- Puntaje.
- Hora de entrega.

La información se organiza para facilitar la consulta del orden de mérito.

## Ranking de instituciones

El sistema genera un ranking de instituciones educativas utilizando los resultados de sus participantes.

El ranking puede incluir información consolidada por:

- Inicial.
- Primaria.
- Secundaria.
- Puntaje acumulado.
- Promedio.
- Cantidad de participantes.

## Publicación de resultados

El organizador controla cuándo los resultados se encuentran disponibles públicamente.

El estado de publicación se gestiona mediante la configuración del sistema.

```text
NO PUBLICADO
     ↓
Organizador revisa resultados
     ↓
Activa publicación
     ↓
PUBLICADO
     ↓
Consulta pública disponible
```

## Panel administrativo

El panel de resultados permite realizar operaciones como:

- Buscar participantes.
- Registrar puntajes.
- Consultar inscritos.
- Editar resultados.
- Borrar resultados.
- Registrar puntajes en lote.
- Importar información.
- Agregar participantes.
- Activar o desactivar la publicación.

## API pública

Entre los endpoints públicos se encuentran:

```text
GET /api/resultados
GET /api/ranking-colegios
```

Estos endpoints permiten obtener la información utilizada por la interfaz pública.

## API administrativa

Entre las rutas administrativas se encuentran:

```text
GET    /api/admin/config
POST   /api/admin/config

GET    /api/admin/buscar

POST   /api/admin/guardar
DELETE /api/admin/guardar

GET    /api/admin/colegios
GET    /api/admin/opciones

POST   /api/admin/alumno
POST   /api/admin/libre

GET    /api/admin/inscritos

POST   /api/admin/guardar-lote
POST   /api/admin/importar
```

## Validaciones principales

El Sistema de Resultados realiza controles sobre:

- Identificación del participante.
- Tipo de inscripción.
- Puntaje.
- Hora de entrega.
- Nivel.
- Grado.
- DNI.
- Duplicidad de participantes.
- Medio de pago en registros adicionales.

## Seguridad

El acceso al panel administrativo requiere una clave configurada mediante variables de entorno.

También se utiliza:

- Comparación segura de credenciales.
- Control de intentos fallidos.
- Protección de rutas administrativas.
- Variables de entorno.
- Consultas SQL parametrizadas.

## Tecnologías utilizadas

El Sistema de Resultados utiliza principalmente:

- HTML5.
- CSS3.
- JavaScript.
- Fetch API.
- Node.js.
- Express.js.
- PostgreSQL.

El proyecto original utiliza también la librería:

```text
@neondatabase/serverless
```

para la conexión con la base de datos desplegada.

## Ejecución local

Para instalar las dependencias:

```bash
cd Resultados-ConcursoMat2026-main
npm install
```

Para ejecutar el servidor:

```bash
node --env-file=.env server.js
```

Por defecto se utiliza el puerto:

```text
3000
```

Página pública:

```text
http://localhost:3000/resultados
```

Panel administrativo:

```text
http://localhost:3000/admin
```

## Variables de entorno

El sistema utiliza variables como:

```env
DATABASE_URL_LECTOR=conexion_base_datos
DATABASE_URL_ADMIN=conexion_base_datos
ADMIN_PASSWORD=clave_administrador
```

Las credenciales reales no deben almacenarse directamente en GitHub.

## Relación con el Sistema de Inscripciones

El Sistema de Resultados depende de la información registrada previamente durante el proceso de inscripción.

El flujo completo de la plataforma es:

```text
Sistema de Inscripciones
        ↓
Participantes registrados
        ↓
Base de datos PostgreSQL
        ↓
Sistema de Resultados
        ↓
Registro de puntajes
        ↓
Ranking y orden de mérito
        ↓
Publicación pública
```

De esta manera, ambos módulos forman parte de una misma solución para gestionar el concurso desde la inscripción hasta la publicación de resultados.
