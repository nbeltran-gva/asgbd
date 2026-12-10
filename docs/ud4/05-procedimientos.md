# 5. Procedimientos

Un procedimiento es un conjunto de instrucciones almacenado en la base de datos con un nombre. Permite agrupar tareas y ejecutarlas tantas veces como sea necesario mediante `CALL`. Puede recibir valores mediante parámetros.

## Sintaxis básica

Las siguientes instrucciones permiten definir o eliminar un procedimiento. Los corchetes indican partes opcionales; en la definición, los paréntesis se escriben incluso si no hay parámetros.

!!! quote sintaxis-ud4 tabla-sintaxis-rutinas "Sintaxis básica"

    | Operación | Sintaxis |
    |---|---|
    | Crear o modificar | <code class="language-sql"><span class="sql-keyword">CREATE</span> [<span class="sql-keyword">OR REPLACE</span>] <span class="sql-keyword">PROCEDURE</span> nombre_procedimiento ([nombre_parametro tipo [, ...]])<br><span class="sql-keyword">AS</span> $$<br>[<span class="sql-keyword">DECLARE</span><br>&nbsp;&nbsp;&nbsp;&nbsp;declaraciones;]<br><span class="sql-keyword">BEGIN</span><br>&nbsp;&nbsp;&nbsp;&nbsp;instrucciones;<br><span class="sql-keyword">END</span>;<br>$$ <span class="sql-keyword">LANGUAGE</span> plpgsql;</code> |
    | Ejecutar | <code class="language-sql"><span class="sql-keyword">CALL</span> nombre_procedimiento(...);</code> |
    | Borrar | <code class="language-sql"><span class="sql-keyword">DROP PROCEDURE</span> nombre_procedimiento;</code> |

`OR REPLACE` permite sustituir la definición de un procedimiento existente con el mismo nombre y tipos de argumentos.

## Parámetros del procedimiento

Para definir un parámetro, indica su nombre y su tipo de dato. Al ejecutar el procedimiento con `CALL`, proporciona los valores correspondientes en el mismo orden.

## Crear y ejecutar procedimientos

??? example "Ejemplo: Crear y ejecutar el procedimiento de tres fechas"

    El procedimiento `tres_fechas` recibe una fecha inicial y muestra esa fecha, la de una semana después y la de cuatro semanas después.

    ```sql
    CREATE OR REPLACE PROCEDURE tres_fechas (fecha_inicial DATE)
    AS $$
    BEGIN
        RAISE NOTICE '%', fecha_inicial;
        RAISE NOTICE '%', fecha_inicial + 7;
        RAISE NOTICE '%', fecha_inicial + 28;
    END;
    $$ LANGUAGE plpgsql;
    ```

    Al ejecutar lo anterior, el procedimiento se guarda en la base de datos.
    
    Podemos llamarlo con `CALL` desde `psql` o desde el *Query Tool* de pgAdmin:

    ```sql
    CALL tres_fechas(CURRENT_DATE);
    ```

    `RAISE NOTICE` envía las fechas como avisos.
    
    En pgAdmin, los avisos aparecen en la pestaña **Messages** y el procedimiento se puede consultar en **Procedures** dentro del esquema `public`, tras refrescar.

??? example "Ejemplo: Crear y ejecutar la tabla de multiplicar"

    Vamos a ver otro ejemplo. Crearemos un procedimiento que mostrará en la salida la tabla de multiplicar del 7:

    ```sql
    CREATE OR REPLACE PROCEDURE tabla_multiplicar_7()
    AS
    $$
    DECLARE
        m INT;
    BEGIN
        m := 7;
        FOR i IN 1..10 LOOP
            RAISE NOTICE 'multiplicando % x % = %', m, i, m*i;
        END LOOP;
    END;
    $$ LANGUAGE plpgsql;
    ```

    Para ejecutarlo:

    ```sql
    CALL tabla_multiplicar_7();
    ```

## Eliminar un procedimiento

Para eliminar un procedimiento, indica su nombre y, si hay varias versiones con el mismo nombre, los tipos de sus parámetros. Si el nombre no es ambiguo, se puede omitir la lista de argumentos.

??? example "Ejemplo: Eliminar el procedimiento de tres fechas"

    Esta instrucción elimina la versión de `tres_fechas` que recibe una fecha. Para volver a utilizarla, será necesario crearla de nuevo.

    ```sql
    DROP PROCEDURE tres_fechas(DATE);
    ```

## Actividades relacionadas

Realiza las actividades de los bloques [Procedimientos](00-actividades.md#procedimientos).
