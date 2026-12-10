# Base de datos de prácticas: Scott

Para los ejemplos de esta unidad utilizaremos la base de datos **Scott**, que contiene información de empleados, departamentos y rangos salariales. Algunos ejemplos generales pueden crear tablas adicionales.

## Modelo relacional

| `dept` | `emp` | `salgrade` |
|---|---|---|
| `deptno INTEGER` **(PK)** | `empno INTEGER` **(PK)** | `grade INTEGER` **(PK)** |
| `dname TEXT` | `ename TEXT` | `losal INTEGER` |
| `loc TEXT` | `job TEXT` | `hisal INTEGER` |
| | `mgr INTEGER` **(FK)** | |
| | `hiredate DATE` | |
| | `sal INTEGER` | |
| | `comm INTEGER` | |
| | `deptno INTEGER` **(FK)** | |

**PK** identifica la clave primaria y **FK**, una clave foránea.

Las relaciones definidas en el guion son:

- `emp.deptno` → `dept.deptno`: un empleado puede pertenecer a un departamento; un departamento puede tener varios empleados o ninguno. `deptno` admite `NULL`.
- `emp.mgr` → `emp.empno`: relación de un empleado con su responsable, que también es un empleado. Un responsable puede tener varios empleados a su cargo y `mgr` admite `NULL`.

## Información de las tablas

La tabla **`emp`** contiene los datos de los empleados:

- `empno`: identificador del empleado.
- `ename`: nombre.
- `job`: puesto de trabajo.
- `mgr`: identificador del empleado que actúa como responsable; puede ser `NULL`.
- `hiredate`: fecha de contratación.
- `sal`: salario.
- `comm`: comisión; puede ser `NULL`.
- `deptno`: identificador del departamento asignado; puede ser `NULL`.

La tabla **`dept`** contiene los departamentos:

- `deptno`: identificador del departamento.
- `dname`: nombre del departamento.
- `loc`: localidad del departamento.

La tabla **`salgrade`** define rangos salariales mediante un identificador (`grade`), un límite inferior (`losal`) y uno superior (`hisal`). Para relacionarla con `emp`, se compara el salario del empleado con esos límites; el guion no define una clave foránea entre ambas tablas.

La tabla `bonus` aparece comentada en el guion, por lo que no se crea.
