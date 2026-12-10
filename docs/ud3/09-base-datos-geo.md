# Base de datos de prácticas: Geo

En esta unidad utilizaremos la base de datos **Geo**, que contiene información de comarcas, poblaciones e institutos de la Comunitat Valenciana. Para cargarla, consulta el [anexo de PostgreSQL con Docker](08-anexo-postgresql-docker.md).

## Modelo relacional

| `comarques` | `poblacions` | `instituts` |
|---|---|---|
| `nom VARCHAR(50)` **(PK)** | `nom VARCHAR(50)` **(PK)** | `codi VARCHAR(8)` **(PK)** |
| `provincia VARCHAR(25)` | `poblacio NUMERIC(6,0)` | `nom VARCHAR(60)` |
| | `extensio NUMERIC(6,2)` | `adreca VARCHAR(100)` |
| | `altura NUMERIC(4,0)` | `numero VARCHAR(5)` |
| | `long VARCHAR(50)` | `codpostal NUMERIC(5,0)` |
| | `lat VARCHAR(50)` | `localitat VARCHAR(255)` **(FK)** |
| | `llengua CHAR(1)` | |
| | `comarca VARCHAR(50)` **(FK)** | |

**PK** identifica la clave primaria y **FK**, una clave foránea.

Las relaciones definidas en el guion son:

- `poblacions.comarca` → `comarques.nom`: una población puede tener una comarca asignada; una comarca puede tener varias poblaciones o ninguna. `comarca` admite `NULL`.
- `instituts.localitat` → `poblacions.nom`: un instituto puede tener una población asignada; una población puede tener varios institutos o ninguno. `localitat` admite `NULL`.

## Información de las tablas

La tabla **`comarques`** contiene las comarcas:

- `nom`: nombre de la comarca.
- `provincia`: provincia a la que pertenece.

La tabla **`poblacions`** contiene las poblaciones:

- `nom`: nombre de la población.
- `poblacio`: número de habitantes.
- `extensio`: superficie.
- `altura`: altura.
- `long`: longitud geográfica.
- `lat`: latitud geográfica.
- `llengua`: carácter que indica la lengua.
- `comarca`: nombre de la comarca asignada.

La provincia de una población se obtiene a través de su comarca, relacionando `poblacions.comarca` con `comarques.nom`.

La tabla **`instituts`** contiene los institutos:

- `codi`: código del instituto.
- `nom`: nombre del instituto.
- `adreca`: dirección.
- `numero`: número de la dirección.
- `codpostal`: código postal.
- `localitat`: nombre de la población donde se encuentra.
