# 2. Guiones SQL

Un guion SQL es un archivo de texto que reúne instrucciones para ejecutarlas en orden. Permite conservar y repetir una consulta o una tarea administrativa. Puede contener sentencias SQL y bloques PL/pgSQL.

## Base de datos de prácticas: Scott

Para los ejemplos de esta unidad utilizaremos la base de datos **Scott**, que contiene información de empleados, departamentos y rangos salariales. Algunos ejemplos generales pueden crear tablas adicionales.

[Descargar el guion de Scott para PostgreSQL](src/pg-scott-nd.sql)

El guion `pg-scott-nd.sql`crea las tablas e inserta los datos de ejemplo.

### Modelo relacional

| Tabla | Columnas |
|---|---|
| `dept` | `deptno INTEGER` **(PK)**, `dname TEXT`, `loc TEXT` |
| `emp` | `empno INTEGER` **(PK)**, `ename TEXT`, `job TEXT`, `mgr INTEGER` **(FK)**, `hiredate DATE`, `sal INTEGER`, `comm INTEGER`, `deptno INTEGER` **(FK)** |
| `salgrade` | `grade INTEGER` **(PK)**, `losal INTEGER`, `hisal INTEGER` |

**PK** identifica la clave primaria y **FK**, una clave foránea. Las relaciones definidas en el guion son:

- `emp.deptno` → `dept.deptno`: un empleado puede pertenecer a un departamento; un departamento puede tener varios empleados o ninguno. `deptno` admite `NULL`.
- `emp.mgr` → `emp.empno`: relación de un empleado con su responsable, que también es un empleado. Un responsable puede tener varios empleados a su cargo y `mgr` admite `NULL`.

La tabla `salgrade` define rangos salariales mediante `losal` y `hisal`. Se puede relacionar con `emp` comparando el salario con esos límites, pero el guion no define una clave foránea entre ambas tablas.
La tabla `bonus` aparece comentada en el guion y no se crea.

## Ejecutar el guion de Scott

Descarga `pg-scott-nd.sql` y crea una base de datos de prácticas vacía llamada `scott`. 

Ejecuta el guion en esa base de datos con un usuario que tenga permisos para crear tablas en el esquema correspondiente. 

Sustituye `usuario` y `IP_DEL_SERVIDOR` por los datos de conexión.

### Desde psql

Conéctate a la base de datos de prácticas:

```bash
psql -U usuario -h IP_DEL_SERVIDOR -d scott
```

Dentro de `psql`, activa la detención ante errores y lee el archivo guardado:

```text
\set ON_ERROR_STOP on
\i pg-scott-nd.sql
```

El archivo debe estar en el directorio desde el que se ha iniciado `psql`, o debe indicarse su ruta. La configuración de `ON_ERROR_STOP` permanece activa durante la sesión.

También se puede ejecutar el archivo directamente desde la línea de comandos:

```bash
psql -U usuario -h IP_DEL_SERVIDOR -d scott -v ON_ERROR_STOP=1 -f pg-scott-nd.sql
```

La opción `ON_ERROR_STOP=1` hace que `psql` detenga la ejecución del guion si encuentra un error. Detener la ejecución no deshace por sí solo cambios ya confirmados. El guion de Scott utiliza una transacción; si se produce un error y la sesión queda en una transacción abortada, ejecuta `ROLLBACK;` antes de continuar.

### Desde pgAdmin

Abre la herramienta de consulta (*Query Tool*) de la base de datos `scott`, carga `pg-scott-nd.sql` y ejecútalo con **Execute Script**.

!!! note "Ejecución repetida"

    El guion de Scott crea tablas e inserta datos; no está preparado para ejecutarse de nuevo sobre tablas Scott que ya existan. Una vez cargados los datos, puedes ejecutar `informe_empleados.sql` de la misma forma para consultar los resultados.


## Crear un guion

Se puede utilizar un editor de texto o la herramienta de consulta de pgAdmin. 

Guarda las instrucciones con la extensión `.sql` y termina cada sentencia SQL con punto y coma.

??? example "Ejemplo: Guión SQL: Informe de empleados"

    Una vez cargada Scott, guarda este contenido como `informe_empleados.sql`. La primera consulta cuenta los empleados por departamento y la segunda muestra los que no tienen departamento:

    ```sql
    SELECT d.deptno, d.dname, COUNT(e.empno) AS numero_empleados
    FROM dept AS d
    LEFT JOIN emp AS e ON e.deptno = d.deptno
    GROUP BY d.deptno, d.dname
    ORDER BY d.deptno;

    SELECT empno, ename
    FROM emp
    WHERE deptno IS NULL
    ORDER BY empno;
    ```

    Con los datos originales del guion de Scott, la primera consulta devuelve:

    | deptno | dname | numero_empleados |
    |---|---|---:|
    | 10 | ACCOUNTING | 3 |
    | 20 | RESEARCH | 4 |
    | 30 | SALES | 6 |
    | 40 | OPERATIONS | 0 |

    `LEFT JOIN` incluye el departamento 40 aunque no tenga empleados; `COUNT(e.empno)` cuenta solo los empleados encontrados. 
    
    La segunda consulta muestra a `SMITH`, cuyo departamento es `NULL` en esta versión de Scott. Por ello, la suma del informe por departamento es 13, aunque hay 14 empleados.

## Actividades relacionadas

Utiliza los guiones SQL de este apartado para preparar Scott antes de realizar las [actividades](00-actividades.md), donde también se indican las normas de entrega.
