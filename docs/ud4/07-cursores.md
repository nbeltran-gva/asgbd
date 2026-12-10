# 7. Cursores

Un cursor es una variable que nos permite desplazarnos por las filas de una consulta de SQL. 

Para repasar las consultas y las sentencias de modificación de datos, consulta el [anexo de sentencias DQL y DML](13-anexo-dql-dml.md).

Existen dos tipos de cursores: 

Los cursores explícitos deben declararse explícitamente en la sección de declaraciones. 
En cambio, los cursores implícitos no necesitan declaración; son simplemente una sentencia SQL que almacena el resultado en una variable. Los cursores implícitos llevan incorporada toda la mecánica de los cursores (declaración, apertura, uso, cierre) que debemos realizar en los explícitos.

## Cursores implícitos

Consistirán en una sentencia SQL dentro de un procedimiento o función PL/pgSQL con una cláusula especial: INTO, que va después de las columnas y antes del FROM.

Deben devolver solo un valor, o mejor dicho, una fila. Se almacenan en una variable (o variables, tantas como columnas tenga la sentencia SQL) que se colocarán después de la cláusula INTO.

??? example "Ejemplo: Contar empleados con INTO"

    Este procedimiento anónimo obtendrá el número de empleados.

    ```sql
    DO $$
    DECLARE
        n INT;
    BEGIN
        SELECT count(*) INTO n FROM emp;
        RAISE NOTICE 'Hay % empleados.', n;
    END $$;
    ```

??? example "Ejemplo: Consultar los datos de un empleado"

    Este procedimiento obtendrá el nombre y el trabajo (job) del empleado número 7900:

    ```sql
    DO $$
    DECLARE
        nom VARCHAR(10);
        feina VARCHAR(9);
    BEGIN
        SELECT ename, job INTO nom, feina FROM emp WHERE empno = 7900;
        RAISE NOTICE 'Nombre: %', nom;
        RAISE NOTICE 'Trabajo: %', feina;
    END $$;
    ```

## Cursores explícitos

Estos cursores deben declararse. En la sección de instrucciones, primero debemos abrir (OPEN) el cursor (cuando se realiza la consulta SQL y se almacena en una zona de memoria, y el cursor se coloca en la primera fila). Luego, nos desplazamos fila por fila para realizar un tratamiento específico (FETCH: recoge el valor y se coloca en la siguiente fila). Finalmente, debemos cerrar el cursor (CLOSE).

!!! quote sintaxis-ud4 "Sintaxis básica"

    ```sql
    DO $$
    DECLARE
      nom VARCHAR(10);
      cur CURSOR FOR SELECT ename FROM emp;
    BEGIN
      OPEN cur;
      ....
      FETCH cur INTO nom;
      ....
      CLOSE cur;
      ....
    END $$;
    ```

??? example "Ejemplo: Recorrer un cursor explícito"

    Lo habitual es recorrer todo el cursor. Por ejemplo, para obtener todos los nombres de los empleados utilizando un cursor, podríamos hacerlo de la siguiente manera (sería un procedimiento anónimo):

    ```sql
    DO $$
    DECLARE
        nom VARCHAR(10);
        cur CURSOR FOR SELECT ename FROM emp;
    BEGIN
        OPEN cur;
        FETCH cur INTO nom;
        WHILE found LOOP
            RAISE NOTICE '%', nom;
            FETCH cur INTO nom;
        END LOOP;
        CLOSE cur;
    END $$;
    ```

??? example "Ejemplo: Recorrer un cursor con FOR"

    Hay una variante de uso del cursor que podríamos decir que es una utilización implícita de un cursor explícito. Aunque lo declaramos (por lo tanto, es un cursor explícito), no realizamos las acciones de abrir, desplazar y cerrar el cursor. Estas acciones se realizan de forma implícita al construir un bucle como el siguiente:

    ```sql
    DO $$
    DECLARE
        cur CURSOR FOR SELECT ename FROM emp ORDER BY ename;
    BEGIN
        FOR f IN cur LOOP
            RAISE NOTICE '%', f.ename;
        END LOOP;
    END $$;
    ```

    Aquí, no es necesario declarar la variable f (que representa una fila), y la operación FETCH está implícita en el bucle FOR. Tampoco es necesario abrir ni cerrar el cursor.

El uso del cursor, además de recorrerlo, se describe de la siguiente manera:

`FETCH cur INTO var1 [, var2, ...]` nos permite acceder a los diferentes campos de las filas sucesivas del cursor y almacenar los valores en las variables var1 (y var2, etc.) que deben declararse previamente del mismo tipo.

Por ejemplo, en el penúltimo ejemplo, el cursor está definido en base a una sentencia SQL que devuelve solo una columna (ename) de tipo VARCHAR. Si devolviera dos columnas (por ejemplo, empno y ename), la sentencia FETCH debería ser `FETCH cur INTO num, nom`, donde num y nom serían de tipo INTEGER y VARCHAR(10), respectivamente.

Si utilizamos el cursor de forma implícita, como en el bucle `FOR rec_cur IN cur LOOP`, entonces la forma de acceder a un campo (por ejemplo, ename) es simplemente `rec_cur.ename`.

Para poder acabar un bucle while podemos utilizar la variable global `found`. Esta variable es booleana y nos indica si FETCH ha encontrado una nueva fila.

??? example "Ejemplo: Consultar empleados y departamentos"

    Veamos un ejemplo adicional. Queremos obtener el nombre del empleado y el nombre del departamento al que pertenecen.

    Si analizamos esto, el procedimiento anónimo es muy similar al que se muestra arriba. Ahora también queremos obtener el nombre del departamento. Lo que podemos hacer es simplemente complicar la sentencia SQL del cursor para que también obtenga el nombre del departamento.

    Esta es una buena técnica: realizamos una consulta SQL más elaborada para que la base de datos nos devuelva los datos, y así el procedimiento se vuelve más sencillo.

    ```sql
    DO $$
    DECLARE
        cur CURSOR FOR SELECT ename, dname
            FROM emp, dept
            WHERE emp.deptno = dept.deptno
            ORDER BY ename;
    BEGIN
        FOR f IN cur LOOP
            RAISE NOTICE '% -> %', f.ename, f.dname;
        END LOOP;
    END $$;
    ```

En estadística, hay dos valores centrales en una serie de datos, es decir, números que "representan" la serie de datos aproximadamente en el centro. De hecho, existe otro valor central, la moda, pero no nos interesa.

1. Media: Se define como la suma de todos los valores dividida por el número de valores.

2. Mediana: Se define como el valor que se encuentra en el medio de todos los valores, el
   valor central. Obviamente, solo tiene sentido si los valores están ordenados, ya que solo
   estará aproximadamente en el centro. Pueden darse dos posibilidades:

    - Si el número de elementos es impar, la mediana será el valor del medio, de la cual
      solo hay uno (1, 2, 3, 4, 10).
    - Si el número de elementos es par, como hay 2 valores centrales, tomamos la media
      entre estos dos valores centrales (1, 2, 3, 4, 10, 20) → 3.5.

??? example "Ejemplo: Calcular la mediana de los salarios"

    Vamos a ver un último ejemplo que está bastante elaborado. Ahora vamos a crear una función que calcule la MEDIANA de los salarios de los empleados.

    ```sql
    CREATE OR REPLACE FUNCTION MEDIANA()
    RETURNS REAL AS $$
    DECLARE
        cur CURSOR FOR SELECT sal FROM emp ORDER BY sal;
        aux REAL;
        aux1 REAL;
        i INTEGER;
        n INTEGER;
        n1 INTEGER;
    BEGIN
        OPEN cur;
        SELECT COUNT(sal) INTO n FROM emp;
        IF MOD(n, 2) = 0
        THEN
            n1 := n;
        ELSE
            n1 := n + 1;
        END IF;
        FOR i IN 1..n1/2 LOOP
            FETCH cur INTO aux;
        END LOOP;
        IF MOD(n, 2) = 0
        THEN
            FETCH cur INTO aux1;
            aux := (aux + aux1) / 2;
        END IF;
        RETURN(aux);
    END; $$ LANGUAGE plpgsql;
    ```

    Puedes verificar el resultado de la siguiente manera:

    ```sql
    SELECT MEDIANA();
    ```

    Dado que hay 14 empleados, la mediana es el promedio entre el salario del empleado 7 y el del empleado 8 (si los ordenas, verás que los salarios son 1500 y 1600).

    En resumen, lo que hace esta función es:

    - El cursor cur contiene los salarios ordenados (lo cual es esencial, como se mencionó
      anteriormente).
    - Obtenemos el número total de empleados (a través del cursor implícito) y lo almacenamos
      en n.
    - En n1, guardamos el valor de n si es par o n + 1 si es impar. De esta manera, n1 será
      siempre par.
    - Recorremos el cursor n1 / 2 veces, lo que nos coloca en el registro que está en el medio.
    - Si el número de empleados era impar, ya tenemos la mediana en aux.
    - Si el número de empleados era par, la mediana es el promedio entre aux y el siguiente valor.
      Almacenamos el siguiente valor en aux1 y calculamos el promedio entre aux y aux1.

## Actividades relacionadas

Realiza las actividades del bloque [Cursores y consultas](00-actividades.md#cursores-y-consultas).
