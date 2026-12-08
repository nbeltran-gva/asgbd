# 10. Casos reales de automatización

Estos ejemplos ilustran tareas de preparación de datos, mantenimiento y registro de cambios. Antes de aplicarlos en un entorno real, pruébalos en una base de datos de prácticas y comprueba los permisos y efectos de cada operación.

## Llenar una tabla

La creación de una tabla no presenta ningún problema. Con una simple sentencia SQL (DDL), la tendremos creada. Pero llenarla de datos es diferente. Si deseamos crear una tabla de muestra con datos de ejemplo que puedan generarse de manera conveniente, esta es una tarea sencilla mediante un procedimiento.

??? example "Ejemplo: Crear y llenar una tabla"

    Por ejemplo, si queremos crear la tabla `t_mil` con solo un campo numérico, es decir, con la siguiente estructura:

    ```sql
    CREATE TABLE t_mil (c1 INT);
    ```

    Posteriormente, queremos llenar esta tabla de manera consecutiva con los números del 1 al 1000. El procedimiento será tan sencillo como configurar un bucle que se repita 1000 veces, utilizando la variable contador para proporcionar valores a las diferentes filas en un INSERT. Dado la simplicidad del procedimiento, lo crearemos de forma anónima:

    ```sql
    DO $$
    BEGIN
        FOR i IN 1..1000 LOOP
            INSERT INTO t_mil VALUES(i);
        END LOOP;
    END $$;
    ```

    Puedes verificar que la tabla tiene 1000 filas realizando una consulta SELECT con COUNT para ver el número de filas o revisando el contenido de la tabla.

    Puedes modificar ligeramente el procedimiento anterior para crear una tabla con muchas más filas (por ejemplo, un millón). En este caso, te recomiendo que utilices la función COUNT, ya que consultar toda la tabla llevaría mucho tiempo.

## Reorganización masiva de índices

Como veremos en un tema posterior, los índices son estructuras que permiten ordenar por un campo específico o buscar un valor en ese campo. A medida que se insertan o eliminan filas, pueden quedar desorganizados.

Una buena tarea de mantenimiento puede ser reorganizar los índices para que vuelvan a ser óptimos. Organizar un índice no es un problema, pero aquí nos planteamos organizar todos los índices de las tablas de un esquema.

??? example "Ejemplo: Reorganizar los índices de un esquema"

    Lo haremos a través de un procedimiento en el que declaramos un cursor que contiene los nombres de las tablas del esquema. Luego, configuramos un bucle que recorre el cursor anterior, de modo que en f.tablename tengamos consecutivamente el nombre de todas las tablas.

    Aprovechamos esto para reorganizar los índices de las tablas. Esta operación es dinámica ya que el nombre de la tabla lo tenemos en una variable, para que se ejecute, debemos utilizar EXECUTE.

    ```sql
    CREATE OR REPLACE PROCEDURE reorg_index()
    AS
    $$
    DECLARE
        C CURSOR FOR SELECT tablename FROM pg_tables WHERE schemaname = 'public';
    BEGIN
        FOR f IN C LOOP
            EXECUTE 'REINDEX TABLE ' || f.tablename;
            RAISE NOTICE 'Tabla %s reindexada', f.tablename;
        END LOOP;
    END;
    $$ LANGUAGE plpgsql;
    ```

    Luego, deberemos ejecutar este procedimiento. Utilizando el mismo esquema de procedimiento, podríamos crear otros que actuaran sobre otros objetos del esquema.

## Creación de una tabla de incidencias sobre otra tabla

Podría ser interesante registrar todas las actualizaciones realizadas en una tabla, guardando la fecha y hora en que se realizó la modificación e, incluso, el autor que la hizo. Lo mejor sería crear un trigger que actúe después de modificar esta tabla.

??? example "Ejemplo: Registrar incidencias en emp"

    Como ejemplo, nos basaremos en la tabla `emp` de SCOTT. Primero, creamos la tabla que recogerá las incidencias sobre `emp`. La llamaremos `emp_log`, y en un principio solo guardaremos la fecha y el autor de la actualización. Por comodidad, no crearemos ninguna clave principal.

    ```sql
    CREATE TABLE emp_log
    ( dia_hora TIMESTAMP,
      autor VARCHAR(50) );
    ```

    Luego, crearemos el trigger en la tabla `emp`, de manera que después de realizar una inserción, modificación o eliminación, se insertará una nueva fila en `emp_log`.

    ```sql
    CREATE OR REPLACE FUNCTION fn_tr_emp_log()
    RETURNS TRIGGER AS $$
    BEGIN
        INSERT INTO emp_log VALUES(CURRENT_TIMESTAMP, CURRENT_USER);
        RETURN NEW;
    END;
    $$ LANGUAGE plpgsql;
    CREATE OR REPLACE TRIGGER trigger_dept_auto AFTER INSERT ON emp
    FOR EACH ROW
    EXECUTE FUNCTION fn_tr_emp_log();
    ```

    Una variante de lo anterior sería guardar también la operación que se ha realizado en la tabla: inserción, modificación o eliminación. Incluso se podría incluir el nuevo valor o el valor anterior, etc.

??? example "Ejemplo: Establecer la zona horaria"

    Hay que tener en cuenta que, por defecto, no tenemos la timezone de ‘Europe/Madrid’. Para corregirlo en la base de datos podemos utilizar:

    ```sql
    SET TIMEZONE = 'Europe/Madrid';
    ```

    También podemos corregir esto en el fichero de configuración postgresql.conf.

## Actividades relacionadas

Realiza las actividades de los bloques [Triggers](00-actividades.md#triggers) y [Procedimientos y generación de datos](00-actividades.md#procedimientos-y-generacion-de-datos).
