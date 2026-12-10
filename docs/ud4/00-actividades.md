# 11. Actividades

Realiza las actividades en PostgreSQL con PL/pgSQL. Para los ejercicios que consulten empleados o departamentos, utiliza la base de datos Scott y cárgala siguiendo las instrucciones de [Guiones SQL](02-guiones-sql.md). Las actividades que crean tablas adicionales deben ejecutarse en esa base de datos de prácticas.

Si utilizas Docker Compose, consulta el [anexo de PostgreSQL con Docker](11-anexo-postgresql-docker.md) para cargar Scott y realizar las prácticas.

Entrega:

- Un archivo `.sql` por cada actividad. 
- Un único archivo PDF que incluya la resolución de cada actividad y una captura de su ejecución y resultado.

## Cargar un guion

### Actividad 0

- Crea la base de datos Scott y carga el guion `pg-scott-nd.sql` siguiendo las instrucciones del [anexo de PostgreSQL con Docker](11-anexo-postgresql-docker.md).

## Bloques anónimos

### Actividad 1

- Escribe un bloque anónimo que muestre los números del 20 al 10, en orden descendente e incluyendo ambos extremos.

### Actividad 2

- Escribe un bloque anónimo que muestre los números del 1 al 10 y el cuadrado de cada uno.

### Actividad 3

- Escribe un bloque anónimo que muestre los números pares del 0 al 50, incluyendo ambos extremos.

## Procedimientos

### Actividad 4

- Crea un procedimiento sin parámetros que muestre la tabla de multiplicar del 10, desde `10 × 1` hasta `10 × 10`.

### Actividad 5

- Crea un procedimiento que reciba un número entero y muestre su tabla de multiplicar desde el 1 hasta el 10.
- Pruébalo con, al menos, dos valores distintos.

### Actividad 6

- Escribe un bloque anónimo que muestre las tablas de multiplicar del 1 al 10.

## Funciones

### Actividad 7

- Crea una función que reciba una cantidad en euros y un tipo de cambio expresado en dólares por euro, y devuelva la cantidad equivalente en dólares.
- Prueba la función con un tipo de cambio indicado en la llamada.

### Actividad 8

- Crea una función que convierta una cantidad en pesetas a euros, utilizando el cambio de `166,386` pesetas por euro. 
- El resultado debe redondearse a dos decimales.

### Actividad 9

- Crea una función `max2` que reciba dos números enteros y devuelva el mayor.
- Comprueba también qué ocurre cuando ambos valores son iguales.

### Actividad 10

- Crea una función que reciba tres números enteros y devuelva el mayor utilizando `max2`.

### Actividad 11

- Crea un bloque anónimo que consulte la tabla `emp` y devuelva el salario promedio de los empleados, los salarios máximo y mínimo.

### Actividad 12

- Crea una función que reciba un número entero y determine si es primo. Debe devolver `TRUE` si lo es y `FALSE` en caso contrario. Los números menores que 2 no son primos.
- Pruébala con valores como `1`, `2`, `49` y `97`.

### Actividad 13

- Escribe un bloque anónimo que muestre los números primos del 1 al 50.
- Utiliza la función de la actividad anterior.

## Cursores y consultas

### Actividad 14

- Utiliza un cursor para mostrar el nombre de cada empleado y el de su departamento. 
- Incluye también a los empleados sin departamento e indica esa situación en la salida.

### Actividad 15

- Utiliza un cursor para mostrar el nombre de cada departamento y el número de empleados que tiene. 
- Incluye los departamentos sin empleados y muestra para ellos el valor `0`.

- Pista COALESCE

### Actividad 16

- Crea una función que calcule la mediana de los salarios de `emp`. 
- Ordena los valores antes de calcularla; si hay un número par de salarios, devuelve el promedio de los dos valores centrales.
- Comprueba el resultado: con los datos originales de Scott debe ser `1550`.

### Actividad 17

- Muestra el nombre y el salario de los cinco empleados con mayor salario. 
- Devuelve exactamente cinco filas; si hay empates en el salario, utiliza `empno` como segundo criterio para que el resultado sea determinista.

## Triggers

### Actividad 18

- Crea una tabla `num_emp` con una columna `total`
- Mantenla con una única fila e inicialízala con el número actual de empleados:

    ```sql
    CREATE TABLE num_emp (total INTEGER NOT NULL);
    INSERT INTO num_emp (SELECT count(*) FROM emp);
    ```
- Crea los triggers necesarios para mantener `total` actualizado cuando se inserten o eliminen filas de `emp`.
- Pista: puedes utilizar una sola función y un único trigger para ambas operaciones, y distinguirlas con la variable `TG_OP`.
- Comprueba el contador comparándolo con `SELECT COUNT(*) FROM emp`.

### Actividad 19

- Partiendo de `num_emp` y de los triggers de la actividad anterior, impide que una inserción o eliminación deje el total de empleados fuera del intervalo de 5 a 20, inclusive.
- Si una operación supera esos límites, debe rechazarse sin dejar los datos ni el contador en un estado incoherente. Utilizando `RAISE EXCEPTION`.
- Pista: puedes utilizar una sola función y un único trigger para ambas operaciones, y distinguirlas con la variable `TG_OP`.
- Prueba las inserciones y eliminaciones de una en una. No es necesario contemplar que varios usuarios modifiquen empleados al mismo tiempo.
- Comprueba ambos límites y verifica que el contador sigue coincidiendo con el número de filas de `emp`.

## Procesos de automatización

### Actividad 20

- Crea una tabla de enteros y sus cuadrados, con dos columnas enteras, una para el número y otra para su cuadrado.
- Crea un bloque anónimo que la rellene con los números del 1 al 100 y sus cuadrados.

### Actividad 21

Continúa el [ejemplo de creación de una tabla de incidencias](10-casos-automatizacion.md#creacion-de-una-tabla-de-incidencias-sobre-otra-tabla), ampliándolo para registrar más información y operaciones.

- Crea una tabla de auditoría de empleados que registre el usuario, la fecha y hora, la operación realizada y el identificador (`empno`) del empleado afectado. 
- Crea un trigger sobre `emp` que registre automáticamente cada `INSERT`, `UPDATE` y `DELETE`. 
- Comprueba su funcionamiento con una operación de cada tipo.

### Actividad 22

- Crea una tabla de incidencias que registre el usuario, la fecha y hora, el empleado, el salario actual y el salario que se intentó asignar.
- Crea un trigger sobre `emp` que impida reducir el salario de un empleado y registre cada intento rechazado en la tabla de incidencias.
- Ten en cuenta que, si la operación se cancela con `RAISE EXCEPTION`, se deshace también el registro de la incidencia; elige una forma de rechazar la modificación que conserve la incidencia.

