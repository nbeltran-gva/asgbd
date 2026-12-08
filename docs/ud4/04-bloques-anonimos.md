# 4. Bloques anónimos

Un **bloque anónimo** es un conjunto de instrucciones PL/pgSQL que se ejecuta mediante `DO`. Resulta útil para realizar tareas puntuales o probar instrucciones sin crear una función o un procedimiento almacenado.

El bloque no tiene nombre y no se guarda como una rutina reutilizable. Para ejecutarlo de nuevo, hay que volver a enviar sus instrucciones.

## Sintaxis básica

Los corchetes indican partes opcionales y no se escriben al ejecutar el bloque:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    DO $$
    [DECLARE
        declaraciones;]
    BEGIN
        instrucciones;
    [EXCEPTION
        WHEN condicion THEN
            instrucciones;]
    END;
    $$;
    ```

Los delimitadores `$$` marcan el principio y el final de la cadena que contiene el código del bloque. Esta forma de delimitar cadenas permite escribir comillas simples dentro del código sin tener que escaparlas. También pueden utilizarse etiquetas, como `$bloque$`, siempre que sean iguales al principio y al final.

El `END;` cierra el bloque PL/pgSQL y el punto y coma después de `$$` termina la sentencia `DO`. Opcionalmente, puede indicarse el lenguaje antes del punto y coma final: `$$ LANGUAGE plpgsql;`. Normalmente se omite porque PL/pgSQL es el lenguaje predeterminado de `DO`.

??? example "Ejemplo: Ejecutar un bloque anónimo"

    Este bloque muestra el mensaje «Hola» mediante `RAISE NOTICE`.

    ```sql
    DO $$
    BEGIN
        RAISE NOTICE 'Hola';
    END;
    $$;
    ```

    `RAISE NOTICE` envía un aviso al cliente; no devuelve una fila como resultado de una consulta.

??? example "Ejemplo: Contar empleados de un departamento"

    Este bloque consulta la tabla `emp` de Scott y muestra el número de empleados del departamento 30. Con los datos originales, el resultado es `6`.

    ```sql
    DO $$
    DECLARE
        total BIGINT;
    BEGIN
        SELECT COUNT(*) INTO total
        FROM emp
        WHERE deptno = 30;

        RAISE NOTICE 'Empleados en el departamento 30: %', total;
    END;
    $$;
    ```

Para ver más ejemplos de bloques anónimos con condiciones y bucles, consulta el apartado [Estructuras de control](03-plpgsql-fundamentos.md#estructuras-de-control).


## Ejecución en psql

??? example "Ejemplo: Mostrar tres fechas en psql"

    ```bash
    psql -U usuario -h IP_DEL_SERVIDOR -d scott
    ```

    Conectado a la base de datos `scott`, este bloque guarda la fecha actual en `a` y muestra esa fecha, la de una semana después y la de cuatro semanas después. Las fechas de salida son ilustrativas y dependen del día de ejecución. Los indicadores `scott=#` y `scott$#` los muestra `psql` y no forman parte del código que se debe escribir.

    ```text
    scott=# DO $$
    scott$# DECLARE
    scott$# a DATE;
    scott$# BEGIN
    scott$# a:= CURRENT_DATE;
    scott$# RAISE NOTICE '%', a;
    scott$# RAISE NOTICE '%', a+7;
    scott$# RAISE NOTICE '%', a+28;
    scott$# END $$;
    NOTICE:  2024-10-11
    NOTICE:  2024-10-18
    NOTICE:  2024-11-08
    DO
    ```

### Metacomandos `psql`

En `psql`, los metacomandos permiten volver a ejecutar, guardar o editar el bloque anónimo. Estos comandos se escriben en el cliente y comienzan por una barra invertida; no son instrucciones SQL.

| <span class="metacomando-ud4">Metacomando</span> | Uso |
|---|---|
| `\g` | Ejecuta el contenido del búfer de consulta; si está vacío, vuelve a ejecutar la última consulta enviada. |
| `\w fichero.sql` | Guarda el búfer de consulta en un archivo; si está vacío, guarda la última consulta ejecutada. Sobrescribe el archivo si ya existe. |
| `\i fichero.sql` | Lee y ejecuta el contenido del archivo en la conexión actual. |
| `\e` | Abre el búfer de consulta en un editor; si está vacío, abre la última consulta ejecutada. Al modificar y cerrar el editor, una consulta completa terminada en `;` se ejecuta. |

Por ejemplo, inmediatamente después de ejecutar el bloque anterior, se puede guardar y ejecutar de nuevo desde `psql`:

```text
\w ej_tresfechas.sql
\i ej_tresfechas.sql
```

Al repetir un bloque que modifica datos, sus instrucciones se ejecutan de nuevo. Guardarlo en un archivo permite reutilizar su texto.

??? example "Ejemplo: Ejecutar el archivo sql desde línea de comandos"

    Una vez guardado el bloque en `ej_tresfechas.sql`, se puede ejecutar desde la línea de comandos. Sustituye `usuario` y `IP_DEL_SERVIDOR` por los datos de conexión y comprueba la ruta del archivo:

    ```bash
    psql -U usuario -h IP_DEL_SERVIDOR -d scott -f ej_tresfechas.sql
    ```

## Ejecución en pgAdmin

En pgAdmin, abre la herramienta de consulta (*Query Tool*) de la base de datos `scott`. Escribe el bloque y ejecútalo con el botón **Execute Script** o la tecla F5. 
Los avisos y errores aparecen en la pestaña **Messages**.
También puedes guardar el código en un archivo para reutilizarlo.

??? example "Ejemplo: Mostrar tres fechas en pgAdmin"

    Este es el mismo bloque del ejemplo anterior, sin los indicadores de línea de `psql`:

    ```sql
    DO $$
    DECLARE
        a DATE;
    BEGIN
        a := CURRENT_DATE;
        RAISE NOTICE '%', a;
        RAISE NOTICE '%', a+7;
        RAISE NOTICE '%', a+28;
    END $$;
    ```

## Actividades relacionadas

Realiza las actividades del bloque [Bloques anónimos](00-actividades.md#bloques-anonimos).
