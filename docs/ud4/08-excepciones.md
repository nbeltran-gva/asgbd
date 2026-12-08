# 8. Excepciones


El tratamiento de excepciones consiste en prever posibles errores en un programa y proporcionar una solución para que el programa no se interrumpa cuando ocurra un error. Por ejemplo, podríamos tener problemas al dividir por cero o al intentar insertar una fila en una tabla con una clave primaria duplicada, entre otros. Si no manejamos los errores, el programa siempre se interrumpirá.

??? example "Ejemplo: División por cero sin tratamiento"

    Por ejemplo, en el siguiente procedimiento anónimo se produce un error de división por cero:

    ```sql
    DO $$
    DECLARE
        r REAL;
    BEGIN
        RAISE NOTICE 'Antes del error...';
        r := 5 / 0;
        RAISE NOTICE 'Después del error...';
    END $$;
    ```

    Salida:

    ```text
    NOTICE:  Antes del error...
    ERROR:  división por cero
    CONTEXT:  asignación PL/pgSQL «r := 5 / 0»
    función PL/pgSQL inline_code_block en la línea 6 en asignación
    SQL state: 22012
    ```

    En el momento en que ocurre esta división, la ejecución del bloque finaliza.

La definición de excepciones se realiza en la sección EXCEPTION, después de las instrucciones normales y antes de END, y tiene el siguiente formato:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    ...
    EXCEPTION
        WHEN nombre_excepción THEN
            instrucciones;
        ...
       [WHEN OTHERS THEN (para manejar todas las excepciones no
    definidas)
            instrucciones;]
    END $$;
    ```

??? example "Ejemplo: Tratar una división por cero"

    En nuestro caso, el error es una división por cero, por lo que si deseamos manejarlo, lo haremos de la siguiente manera:

    ```sql
    DO $$
    DECLARE
        r REAL;
    BEGIN
        RAISE NOTICE 'Antes del error...';
        r := 5 / 0;
        RAISE NOTICE 'Después del error...';
    EXCEPTION
        WHEN DIVISION_BY_ZERO THEN
            RAISE NOTICE 'Error: intento de división por cero.';
    END $$;
    ```

    Salida:

    ```text
    NOTICE:  Antes del error...
    NOTICE:  Error: intento de división por cero.
    DO
    ```

    El bloque PL/pgSQL se completó correctamente. Como puedes ver, en lugar de finalizar abruptamente, el bloque finaliza con nuestro mensaje.

??? example "Ejemplo: Continuar tras una excepción en un bloque anidado"

    Si no deseamos que la ejecución del programa finalice, podemos colocarlo en un bloque y así finalizará solo ese bloque:

    ```sql
    DO $$
    DECLARE
        r REAL;
    BEGIN
        RAISE NOTICE 'Antes del error...';
        BEGIN
            r := 5 / 0;
        EXCEPTION
            WHEN DIVISION_BY_ZERO THEN
                RAISE NOTICE 'Error: intento de división por cero.';
        END;
        RAISE NOTICE 'Después del error...';
    END $$;
    ```

    Salida:

    ```text
    NOTICE:  Antes del error...
    NOTICE:  Error: intento de división por cero.
    NOTICE:  Después del error...
    DO
    ```

A continuación, se presenta una tabla con algunos errores comunes:

| Código de error | Excepción | Explicación |
|---|---|---|
| `22012` | `DIVISION_BY_ZERO` | Ocurre cuando se intenta dividir un número por cero. |
| `22003` | `NUMERIC_VALUE_OUT_OF_RANGE` | Se lanza cuando una operación aritmética da como resultado un valor que excede el rango permitido para el tipo de dato numérico en uso. |
| `P0002` | `NO_DATA_FOUND` | Ocurre cuando se intenta recuperar una fila utilizando `SELECT INTO STRICT` y no se encuentra ninguna fila que coincida con los criterios. |
| `P0003` | `TOO_MANY_ROWS` | Ocurre cuando `SELECT INTO STRICT` devuelve más de una fila. |
| `24000` | `INVALID_CURSOR_STATE` | Se lanza cuando se intenta manipular un cursor que no está en un estado válido, como intentar hacer `FETCH` en un cursor que no ha sido abierto o fuera de una transacción. |
| `22P02` | `INVALID_TEXT_REPRESENTATION` | Ocurre cuando se intenta convertir una cadena en un tipo de dato no compatible, como convertir una cadena que no es numérica a un número. |

Por supuesto, hay muchos más en la [lista de códigos de error de PostgreSQL](https://www.postgresql.org/docs/current/errcodes-appendix.html).

??? example "Ejemplo: Gestionar los salarios máximos por departamento"

    Veamos otro ejemplo. Supongamos que queremos obtener al empleado que gana más en cada departamento.

    Para no complicarnos demasiado, primero construimos un cursor con todos los departamentos que recorreremos completamente.

    Y para cada departamento (es decir, dentro del bucle), queremos encontrar al empleado que gana más en ese departamento. En principio, parece que no debería haber problema.

    Sin embargo, puede haber un problema por dos razones: primero, porque puede haber más de un empleado que gane el máximo salario en el departamento (de hecho, esto ocurre en el departamento 20); y segundo, porque puede haber departamentos que no tienen ningún empleado, y en ese caso no hay un máximo salario (de hecho, esto ocurre en el departamento 40).

    Vamos a resolverlo con el manejo de excepciones y lo haremos en un solo bloque (con BEGIN y EXCEPTION) dentro del bucle:

    ```sql
    DO $$
    DECLARE
        salario INT;
        nombre VARCHAR(10);
        c CURSOR FOR SELECT * FROM dept;
    BEGIN
        RAISE NOTICE 'DEPARTAMENTO NOMBRE SALARIO';
        RAISE NOTICE '----------- ---------- ----------';
        FOR fc IN c LOOP
            BEGIN
                SELECT ename, sal INTO STRICT nombre, salario
                FROM emp
                WHERE sal = (SELECT MAX(sal) FROM emp WHERE deptno = fc.deptno);
                RAISE NOTICE '% % %', RPAD(fc.dname, 12), RPAD(nombre, 11), salario;
            EXCEPTION
                WHEN TOO_MANY_ROWS THEN
                    RAISE NOTICE 'Más de un salario máximo en %', fc.dname;
                WHEN NO_DATA_FOUND THEN
                    RAISE NOTICE 'No hay empleados en %', fc.dname;
            END;
        END LOOP;
    END; $$
    ```

    Esto mostrará los empleados con los salarios más altos en cada departamento. Si hay varios empleados con el salario máximo en un departamento, mostrará un mensaje de error. Si un departamento no tiene empleados, también mostrará un mensaje de error.

    Para que salten las excepciones tendremos que utilizar `STRICT`.

## Actividades relacionadas

Realiza las actividades del bloque [Triggers](00-actividades.md#triggers), en las que puedes utilizar `RAISE EXCEPTION` para rechazar operaciones.
