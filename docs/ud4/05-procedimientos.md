# 5. Procedimientos

Un procedimiento es un conjunto de instrucciones almacenado en la base de datos con un nombre. Permite agrupar tareas y ejecutarlas tantas veces como sea necesario mediante `CALL`. Puede recibir parámetros de entrada y devolver valores mediante parámetros de salida.

## Sintaxis básica

Las siguientes instrucciones permiten definir o eliminar un procedimiento. Los corchetes indican partes opcionales; en la definición, los paréntesis se escriben incluso si no hay parámetros.

!!! quote sintaxis-ud4 tabla-sintaxis-rutinas "Sintaxis básica"

    | Operación | Sintaxis |
    |---|---|
    | Crear o modificar | <code class="language-sql"><span class="sql-keyword">CREATE</span> [<span class="sql-keyword">OR REPLACE</span>] <span class="sql-keyword">PROCEDURE</span> nombre_procedimiento ([ [<span class="sql-keyword">IN</span> &#124; <span class="sql-keyword">OUT</span> &#124; <span class="sql-keyword">INOUT</span>] [nombre_parametro] tipo [ { <span class="sql-keyword">DEFAULT</span> &#124; = } expresion ] [, ...] ])<br><span class="sql-keyword">AS</span> $$<br>[<span class="sql-keyword">DECLARE</span><br>&nbsp;&nbsp;&nbsp;&nbsp;declaraciones;]<br><span class="sql-keyword">BEGIN</span><br>&nbsp;&nbsp;&nbsp;&nbsp;instrucciones;<br><span class="sql-keyword">END</span>;<br>$$ <span class="sql-keyword">LANGUAGE</span> plpgsql;</code> |
    | Ejecutar | <code class="language-sql"><span class="sql-keyword">CALL</span> nombre_procedimiento(...);</code> |
    | Borrar | <code class="language-sql"><span class="sql-keyword">DROP PROCEDURE</span> nombre_procedimiento;</code> |

`OR REPLACE` permite sustituir la definición de un procedimiento existente con el mismo nombre y tipos de argumentos.

## Parámetros del procedimiento

En cada parámetro se puede indicar opcionalmente el modo y el nombre, seguidos del tipo de dato.

- Si se omite el modo, se considera `IN`.
- La expresión predeterminada también es opcional; no se puede especificar para parámetros `OUT`.
- Además, los parámetros de entrada que sigan a uno con valor predeterminado deben tener también un valor predeterminado.

- `IN` recibe un valor de entrada.
- `OUT` devuelve un valor al invocador.
- `INOUT` recibe un valor de entrada y devuelve el valor que tenga al finalizar el procedimiento.

Al llamar al procedimiento con `CALL` desde SQL, se deben proporcionar argumentos para los parámetros sin valor predeterminado, incluidos los `OUT`; para estos últimos se suele escribir `NULL`. Los argumentos correspondientes a parámetros con valor predeterminado pueden omitirse.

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

    `RAISE NOTICE` envía las fechas como avisos; no son valores devueltos mediante parámetros de salida. 
    
    En pgAdmin, los avisos aparecen en la pestaña **Messages** y el procedimiento se puede consultar en **Procedures** dentro del esquema `public`, tras refrescar.

??? example "Ejemplo: Devolver un valor mediante un parámetro OUT"

    El procedimiento recibe un número mediante `IN` y devuelve su cuadrado mediante `OUT`.

    ```sql
    CREATE OR REPLACE PROCEDURE cuadrado(IN numero INTEGER, OUT resultado INTEGER)
    AS $$
    BEGIN
        resultado := numero * numero;
    END;
    $$ LANGUAGE plpgsql;
    ```

    Al llamarlo directamente desde `psql` o el *Query Tool* de pgAdmin, se utiliza `NULL` como argumento para `OUT`. La llamada devuelve `25`:

    ```sql
    CALL cuadrado(5, NULL);
    ```

    Si se llama desde un bloque PL/pgSQL, se debe proporcionar una variable para recoger el parámetro de salida.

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

Los procedimientos se identifican por su nombre y por los tipos de sus parámetros de entrada (`IN` e `INOUT`). Al eliminarlos, se pueden indicar estos tipos para distinguir procedimientos con el mismo nombre; los parámetros `OUT` no son necesarios. Si el nombre no es ambiguo, se puede omitir la lista de argumentos.

??? example "Ejemplo: Eliminar el procedimiento de tres fechas"

    Esta instrucción elimina la versión de `tres_fechas` que recibe una fecha. Para volver a utilizarla, será necesario crearla de nuevo.

    ```sql
    DROP PROCEDURE tres_fechas(DATE);
    ```

## Actividades relacionadas

Realiza las actividades de los bloques [Procedimientos](00-actividades.md#procedimientos) y [Procedimientos y generación de datos](00-actividades.md#procedimientos-y-generacion-de-datos).
