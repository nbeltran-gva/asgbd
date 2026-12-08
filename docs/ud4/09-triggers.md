# 9. Triggers

Como hemos definido anteriormente, un TRIGGER o disparador es un procedimiento que se dispara cuando se cumple una determinada condición, cuando se actualiza una o más filas de una tabla específica. La forma de escribir el procedimiento es utilizando PL/SQL.

La sintaxis es la siguiente:

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    CREATE [OR REPLACE] TRIGGER nombre_del_trigger
    (BEFORE | AFTER) (INSERT | DELETE | UPDATE) [OR (INSERT | DELETE |
    UPDATE) ...]
    ON nombre_de_la_tabla
    (FOR EACH ROW | FOR EACH STATEMENT)
    EXECUTE FUNCTION trigger_function();
    CREATE [OR REPLACE] FUNCTION trigger_function()
       RETURNS TRIGGER
    AS $$
    BEGIN
       instrucciones;
       RETURN (NEW | NULL);
    END;
    $$ LANGUAGE PLPGSQL;
    ```

La opción "OR REPLACE" nos permite reemplazar el trigger sin necesidad de borrarlo si queremos volver a crearlo.

"BEFORE" o "AFTER" indican cuándo se debe activar el trigger: antes de realizar la acción de inserción, eliminación o actualización, o después.

"INSERT", "DELETE" o "UPDATE" indican qué acción de actualización de la tabla desencadena (o puede desencadenar) el trigger.

Una actualización puede afectar a más de una fila. En ese caso, debemos plantearnos si el trigger se debe activar para cada actualización de cada fila o solo una vez (antes o después de actualizar). Para cada fila se puede especificar utilizando "FOR EACH ROW". Con "FOR EACH STATEMENT" se activará antes o después de todas las actualizaciones.

??? example "Ejemplo: Disparadores antes de insertar y después de borrar"

    Supongamos que queremos activar un disparador siempre antes de la inserción en la tabla `t1`, para cada fila, en caso de que la inserción no sea correcta:

    ```sql
    CREATE TRIGGER trigger1 BEFORE INSERT ON t1 FOR EACH ROW
    EXECUTE FUNCTION trigger1_function();
    ```

    Y ahora, si queremos activar otro después de borrar un conjunto de filas (por ejemplo, para actualizar otra tabla):

    ```sql
    CREATE TRIGGER trigger2 AFTER DELETE ON t1 FOR EACH STATEMENT
    EXECUTE FUNCTION trigger2_function();
    ```

Si deseamos utilizar el nuevo valor de una columna que se va a insertar o modificar, por ejemplo, para verificar si es correcto, podemos utilizar NEW, que representa toda la fila. Si queremos ver el valor antiguo de una columna de una fila que se va a borrar o modificar, podemos utilizar OLD.

??? example "Ejemplo: Impedir una reducción de salario"

    Veamos un ejemplo para evitar que a un empleado se le reduzca el salario. Solo tiene sentido controlar esto cuando se modifica la columna `sal`. No tiene sentido ni al insertar ni al borrar una fila. Y es conveniente hacerlo antes de la actualización para evitarlo:

    ```sql
    CREATE OR REPLACE FUNCTION fn_before_update_sal()
    RETURNS TRIGGER AS $$
    BEGIN
        IF NEW.sal < OLD.sal THEN
            RAISE EXCEPTION 'Le estamos reduciendo el salario';
        END IF;
        RETURN NEW;
    END;
    $$ LANGUAGE plpgsql;
    CREATE OR REPLACE TRIGGER TR_SUBE_SAL BEFORE UPDATE ON emp
    FOR EACH ROW
    EXECUTE FUNCTION fn_before_update_sal();
    ```

    Observemos también la instrucción que permite provocar la cancelación o aborto de la modificación:

    ```sql
    RAISE EXCEPTION 'Le estamos reduciendo el salario';
    ```

??? example "Ejemplo: Actualizar el número de empleados por departamento"

    Vamos a crear otro trigger. Primero, modificamos la tabla `dept`, agregando un campo llamado `numemp`, donde queremos tener el número de empleados en el departamento. Está claro que esto supondrá tener información redundante. Pero lo que podemos hacer es tener esta información redundante controlada y actualizada permanentemente.

    La sentencia de modificación de la tabla `dept` es la siguiente:

    ```sql
    ALTER TABLE dept ADD numemp INTEGER;
    ```

    Y con el trigger lograremos tener la información siempre actualizada. Inmediatamente después de realizar cualquier declaración de actualización en `emp`, podemos recalcular el número de empleados en cada departamento.

    ```sql
    CREATE OR REPLACE FUNCTION fn_trigger_cuenta_emp()
    RETURNS TRIGGER AS $$
    BEGIN
        UPDATE dept
            SET numemp = (SELECT COUNT(*)
                              FROM emp
                              WHERE emp.deptno=dept.deptno);
        RETURN NULL;
    END;
    $$ LANGUAGE plpgsql;
    CREATE OR REPLACE TRIGGER trigger_cuenta_emp AFTER INSERT OR
    DELETE OR UPDATE ON emp
    EXECUTE FUNCTION fn_trigger_cuenta_emp();
    ```

??? example "Ejemplo: Generar números de departamento"

    Otro ejemplo. Vamos a crear un trigger para poder establecer una especie de campo autonumérico. Lo haremos en la tabla `dept`, en la que los números de departamento parecen estar en incrementos de 10. Por lo tanto, crearemos un trigger que cuando se inserte en esta tabla, tomará 10 unidades más que el valor más alto.

    En este momento, el número más alto es 40. Entonces, sumará 10 y este será el nuevo valor de `deptno`. No importará si no insertamos un valor para este campo o si le damos cualquier valor. Siempre tomará el próximo número en incrementos de 10 (50, luego 60, 70, ...).

    ```sql
    CREATE OR REPLACE FUNCTION fn_trigger_dept_auto()
    RETURNS TRIGGER AS $$
    DECLARE
        i INT;
    BEGIN
        SELECT MAX(deptno) INTO i FROM dept;
        NEW.deptno := i + 10;
        RETURN NEW;
    END;
    $$ LANGUAGE plpgsql;
    CREATE OR REPLACE TRIGGER trigger_dept_auto BEFORE INSERT ON dept
    FOR EACH ROW
    EXECUTE FUNCTION fn_trigger_dept_auto();
    ```

## Actividades relacionadas

Realiza las actividades de los bloques [Triggers](00-actividades.md#triggers) y [Auditoría e integridad](00-actividades.md#auditoria-e-integridad).
