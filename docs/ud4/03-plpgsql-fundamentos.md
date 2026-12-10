# 3. Fundamentos del lenguaje PL/pgSQL

**PL/pgSQL** es un lenguaje procedimental de PostgreSQL que amplía SQL con variables, condiciones y bucles. Permite combinar consultas y operaciones sobre los datos con instrucciones que controlan su ejecución.

PL/pgSQL permite organizar instrucciones en **bloques**. Estos pueden ejecutarse de forma puntual como **bloques anónimos** o formar parte de **procedimientos** y **funciones** almacenados en la base de datos.

- Los **bloques anónimos** se ejecutan directamente, mientras que los procedimientos y las funciones se guardan con un nombre para poder llamarlos posteriormente.
- Los **procedimientos** se invocan con `CALL` y pueden recibir parámetros, pero no pueden utilizarse en expresiones ni consultas SQL.
- Las **funciones** pueden utilizarse en expresiones o consultas SQL. En esta unidad declaramos su resultado mediante `RETURNS`; puede ser un valor escalar (`INTEGER`, `TEXT`, `DATE`, etc.), una fila, un conjunto de filas o `void` cuando no devuelven un valor útil.


PL/pgSQL también proporciona herramientas para:

- Recorrer los resultados de una consulta mediante **cursores**.
- Gestionar errores durante la ejecución mediante **excepciones**.
- Crear funciones que se ejecutan mediante **triggers o disparadores** ante eventos, como la inserción, modificación o eliminación de datos.

En este apartado se presentan la estructura de un bloque y los elementos básicos del lenguaje.

## Bloque de PL/pgSQL

Un bloque de PL/pgSQL sigue esta estructura esquemática. Los corchetes indican partes opcionales:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    [DECLARE
        declaraciones;]
    BEGIN
        instrucciones;
    [EXCEPTION
        WHEN condicion THEN
            instrucciones;]
    END;
    ```

El bloque contiene estas secciones:

- **Declaraciones** (`DECLARE`): opcional; define las variables utilizadas en el bloque.
- **Cuerpo** (`BEGIN` ... `END`): obligatorio; contiene las instrucciones principales.
- **Excepciones** (`EXCEPTION`): opcional; permite gestionar errores.

Las instrucciones terminan con punto y coma, incluido el `END;` que cierra el bloque.

## Declaración 

Una **variable** es un nombre que permite almacenar un valor y modificarlo durante la ejecución. Su tipo de dato determina qué valores puede contener, como números o fechas. Una **constante** conserva su valor inicial durante todo el bloque.

Las variables se declaran en la sección `DECLARE` de un bloque PL/pgSQL. En la siguiente sintaxis, los corchetes indican elementos opcionales y la barra vertical separa alternativas.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    nombre [CONSTANT] tipo [NOT NULL] [{DEFAULT | := | =} expresion];
    ```

Opcionalmente, se pueden indicar las siguientes propiedades:

- **Constante** (`CONSTANT`): impide modificar el valor de la variable después de su inicialización.
- **No nula** (`NOT NULL`): exige un valor inicial distinto de `NULL` y produce un error si se intenta asignar `NULL` posteriormente.
- **Valor inicial** (`DEFAULT`, `:=` o `=`): asigna un valor al entrar en el bloque. Si no se indica, la variable se inicializa a `NULL`. Esto también ocurre con una constante, por lo que conviene darle un valor inicial explícito: no podrá modificarse después.

## Tipos de datos

Una variable puede declararse con tipos de datos de PostgreSQL, entre ellos:

| Tipo | Descripción | Ejemplo de valor |
|---|---|---|
| `boolean` o `bool` | Valores lógicos `true` y `false`. | `true` |
| `char(n)` | Cadena de longitud fija determinada por `n`. Para el ejemplo, `n` debe ser al menos 2. | `'AB'` |
| `varchar(n)` | Cadena de longitud variable con un máximo de `n` caracteres. Para el ejemplo, `n` debe ser al menos 3. | `'Ana'` |
| `text` | Cadena de longitud variable sin un límite de caracteres declarado. | `'JAMES'` |
| `int` | Entero de 4 bytes. | `10` |
| `float(n)` | Número de coma flotante cuya precisión se expresa en bits. `n` puede estar entre 1 y 53: de 1 a 24 equivale a `real` y de 25 a 53, a `double precision`. | `3.14` |
| `real` | Número de coma flotante de precisión simple, almacenado en 4 bytes. | `23.5` |
| `numeric(p, s)` | Número decimal de precisión exacta. `p` es la precisión total en dígitos y `s` es la escala, habitualmente el número de cifras decimales. | `123.45` |
| `date` | Almacena una fecha. | `'2026-01-15'` |
| `time` | Almacena una hora. | `'14:30:00'` |
| `timestamp` | Almacena fecha y hora. | `'2026-01-15 14:30:00'` |

Para más información: [tipos de datos de PostgreSQL](https://www.postgresql.org/docs/current/datatype.html).

Salvo que se declare con `NOT NULL`, una variable de cualquiera de estos tipos puede contener `NULL`, que representa la ausencia de un valor conocido.

??? example "Ejemplo: Declarar variables"

    Este fragmento declara variables de distintos tipos. `v2` es una constante, `v4` no admite valores nulos y `vec6` es un array de números. Las variables sin valor inicial se inicializan a `NULL`.

    En `NUMERIC(5)`, la precisión es de 5 dígitos y la escala es 0, por lo que los valores se almacenan sin decimales. Para ejecutar el fragmento, debe formar parte de un bloque PL/pgSQL completo.

    ```sql
    DECLARE
        v1 VARCHAR;
        v2 CONSTANT TEXT := 'Hola';
        v3 NUMERIC(5) := 0;
        v4 DATE NOT NULL DEFAULT '1977-07-07';
        v5 INTEGER;
        vec6 NUMERIC(5)[];
    ```

## Operadores

Los operadores permiten realizar operaciones con variables y valores. Algunos de los más utilizados son:

| Tipo | Descripción | Ejemplo |
|---|---|---|
| Comparación | `=`, `<>` (o `!=`), `<`, `>`, `<=` y `>=` comparan valores. | `5 > 3` devuelve `true`. |
| Aritméticos | `+`, `-`, `*`, `/`, `%` y `^` realizan operaciones numéricas. | `2 ^ 3` devuelve `8`. |
| Lógicos | `AND` y `OR` combinan condiciones, mientras que `NOT` niega una condición. | `true AND NOT false` devuelve `true`. |
| Concatenación | `\|\|` une cadenas de texto. | `'Hola' \|\| ' mundo'` devuelve `'Hola mundo'`. |

Para más información: [funciones y operadores de PostgreSQL](https://www.postgresql.org/docs/current/functions.html).

La división entre enteros descarta la parte fraccionaria: `5 / 2` devuelve `2`, mientras que `5.0 / 2` devuelve `2.5`. Para comprobar si un valor es nulo, utiliza `IS NULL` o `IS NOT NULL`; una comparación con `= NULL` no devuelve `true`.

## Instrucciones

Los siguientes fragmentos de PL/pgSQL deben formar parte de un bloque completo. Las variables utilizadas deben declararse previamente, salvo las que se crean automáticamente para determinados bucles; cuando se consulte una tabla, esta debe existir.

### Asignación

Una variable previamente declarada puede recibir un valor, entre otras formas, mediante una asignación directa o a partir de una consulta:

- **Asignación directa**: aunque es posible utilizar `=` para asignar valores a variables, se recomienda usar `:=` porque permite distinguir claramente una asignación de una comparación.
- **Asignación desde una consulta**: se utiliza `SELECT INTO` para asignar las columnas de una fila a una o varias variables. `INTO` puede situarse antes o después de la lista de columnas seleccionadas.

Sin `STRICT`, si la consulta devuelve varias filas, se asigna únicamente la primera y el resto se descartan. Sin `ORDER BY`, no está determinado cuál es la primera. Si la consulta no devuelve ninguna fila, las variables reciben `NULL`.

Con `STRICT`, la consulta debe devolver exactamente una fila. En caso contrario, se produce `NO_DATA_FOUND` si no hay ninguna o `TOO_MANY_ROWS` si hay varias. Estas excepciones pueden tratarse como se explica en [Excepciones](08-excepciones.md).

En PL/pgSQL, `SELECT INTO` asigna valores a variables; no crea una tabla. Para crear una tabla a partir de una consulta se utiliza `CREATE TABLE ... AS SELECT`.

??? example "Ejemplo: Asignar valores a variables"

    Se asigna `10` a `a` y, después, la mitad de su valor a `b`. Ambas variables deben estar declaradas con tipos numéricos apropiados.

    ```sql
    a := 10;
    b := a * 0.5;
    ```

??? example "Ejemplo: Asignar el resultado de una consulta SELECT"

    La consulta asigna a `a` el salario máximo de la tabla `emp` mediante `INTO`. Si no hay valores no nulos en `sal`, `MAX` devuelve `NULL`.

    ```sql
    SELECT MAX(sal) INTO a FROM emp;
    ```

??? example "Ejemplo: Asignar varios valores"

    La consulta asigna el salario mínimo y el máximo a las variables numéricas `salario_minimo` y `salario_maximo`, respectivamente. En este caso, `INTO` aparece antes de la lista de columnas.

    ```sql
    SELECT INTO salario_minimo, salario_maximo MIN(sal), MAX(sal)
    FROM emp;
    ```

### Llamada

**Llamada a un procedimiento**

Para llamar a un procedimiento se utiliza `CALL`, seguido de su nombre y sus argumentos entre paréntesis.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    CALL nombre_procedimiento(argumentos);
    ```

**Llamada a una función**

Fuera de un bloque PL/pgSQL, se puede llamar a una función con `SELECT` para consultar su resultado:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    SELECT nombre_funcion(argumentos);
    ```

Dentro de un bloque PL/pgSQL, el resultado puede asignarse a una variable:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    a := nombre_funcion(argumentos);
    ```

También se puede recoger con `SELECT INTO`:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    SELECT nombre_funcion(argumentos) INTO a;
    ```

Si no se necesita el resultado, se utiliza `PERFORM`:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    PERFORM nombre_funcion(argumentos);
    ```

Para más ejemplos, consulta [Procedimientos](05-procedimientos.md) y [Funciones](06-funciones.md).

### Emisión de mensajes

Durante la ejecución de un bloque PL/pgSQL, `RAISE` permite emitir mensajes con distintos niveles de gravedad. Estos mensajes pueden ayudar a mostrar valores, seguir la ejecución o comunicar errores. Su visualización y registro dependen de la configuración del cliente y del servidor.

| Nivel | Uso |
|---|---|
| `DEBUG` | Información detallada para depuración. |
| `LOG` | Información destinada principalmente al registro del servidor. |
| `INFO` | Información general. |
| `NOTICE` | Aviso informativo. |
| `WARNING` | Advertencia sobre una situación que puede requerir atención. |
| `EXCEPTION` | Produce un error e interrumpe el flujo normal; puede gestionarse con una excepción. |

??? example "Ejemplo: Mostrar un mensaje"

    Este ejemplo envía un aviso con un texto fijo:

    ```sql
    RAISE NOTICE 'cadena de texto';
    ```

??? example "Ejemplo: Mostrar un valor"

    Este ejemplo muestra el valor de la variable `contador`, que debe estar declarada previamente. El símbolo `%` se sustituye por su valor.

    ```sql
    RAISE NOTICE 'El valor actual es %', contador;
    ```

??? example "Ejemplo: Emitir una advertencia"

    Este ejemplo envía un mensaje de advertencia sin interrumpir la ejecución:

    ```sql
    RAISE WARNING 'Comprueba los datos introducidos';
    ```

## Estructuras de control

Las estructuras de control permiten decidir qué instrucciones ejecutar y repetirlas según una condición o un intervalo de valores.

!!! note "Prueba los ejemplos"

    Los ejemplos de las estructuras de control pueden ejecutarse directamente en `psql` o en otros clientes, como pgAdmin. 
    
    La instrucción `DO $$ ... $$;` ejecuta un bloque anónimo sin crear una función ni un procedimiento; `$$` delimita el código del bloque.
    Su estructura y ejecución se explican en [Bloques anónimos](04-bloques-anonimos.md).

### Estructura condicional (`IF`)

**Condicional simple o doble**

`IF` ejecuta las instrucciones de `THEN` cuando la condición es verdadera. Si es falsa, ejecuta las instrucciones de `ELSE`, cuando esta cláusula existe.

Una condición que evalúa a `NULL` se trata como falsa al decidir qué rama ejecutar. Esto puede ocurrir al comparar una variable no inicializada, cuyo valor es `NULL`.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    IF condicion THEN
        sentencias;
    [ELSE
        sentencias;]
    END IF;
    ```

??? example "Pruébalo: Calcular el mayor de dos números"

    El bloque compara dos números y envía el mayor mediante `RAISE NOTICE`.

    ```sql
    DO $$
    DECLARE
        a INTEGER := 10;
        b INTEGER := 15;
        mayor INTEGER;
    BEGIN
        IF a >= b THEN
            mayor := a;
        ELSE
            mayor := b;
        END IF;
        RAISE NOTICE 'El mayor es %', mayor;
    END;
    $$;
    ```

**Condicional múltiple**

`ELSIF` permite comprobar otras condiciones cuando las anteriores no son verdaderas. Se ejecuta únicamente la primera rama cuya condición sea verdadera; si ninguna lo es, se ejecuta `ELSE` si está presente.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    IF condicion1 THEN
        sentencias1;
    ELSIF condicion2 THEN
        sentencias2;
    ...
    ELSIF condicionN THEN
        sentenciasN;
    [ELSE
        otras_sentencias;]
    END IF;
    ```

??? example "Pruébalo: Clasificar un número"

    El bloque comprueba si el número es positivo, negativo o cero y muestra el mensaje correspondiente.

    ```sql
    DO $$
    DECLARE
        numero INTEGER := -5;
    BEGIN
        IF numero > 0 THEN
            RAISE NOTICE 'El número es positivo';
        ELSIF numero < 0 THEN
            RAISE NOTICE 'El número es negativo';
        ELSE
            RAISE NOTICE 'El número es cero';
        END IF;
    END;
    $$;
    ```

??? example "Pruébalo: Las estaciones del año"

    El bloque muestra la estación meteorológica correspondiente a un mes en el hemisferio norte. Cambia el valor de `mes` para probarlo.

    ```sql
    DO $$
    DECLARE
        mes INTEGER := 4;
    BEGIN
        IF mes IN (12, 1, 2) THEN
            RAISE NOTICE 'Invierno';
        ELSIF mes IN (3, 4, 5) THEN
            RAISE NOTICE 'Primavera';
        ELSIF mes IN (6, 7, 8) THEN
            RAISE NOTICE 'Verano';
        ELSIF mes IN (9, 10, 11) THEN
            RAISE NOTICE 'Otoño';
        ELSE
            RAISE NOTICE 'El mes debe estar entre 1 y 12';
        END IF;
    END;
    $$;
    ```

### Estructuras de repetición

Un bucle repite instrucciones. Según la estructura utilizada, puede terminar al cumplirse una condición o después de recorrer un intervalo de valores.

**Bucle `LOOP`**

`LOOP` repite las instrucciones hasta que se abandona el bucle, por ejemplo, mediante `EXIT WHEN` cuando su condición es verdadera.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    LOOP
        sentencias;
        EXIT WHEN condicion;
    END LOOP;
    ```

??? example "Pruébalo: Contar con un bucle LOOP"

    El bloque muestra los números del 1 al 10. `EXIT WHEN` termina el bucle cuando `v` alcanza 10.

    ```sql
    DO $$
    DECLARE
        v INTEGER := 1;
    BEGIN
        LOOP
            RAISE NOTICE '%', v;
            EXIT WHEN v = 10;
            v := v + 1;
        END LOOP;
    END;
    $$;
    ```

**Bucle `WHILE`**

`WHILE` comprueba la condición antes de cada iteración y repite las instrucciones mientras sea verdadera. 

- Si es falsa o `NULL`, el bucle termina. 
- La condición debe poder dejar de cumplirse para evitar un bucle infinito.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    WHILE condicion 
    LOOP
        sentencias;
    END LOOP;
    ```

??? example "Pruébalo: Contar con un bucle WHILE"

    El bloque envía los números del 1 al 10. En cada iteración incrementa `v`; cuando llega a 11, la condición deja de cumplirse.

    ```sql
    DO $$
    DECLARE
        v INTEGER := 1;
    BEGIN
        WHILE v <= 10 LOOP
            RAISE NOTICE '%', v;
            v := v + 1;
        END LOOP;
    END;
    $$;
    ```

**Bucle `FOR`**

Un `FOR` con un intervalo entero recorre sus valores, incluidos ambos extremos. 

- Con `REVERSE` los recorre en orden descendente: el primer límite es el mayor y el segundo, el menor.
- La variable de control se declara automáticamente como entera y solo existe dentro del bucle.
- Los límites se evalúan una vez, al entrar en el bucle.

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    FOR variable IN valor_minimo .. valor_maximo 
    LOOP
        sentencias;
    END LOOP;

    FOR variable IN REVERSE valor_maximo .. valor_minimo 
    LOOP
        sentencias;
    END LOOP;
    ```

??? example "Pruébalo: Contar con un bucle FOR"

    El bloque envía los números del 1 al 10 mediante `RAISE NOTICE`. La variable `v` se crea automáticamente para el bucle.

    ```sql
    DO $$
    BEGIN
        FOR v IN 1 .. 10 
        LOOP
            RAISE NOTICE '%', v;
        END LOOP;
    END;
    $$;
    ```


