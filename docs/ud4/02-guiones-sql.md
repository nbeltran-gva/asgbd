# 2. Guiones SQL

Un guion SQL es un archivo de texto que reúne instrucciones para ejecutarlas en orden. Permite conservar y repetir una consulta o una tarea administrativa. Puede contener sentencias SQL y bloques PL/pgSQL.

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

Para crear la base de datos Scott necesaria para las actividades y los ejemplos, carga el guion `pg-scott-nd.sql` siguiendo las instrucciones del [anexo de PostgreSQL con Docker](11-anexo-postgresql-docker.md).
