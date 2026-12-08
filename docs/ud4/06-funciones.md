# 6. Funciones

Una **función** es una rutina almacenada en la base de datos que puede recibir parámetros y devuelve un resultado. Por ello, puede utilizarse en expresiones y consultas SQL.

Dentro de un bloque PL/pgSQL, se puede invocar una función para:

- Utilizar su resultado en una expresión.
- Asignar su resultado a una variable.
- Recoger su resultado mediante `SELECT INTO`.
- Descartar su resultado mediante `PERFORM` cuando no interesa conservarlo.

## Sintaxis básica

Esta sintaxis muestra una función básica que devuelve un único valor. Los paréntesis se escriben aunque no haya parámetros; los corchetes indican partes opcionales:

!!! quote sintaxis-ud4 tabla-sintaxis-rutinas "Sintaxis básica"

    | Operación | Sintaxis |
    |---|---|
    | Crear o modificar | <code class="language-sql"><span class="sql-keyword">CREATE</span> [<span class="sql-keyword">OR REPLACE</span>] <span class="sql-keyword">FUNCTION</span> nombre_funcion ([lista_parametros])<br><span class="sql-keyword">RETURNS</span> tipo_del_valor_devuelto <span class="sql-keyword">AS</span> $$<br>[<span class="sql-keyword">DECLARE</span><br>&nbsp;&nbsp;&nbsp;&nbsp;declaraciones;]<br><span class="sql-keyword">BEGIN</span><br>&nbsp;&nbsp;&nbsp;&nbsp;instrucciones;<br>&nbsp;&nbsp;&nbsp;&nbsp;<span class="sql-keyword">RETURN</span> expresion;<br><span class="sql-keyword">END</span>;<br>$$ <span class="sql-keyword">LANGUAGE</span> plpgsql;</code> |
    | Ejecutar | <code class="language-sql"><span class="sql-keyword">SELECT</span> nombre_funcion(argumentos);</code> |
    | Borrar | <code class="language-sql"><span class="sql-keyword">DROP FUNCTION</span> nombre_funcion(tipo_argumento);</code> |

En esta forma básica de función PL/pgSQL, `RETURNS` declara el tipo del resultado y `RETURN` lo entrega. 

Si la función declara parámetros `OUT` o `INOUT`, estos forman parte del resultado y puede omitirse `RETURNS`. Si hay varios parámetros de salida y se incluye la cláusula, el tipo de retorno debe ser `RECORD`.

PostgreSQL también permite definir funciones que devuelven conjuntos de valores o filas con `RETURNS SETOF`, o conjuntos de filas con `RETURNS TABLE`.

## Crear una función

??? example "Ejemplo: Convertir euros a pesetas"

    La función convierte euros a pesetas con el tipo oficial de 166,386 pesetas por euro y redondea el resultado a un número entero. El tipo `NUMERIC` permite realizar el cálculo decimal sin usar coma flotante.

    ```sql
    CREATE OR REPLACE FUNCTION euros_a_pesetas(euros NUMERIC)
    RETURNS NUMERIC AS $$
    BEGIN
        RETURN round(euros * 166.386);
    END;
    $$ LANGUAGE plpgsql;
    ```

    Para consultar el resultado:

    ```sql
    SELECT euros_a_pesetas(6);
    ```

## Utilizar una función

??? example "Ejemplo: Asignación del resultado de una función a una variable"

    En la base de datos `scott`, una vez creada la función `euros_a_pesetas`, este bloque asigna su resultado a la variable `pesetas` y lo muestra:

    ```sql
    DO $$
    DECLARE
        euros NUMERIC := 6;
        pesetas NUMERIC;
    BEGIN
        pesetas := euros_a_pesetas(euros);
        RAISE NOTICE '% euros equivalen a % pesetas', euros, pesetas;
    END;
    $$;
    ```

??? example "Ejemplo: Uso de una función en una expresión"

    En la base de datos `scott`, esta consulta utiliza la función anterior dentro de una expresión para calcular un complemento equivalente al 10 % del salario convertido a pesetas:

    ```sql
    SELECT ename, sal, euros_a_pesetas(sal) * 0.1 AS complemento_pesetas
    FROM emp
    WHERE empno = 7900;
    ```

??? example "Ejemplo ampliado: Recoger el resultado de una función con SELECT INTO"

    Este bloque consulta el empleado 7900 de Scott y guarda en variables sus datos y el resultado de la función. `INTO STRICT` exige que la consulta encuentre exactamente una fila:

    ```sql
    DO $$
    DECLARE
        nombre TEXT;
        salario INTEGER;
        salario_pesetas NUMERIC;
    BEGIN
        SELECT ename, sal, euros_a_pesetas(sal)
        INTO STRICT nombre, salario, salario_pesetas
        FROM emp
        WHERE empno = 7900;

        RAISE NOTICE 'Empleado: %, euros: %, pesetas: %',
            nombre, salario, salario_pesetas;
    END;
    $$;
    ```

    Como el empleado 7900 existe en los datos de Scott, el bloque muestra su nombre, salario y la conversión a pesetas.

## Ejecutar una función con PERFORM

`PERFORM` ejecuta una función dentro de PL/pgSQL cuando no interesa conservar su resultado. Es especialmente claro con funciones que devuelven `void`.

??? example "Ejemplo: Ejecutar con PERFORM una función que devuelve void"

    Esta función muestra el texto recibido y no devuelve un valor útil:

    ```sql
    CREATE OR REPLACE FUNCTION mostrar_mensaje(texto TEXT)
    RETURNS VOID AS $$
    BEGIN
        RAISE NOTICE '%', texto;
    END;
    $$ LANGUAGE plpgsql;
    ```

    Una vez creada, se puede ejecutar con `PERFORM` dentro de un bloque PL/pgSQL:

    ```sql
    DO $$
    BEGIN
        PERFORM mostrar_mensaje('Hola');
    END;
    $$;
    ```

## Eliminar una función

En PostgreSQL, una función se identifica por su nombre y los tipos de sus argumentos de entrada (`IN`, `INOUT` o `VARIADIC`); los argumentos `OUT` no forman parte de esa identidad. Al eliminarla, indica los tipos de entrada para distinguirla de posibles funciones sobrecargadas con el mismo nombre.


??? example "Ejemplo: Eliminar la función de conversión"

    Esta instrucción elimina `euros_a_pesetas(NUMERIC)`. Para volver a utilizarla en los ejemplos anteriores, será necesario crearla de nuevo.

    ```sql
    DROP FUNCTION euros_a_pesetas(NUMERIC);
    ```

## Actividades relacionadas

Realiza las actividades del bloque [Funciones](00-actividades.md#funciones).
