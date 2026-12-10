# Anexo: sentencias DQL y DML

Las sentencias SQL permiten consultar y modificar los datos almacenados en una base de datos. En este anexo utilizaremos la [base de datos Scott](12-base-datos-scott.md), con las tablas `emp`, `dept` y `salgrade`.

| Grupo | Finalidad | Sentencias |
|---|---|---|
| **DQL** (*Data Query Language*) | Consultar datos. | `SELECT` |
| **DML** (*Data Manipulation Language*) | Insertar, modificar y eliminar datos. | `INSERT`, `UPDATE`, `DELETE` |

Esta clasificación separa las consultas DQL de las operaciones DML. Algunas fuentes incluyen también `SELECT` dentro de DML.

En los bloques de sintaxis, los nombres como `tabla`, `columna` y `condicion` son ejemplos que deben sustituirse. Los elementos entre corchetes son opcionales y la barra vertical (`|`) separa alternativas; no escribas los corchetes ni la barra en la sentencia.

## 1. DQL: consultar datos

La DQL permite recuperar información sin modificar los datos. Su sentencia principal es `SELECT`, que puede combinarse con cláusulas para filtrar, agrupar y ordenar los resultados.

Las cláusulas principales son `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` y `OFFSET`. También se pueden relacionar tablas mediante `JOIN`.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    SELECT columnas
    FROM tabla;
    ```

`SELECT` indica qué columnas se quieren obtener y `FROM` señala la tabla que se consulta.

!!! quote sintaxis-ud4 "Sintaxis ampliada"

    ```sql
    SELECT [DISTINCT] columnas
    [FROM tabla
        [[tipo_de_join] JOIN otra_tabla ON condicion_union]]
    [WHERE condicion_filas]
    [GROUP BY columnas_agrupacion]
    [HAVING condicion_grupos]
    [operador_de_conjuntos otra_consulta]
    [ORDER BY columnas_orden [ASC | DESC]]
    [LIMIT cantidad]
    [OFFSET cantidad];
    ```

    - Las cláusulas entre corchetes son opcionales.
    - `tipo_de_join` puede ser, por ejemplo, `INNER` o `LEFT`.
    - `operador_de_conjuntos` puede ser `UNION`, `INTERSECT` o `EXCEPT`.
    

Esta es una síntesis: para todas las variantes, consulta la [sintaxis de SELECT de PostgreSQL](https://www.postgresql.org/docs/17/sql-select.html).

### SELECT: elegir columnas

Esta consulta muestra el identificador, nombre y salario de los empleados:

**Ejemplo:**

```sql
SELECT empno, ename, sal
FROM emp;
```

Para consultar todas las columnas puede utilizarse `SELECT * FROM emp;`. Es preferible indicar las columnas necesarias cuando no se requieren todas.

### WHERE: filtrar filas

`WHERE` selecciona las filas que cumplen una condición. Se pueden combinar condiciones con `AND` y `OR`:

**Ejemplo:**

```sql
SELECT ename, sal, deptno
FROM emp
WHERE deptno = 30 AND sal > 1500;
```

Entre los operadores de comparación están `=`, `<>`, `<`, `>`, `<=` y `>=`. Para comprobar si falta un valor, utiliza `IS NULL` o `IS NOT NULL`, no `= NULL`:

```sql
SELECT ename
FROM emp
WHERE deptno IS NULL;
```

`LIKE` filtra textos según un patrón: `%` representa cero o más caracteres y `_` representa exactamente un carácter. Por ejemplo, para buscar empleados cuyo nombre empieza por `A`:

```sql
SELECT ename
FROM emp
WHERE ename LIKE 'A%';
```

`LIKE` distingue entre mayúsculas y minúsculas; en PostgreSQL se puede utilizar `ILIKE` para no distinguirlas.

`BETWEEN` comprueba si un valor está dentro de un intervalo, incluidos sus dos extremos:

```sql
SELECT ename, sal
FROM emp
WHERE sal BETWEEN 1500 AND 3000;
```

### ORDER BY: ordenar resultados

`ORDER BY` ordena el resultado: `ASC` es ascendente y `DESC` descendente.

```sql
SELECT ename, sal
FROM emp
WHERE sal IS NOT NULL
ORDER BY sal DESC, empno;
```

El segundo criterio, `empno`, permite ordenar de forma estable a los empleados con el mismo salario.

### LIMIT y OFFSET: limitar resultados

- `LIMIT` establece el número máximo de filas que se devuelven. Por ejemplo, `LIMIT 5` devuelve como máximo cinco filas.
- `OFFSET` indica cuántas filas se omiten antes de empezar a devolver resultados. Por ejemplo, `OFFSET 5` omite las cinco primeras.

Estas cláusulas pueden combinarse para mostrar resultados por páginas. Conviene utilizar `ORDER BY` para que el orden sea determinista; sin él, PostgreSQL no garantiza un orden concreto.

**Ejemplo:**

```sql
SELECT ename, sal
FROM emp
WHERE sal IS NOT NULL
ORDER BY sal DESC, empno
LIMIT 5;
```

Para obtener las siguientes cinco filas de ese mismo orden, añade `OFFSET 5`. Así se omiten las cinco primeras y se devuelven hasta cinco más:

```sql
SELECT ename, sal
FROM emp
WHERE sal IS NOT NULL
ORDER BY sal DESC, empno
LIMIT 5 OFFSET 5;
```

### Funciones de agregación y GROUP BY

Las funciones de agregación calculan un resultado a partir de varias filas. Algunas habituales son `COUNT`, `SUM`, `AVG`, `MIN` y `MAX`:

**Ejemplo:**

```sql
SELECT COUNT(*) AS empleados,
       AVG(sal) AS salario_medio,
       MIN(sal) AS salario_minimo,
       MAX(sal) AS salario_maximo
FROM emp;
```

`COUNT(*)` cuenta filas; `COUNT(sal)` cuenta solo salarios no nulos. `AVG`, `MIN` y `MAX` también ignoran los valores nulos.

`GROUP BY` permite obtener un resultado para cada grupo:

```sql
SELECT deptno, COUNT(*) AS empleados
FROM emp
GROUP BY deptno;
```

### HAVING: filtrar grupos

`HAVING` filtra los grupos después de calcularlos:

**Ejemplo:**

```sql
SELECT deptno, COUNT(*) AS empleados
FROM emp
WHERE deptno IS NOT NULL
GROUP BY deptno
HAVING COUNT(*) >= 3
ORDER BY deptno;
```

En este ejemplo:

1. `WHERE` descarta los empleados sin departamento antes de agrupar.
2. `GROUP BY` reúne a los empleados de cada departamento y `COUNT(*)` cuenta sus filas.
3. `HAVING` descarta los grupos con menos de tres empleados.

La diferencia es que `WHERE` filtra filas individuales, mientras que `HAVING` filtra grupos y permite utilizar funciones de agregación como `COUNT`.

### JOIN: relacionar tablas

`JOIN` combina filas relacionadas de varias tablas. Por ejemplo, podemos obtener el departamento de cada empleado:

**Ejemplo:**

```sql
SELECT e.ename, d.dname
FROM emp e
JOIN dept d ON e.deptno = d.deptno;
```

Sin `LEFT`, `JOIN` equivale a `INNER JOIN` y muestra solo los empleados con un departamento relacionado. Para incluir también los empleados sin departamento, utiliza `LEFT JOIN`:

```sql
SELECT e.ename, COALESCE(d.dname, 'Sin departamento') AS departamento
FROM emp e
LEFT JOIN dept d ON e.deptno = d.deptno;
```

La tabla `salgrade` permite consultar el grado salarial comparando `sal` con los límites de cada tramo:

```sql
SELECT e.ename, e.sal, s.grade
FROM emp e
JOIN salgrade s ON e.sal BETWEEN s.losal AND s.hisal
ORDER BY e.ename;
```

`BETWEEN` incluye los dos límites. Esta consulta solo muestra empleados cuyo salario coincide con un tramo.

## 2. DML: modificar datos

`INSERT` añade filas, `UPDATE` modifica filas existentes y `DELETE` las elimina. Antes de probar estos ejemplos, utiliza una copia de prácticas de Scott y comprueba que el identificador `9001` no esté en uso:

```sql
SELECT * FROM emp WHERE empno = 9001;
```

Antes de ejecutar los siguientes ejemplos, inicia una transacción con `BEGIN`. Ejecútalos **en orden y en la misma conexión** y termina con `ROLLBACK` para no conservar los cambios. Consulta el [apartado de transacciones](#3-transacciones) para ver la prueba completa. Los triggers que tengas creados también se ejecutarán; utiliza una copia recién cargada si interfieren con el ejemplo.

### INSERT: añadir una fila

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    INSERT INTO tabla (columna1, columna2)
    VALUES (valor1, valor2);
    ```

**Ejemplo:**

```sql
INSERT INTO emp (empno, ename, sal, deptno)
VALUES (9001, 'PRUEBA', 1600, 10);
```

La lista de columnas indica dónde se guarda cada valor. Las columnas omitidas reciben su valor predeterminado o `NULL`, siempre que sus restricciones lo permitan.

### UPDATE: modificar una fila

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    UPDATE tabla
    SET columna = valor
    [WHERE condicion];
    ```

**Ejemplo:**

```sql
UPDATE emp
SET sal = 1700
WHERE empno = 9001;
```

`SET` indica el nuevo valor y `WHERE` selecciona la fila. Sin `WHERE`, se modifican **todas** las filas de la tabla.

### DELETE: eliminar una fila

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    DELETE FROM tabla
    [WHERE condicion];
    ```

**Ejemplo:**

```sql
DELETE FROM emp
WHERE empno = 9001;
```

Sin `WHERE`, se eliminan **todas** las filas de la tabla. Una eliminación puede fallar si otras filas la referencian mediante una clave externa.

## 3. Transacciones

Una transacción agrupa varias sentencias para confirmarlas o deshacerlas conjuntamente:

- `BEGIN` inicia la transacción.
- `COMMIT` confirma los cambios.
- `ROLLBACK` deshace los cambios que todavía no se han confirmado.

Por ejemplo, los pasos anteriores pueden ejecutarse juntos sin conservar sus cambios:

```sql
BEGIN;

INSERT INTO emp (empno, ename, sal, deptno)
VALUES (9001, 'PRUEBA', 1600, 10);

UPDATE emp
SET sal = 1700
WHERE empno = 9001;

DELETE FROM emp
WHERE empno = 9001;

ROLLBACK;
```

Si se quiere conservar el resultado de una transacción, se utiliza `COMMIT` en lugar de `ROLLBACK`. Aunque se use `ROLLBACK`, algunos efectos, como el avance de una secuencia, no se deshacen.
