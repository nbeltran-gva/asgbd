# 9. Triggers o disparador

Un trigger (o disparador) es un procedimiento que se ejecuta automáticamente cuando ocurre un evento específico sobre una tabla. Los eventos pueden ser **inserción, actualización o eliminación de filas**. 

Los triggers son útiles para validar datos, mantener información redundante sincronizada o impedir ciertas operaciones.

Un trigger se compone de dos partes:

1. Una **función trigger**, escrita en PL/pgSQL, que contiene la lógica a ejecutar.
2. Una **definición trigger**, que especifica cuándo y sobre qué tabla se ejecuta la función.

## Estructura de un trigger

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    CREATE [OR REPLACE] FUNCTION nombre_funcion()
        RETURNS TRIGGER AS $$
    BEGIN
        instrucciones;
        RETURN (NEW | OLD | NULL);
    END;
    $$ LANGUAGE plpgsql;

    CREATE [OR REPLACE] TRIGGER nombre_trigger
        (BEFORE | AFTER) (INSERT | UPDATE | DELETE)
        ON nombre_tabla
        FOR EACH ROW | FOR EACH STATEMENT
        EXECUTE FUNCTION nombre_funcion();
    ```

**Componentes de la función trigger:**

- `RETURNS TRIGGER`: la función trigger siempre devuelve este tipo. 
- Devoluciones posibles: 
    - `RETURN NEW`: permite la operación y devuelve la fila modificada (solo en `INSERT` y `UPDATE`). 
    - `RETURN OLD`: permite la operación y devuelve la fila anterior (solo en `UPDATE` y `DELETE`). 
    - `RETURN NULL`: en triggers `BEFORE`, cancela la operación; en triggers `AFTER`, siempre se devuelve `NULL`.

**Componentes de trigger:**
- `BEFORE | AFTER`: `BEFORE` permite validar o modificar los datos antes de realizar la operación. `AFTER` permite realizar acciones adicionales una vez realizada la operación.
- `INSERT | UPDATE | DELETE`: indica qué eventos activarán el trigger. Pueden combinarse con `OR`.
- `FOR EACH ROW`: el trigger se ejecuta una vez por cada fila afectada. 
- `FOR EACH STATEMENT` - se ejecuta una sola vez por cada sentencia SQL, independientemente del número de filas afectadas. Por ejemplo, un `UPDATE` que modifica 20 empleados:
    - `FOR EACH ROW`: 20 ejecuciones (una por cada fila).
    - `FOR EACH STATEMENT`: 1 ejecución (una por toda la operación).

Usa `FOR EACH ROW` para validaciones o modificaciones a nivel de fila; usa `FOR EACH STATEMENT` para acciones que deben ejecutarse una sola vez, como actualizar contadores o auditoría global.

## Variables especiales en triggers

Dentro de una función trigger hay acceso a variables especiales:

**Variables especiales de fila**

`NEW` y `OLD` permiten acceder a los valores de las columnas utilizando la notación `NEW.nombre_columna` y `OLD.nombre_columna`.
En un trigger `BEFORE INSERT` o `BEFORE UPDATE`, es posible modificar los valores de `NEW` antes de que se almacenen en la tabla.

| Variable | Tipo | Descripción |
|----------|------|-------------|
| `NEW` | `RECORD` | Fila nueva en `INSERT` y `UPDATE`. Solo en triggers `FOR EACH ROW`. No existe en `DELETE`. |
| `OLD` | `RECORD` | Fila anterior en `UPDATE` y `DELETE`. Solo en triggers `FOR EACH ROW`. No existe en `INSERT`. |


**Variables especiales de operaciones sobre la tabla**

| Variable | Tipo | Descripción |
|----------|------|-------------|
| `TG_OP` | `TEXT` | Evento que disparó el trigger: `'INSERT'`, `'UPDATE'`, `'DELETE'` o `'TRUNCATE'`. |
| `TG_NAME` | `NAME` | Nombre del trigger que se ha disparado. |
| `TG_WHEN` | `TEXT` | Cuándo actúa el trigger: `'BEFORE'`, `'AFTER'` o `'INSTEAD OF'`. |
| `TG_LEVEL` | `TEXT` | Nivel de ejecución: `'ROW'` (por fila) o `'STATEMENT'` (por sentencia). |
| `TG_RELID` | `OID` | Identificador único de la tabla o vista. El OID identifica el objeto dentro de la base de datos.|
| `TG_TABLE_NAME` | `NAME` | Nombre de la tabla sobre la que actúa el trigger. |
| `TG_TABLE_SCHEMA` | `NAME` | Esquema al que pertenece la tabla. |

**Variables especiales de argumentos**

| Variable | Tipo | Descripción |
|----------|------|-------------|
| `TG_NARGS` | `INTEGER` | Número de argumentos recibidos por la función (uso avanzado). |
| `TG_ARGV` | `TEXT[]` | Array con los argumentos recibidos (uso avanzado). Se accede como `TG_ARGV[0]`, `TG_ARGV[1]`, etc. |

**En la práctica**, se utilizan principalmente `NEW`, `OLD`, `TG_OP` y también resulta útil `TG_TABLE_NAME` cuando una misma función trigger se utiliza en varias tablas. Las demás variables se emplean en situaciones más específicas.

## Qué debe devolver una función trigger

Una función trigger debe devolver `NULL` o un `RECORD` con la misma estructura que la fila de la tabla. El valor devuelto depende del tipo de trigger, el momento de ejecución y la operación.

**Tabla de valores de retorno:**

![Tabla de valores de retorno en triggers de PostgreSQL](img/valores_retorno_triggers_postgresql.png)

**Notas importantes:**

- En un trigger `BEFORE` a nivel de fila (`FOR EACH ROW`), si devuelves `NULL`, se cancela la operación para esa fila (y en `DELETE`, no se intentarán eliminar más filas).
- Si devuelves un valor distinto de `NULL`, se procede con la operación usando ese valor. Esto es útil para modificar la fila: por ejemplo, `NEW.sal := NEW.sal + 500` en un `UPDATE`.
- Los triggers `AFTER` a nivel de fila y los triggers a nivel de sentencia ignoran siempre el valor devuelto, por eso lo mejor es devolver `NULL`.
- En triggers `FOR EACH STATEMENT`, el valor devuelto siempre se ignora, independientemente del momento de ejecución (`BEFORE` o `AFTER`). Por eso siempre devuelven `NULL`. La lógica importante está dentro de la función, no en el retorno.


## Ejemplos

??? example "Ejemplo: Validar antes de insertar"

    Supongamos que queremos evitar que se inserte un empleado con un salario negativo. Un trigger `BEFORE INSERT` puede validar esto:

    ```sql
    CREATE OR REPLACE FUNCTION fn_before_insert_emp()
        RETURNS TRIGGER AS $$
    BEGIN
        IF NEW.sal < 0 THEN
            RAISE EXCEPTION 'El salario no puede ser negativo';
        END IF;
        RETURN NEW;
    END;
    $$ LANGUAGE plpgsql;

    CREATE OR REPLACE TRIGGER tr_before_insert_emp 
        BEFORE INSERT ON emp
        FOR EACH ROW
        EXECUTE FUNCTION fn_before_insert_emp();
    ```

    Si intentas insertar un empleado con salario negativo, el trigger rechazará la operación. Y RAISE EXCEPTION provoca un error y cancela la sentencia que estaba intentando insertar el empleado.

Veamos un ejemplo para explicar la diferencia entre `NEW` y `OLD`.

??? example "Ejemplo: Impedir reducción de salario"

    Los triggers `BEFORE UPDATE` son útiles para validar cambios. Este impide que se reduzca el salario de un empleado:

    ```sql
    CREATE OR REPLACE FUNCTION fn_before_update_sal()
        RETURNS TRIGGER AS $$
    BEGIN
        IF NEW.sal < OLD.sal THEN
            RAISE EXCEPTION 'No se puede reducir el salario de un empleado';
        END IF;
        RETURN NEW;
    END;
    $$ LANGUAGE plpgsql;

    CREATE OR REPLACE TRIGGER tr_before_update_sal 
        BEFORE UPDATE ON emp
        FOR EACH ROW
        EXECUTE FUNCTION fn_before_update_sal();
    ```

    - `NEW.sal` es el nuevo valor del salario.
    - `OLD.sal` es el salario anterior.
    - Si la nueva cantidad es menor, se lanza una excepción y la actualización no se realiza.

    El trigger se ejecuta ante cualquier UPDATE de la tabla, aunque no se modifique la columna `sal`.

Veamos un ejemplo didáctico para `FOR EACH STATEMENT`. 

??? example "Ejemplo: Mantener un contador de empleados por departamento"

    Los triggers `AFTER` son útiles para mantener información redundante sincronizada. Este ejemplo mantiene actualizado el número de empleados en cada departamento.

    Primero, agregamos una columna a la tabla `dept`:

    ```sql
    ALTER TABLE dept 
    ADD COLUMN numemp INTEGER DEFAULT 0;
    ```

    Luego, creamos una función trigger que recalcule el total cada vez que cambie la tabla `emp`:

    ```sql
    CREATE OR REPLACE FUNCTION fn_trigger_actualiza_numemp()
        RETURNS TRIGGER AS $$
    BEGIN
        UPDATE dept
            SET numemp = (SELECT COUNT(*)
                          FROM emp
                          WHERE emp.deptno = dept.deptno);
        RETURN NULL;
    END;
    $$ LANGUAGE plpgsql;

    CREATE OR REPLACE TRIGGER tr_trigger_actualiza_numemp 
        AFTER INSERT OR UPDATE OR DELETE ON emp
        FOR EACH STATEMENT
        EXECUTE FUNCTION fn_trigger_actualiza_numemp();
    ```

    **Notas:**

    - El trigger se ejecuta `AFTER` cualquiera de las tres operaciones.
    - Usa `FOR EACH STATEMENT` porque la actualización de `numemp` debe hacerse una sola vez, no por cada fila.
    - Devuelve `NULL` porque es un trigger `AFTER` y no modifica datos.

    En sistemas reales conviene estudiar alternativas más eficientes y tener en cuenta las modificaciones concurrentes para garantizar la coherencia del contador. Ya que este ejemplo presenta algunas limitaciones:

    1. Recalcula el número de empleados de todos los departamentos cada vez que se modifica la tabla emp.
    2. Puede resultar poco eficiente cuando existen muchos departamentos y empleados.
    3. En escenarios con modificaciones concurrentes puede producir resultados desactualizados por problemas de visibilidad y concurrencia.


Veamos un ejemplo del trigger para ver cómo modificar `NEW`

??? example "Ejemplo: Generar valores autonuméricos"

    Este trigger genera automáticamente el número de departamento cuando se inserta uno nuevo, incrementando en 10 el valor máximo actual:

    ```sql
    CREATE OR REPLACE FUNCTION fn_trigger_dept_auto()
        RETURNS TRIGGER AS $$
    BEGIN
        SELECT MAX(deptno) INTO NEW.deptno FROM dept;
        NEW.deptno := NEW.deptno + 10;
        RETURN NEW;
    END;
    $$ LANGUAGE plpgsql;

    CREATE OR REPLACE TRIGGER tr_trigger_dept_auto 
        BEFORE INSERT ON dept
        FOR EACH ROW
        EXECUTE FUNCTION fn_trigger_dept_auto();
    ```

    - El trigger se ejecuta `BEFORE INSERT`, antes de insertar la fila.
    - Modifica `NEW.deptno` para asignarle un valor único.
    - Devuelve `NEW` para permitir que se inserte la fila modificada.

Veamos un ejemplo de trigger para utilizar `TG_OP` para múltiples operaciones

??? example "Ejemplo: Uso de trigger se dispara por varias operaciones"

    Cuando un trigger se dispara por varias operaciones (`INSERT OR UPDATE OR DELETE`), puedes usar `TG_OP` para distinguirlas dentro de la función:

    ```sql
    CREATE OR REPLACE FUNCTION fn_trigger_multi()
        RETURNS TRIGGER AS $$
    BEGIN
        IF TG_OP = 'INSERT' THEN
            RAISE NOTICE 'Se insertó una fila';
        ELSIF TG_OP = 'UPDATE' THEN
            RAISE NOTICE 'Se actualizó una fila';
        ELSIF TG_OP = 'DELETE' THEN
            RAISE NOTICE 'Se eliminó una fila';
        END IF;
        RETURN NULL;
    END;
    $$ LANGUAGE plpgsql;

    CREATE OR REPLACE TRIGGER tr_trigger_multi 
        AFTER INSERT OR UPDATE OR DELETE ON emp
        FOR EACH ROW
        EXECUTE FUNCTION fn_trigger_multi();
    ```

    **Notas:**
    - Este trigger se ejecuta `AFTER` cualquiera de las tres operaciones.
    - Usa `FOR EACH ROW` para ejecutarse por cada fila afectada (y poder distinguir la operación de cada una).
    - `TG_OP` permite ejecutar lógica diferente según el tipo de operación.

## Consideraciones importantes

- **Triggers BEFORE vs AFTER:** usa `BEFORE` para validar y modificar datos antes de la operación. Usa `AFTER` para realizar acciones adicionales después de la operación.
- **FOR EACH ROW vs FOR EACH STATEMENT:** `FOR EACH ROW` es más preciso pero más lento; `FOR EACH STATEMENT` es más eficiente cuando solo necesitas una acción por operación completa.
- **Devoluciones:** `RETURN NEW` permite la operación; `RETURN NULL` la cancela (solo en `BEFORE`). Los triggers `AFTER` siempre devuelven `NULL`.
- **Evita recursión:** un trigger puede provocar que se ejecute otro trigger si modifica una tabla sobre la que existe otro disparador. Si la función vuelve a provocar el mismo evento que la activa, puede producirse una recursión indefinida. Soluciones: diseña los triggers para que no modifiquen las mismas tablas que los activan, usa variables de control para detectar y romper ciclos, o establece límites en el nivel de anidamiento.

## Actividades relacionadas

Realiza las actividades del bloque [Triggers](00-actividades.md#triggers).

