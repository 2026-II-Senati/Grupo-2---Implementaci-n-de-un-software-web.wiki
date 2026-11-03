# Base de datos

La plataforma utiliza PostgreSQL como sistema de gestión de base de datos relacional.

La base de datos almacena la información necesaria para gestionar las inscripciones, los participantes, los pagos y los resultados del concurso.

## Principales entidades

Entre las tablas principales se encuentran:

- `fichas`: almacena la información de las instituciones educativas y de las inscripciones por delegación.
- `asesores`: registra a los asesores responsables por nivel.
- `alumnos`: almacena a los estudiantes inscritos mediante delegaciones.
- `libres`: registra a los estudiantes inscritos de manera individual.
- `resultados`: almacena los puntajes y datos asociados a la evaluación.
- `config_resultados`: controla el estado de publicación de los resultados.
- `pagos_adicionales`: registra pagos asociados a participantes agregados posteriormente.

## Relaciones principales

Las relaciones principales del sistema son:

```text
FICHAS
  │
  ├── ASESORES
  │
  └── ALUMNOS
          │
          └── RESULTADOS

LIBRES
  │
  └── RESULTADOS

CONFIG_RESULTADOS
  │
  └── Control de publicación
```

## Integridad de los datos

La base de datos utiliza restricciones y validaciones para mantener la consistencia de la información.

Entre los principales controles se encuentran:

- Claves primarias para identificar los registros.
- Claves foráneas entre tablas relacionadas.
- Restricciones de unicidad para evitar participantes duplicados.
- Validación de datos antes de realizar inserciones.
- Transacciones para asegurar que las operaciones se completen correctamente.

## Uso de PostgreSQL en el proyecto

El backend se conecta a PostgreSQL desde Node.js.

En el Sistema de Inscripciones se utiliza principalmente la librería `pg`.

El servidor ejecuta consultas SQL parametrizadas para reducir el riesgo de inyección SQL.

Ejemplo conceptual:

```javascript
const resultado = await pool.query(
  'SELECT * FROM alumnos WHERE dni = $1',
  [dni]
);
```

## Base de datos local

Para desarrollo y pruebas puede utilizarse una base de datos PostgreSQL instalada localmente.

Ejemplo:

```sql
CREATE DATABASE tarpuy_local;
```

La cadena de conexión puede configurarse mediante variables de entorno:

```env
DATABASE_URL=postgresql://postgres:TU_CLAVE@localhost:5432/tarpuy_local
```

Las credenciales reales no deben almacenarse directamente en el repositorio.

## Persistencia

La información registrada mediante los formularios se almacena en PostgreSQL y posteriormente puede ser utilizada por:

- El panel administrativo.
- El sistema de resultados.
- La exportación a Excel.
- El cálculo de rankings.
- La publicación de resultados.

## Ventajas de utilizar PostgreSQL

PostgreSQL permite:

- Organizar los datos mediante tablas relacionadas.
- Aplicar restricciones de integridad.
- Gestionar transacciones.
- Evitar duplicidad de registros.
- Realizar consultas para generar rankings y reportes.
- Mantener una estructura de datos adecuada para el crecimiento del sistema.
