# 12. Actividades de repaso

Estas actividades repasan procedimientos, funciones, cursores y triggers sobre la base de datos **Geo**, que contiene comarcas, poblaciones e institutos de la Comunitat Valenciana. 

Descarga y carga el guion [dades_geo.sql](../ud2/src/dades_geo.sql) en una base de datos de prácticas, como en la UD2.

Si utilizas Docker Compose, consulta el [anexo de PostgreSQL con Docker](11-anexo-postgresql-docker.md) para cargar Geo y realizar las prácticas.


## Funciones

### Repaso F1

Crea la función `latitud_a_texto`, teniendo en cuenta que el resultado debe quedar como en la tabla `POBLACIONS`. La mayor dificultad puede ser conseguir que aparezcan las comillas después de los minutos y los segundos.

**Pista:** puedes concatenar las partes con `||` y usar `chr(39)` para la comilla simple y `chr(34)` para la comilla doble.

## Cursores

### Repaso C1

Crea una función llamada `poblaciones_altas` que acepte dos parámetros: el primero, de tipo texto, será el nombre de una comarca; el segundo, numérico, será una altura. La función debe mostrar las poblaciones de esa comarca cuya altura supere el valor indicado, con el nombre de cada población y su altura.

### Repaso C2

Crea una función llamada `comarcas_num_poblaciones`, sin parámetros, que muestre las comarcas en orden alfabético y el número de poblaciones de cada una.

### Repaso C3

Crea una función llamada `comarcas_num_poblaciones_num_institutos`, sin parámetros, que muestre las comarcas en orden alfabético, el número de poblaciones de cada una y el número de institutos. En la consulta:

- Debes incluir todas las poblaciones, incluso las que no tienen ningún instituto.
- Para contar las poblaciones, cuenta las poblaciones distintas: si una población tiene más de un instituto, solo debe contarse una vez.

### Repaso C4

Crea una función llamada `num_habitantes_comarca` que acepte un parámetro de tipo texto y devuelva el número de habitantes de esa comarca.

### Repaso C5

Crea una función llamada `comarcas_num_habitantes`, sin parámetros, que muestre todas las comarcas y su número de habitantes. Debes utilizar obligatoriamente la función del ejercicio anterior.

### Repaso C6

Crea una función `lista_poblaciones_por_comarca` que reciba el nombre de una comarca y muestre sus poblaciones con el número de habitantes de cada una. Pruébala con la comarca `Racó`.

```sql
SELECT lista_poblaciones_por_comarca('Racó');
```

Salida de ejemplo:

```text
Población: Ademuz -- habitantes: 1179
Población: Casas Altas -- habitantes: 149
```

### Repaso C7

Crea una función que muestre, para cada comarca y ordenadas por nombre, el promedio de altura de sus poblaciones. Al final debe devolver el número total de comarcas mostradas.

### Repaso C8

Crea una función que muestre cada población con el número de institutos que tiene, incluidas las que tienen `0`. Ordena el resultado por número de institutos y, después, por nombre de población.

### Repaso C9

Crea una función `altura_maxima_por_comarca` que reciba el nombre de una comarca y muestre la población con mayor altura y el valor de esa altura. Si hay empates, muestra todas las poblaciones empatadas.

```sql
SELECT altura_maxima_por_comarca('Alacantí');
```

### Repaso C10

Crea una función que muestre el nombre y la altura de las poblaciones cuya altura supera el promedio de todas las poblaciones.

### Repaso C11

Crea una función `diferencia_poblacion_entre_provincias` que reciba los nombres de dos provincias y devuelva el valor absoluto de la diferencia entre sus habitantes totales.

```sql
SELECT diferencia_poblacion_entre_provincias('València', 'Alacant');
```

### Repaso C12

Crea una función que muestre, ordenadas por nombre, las poblaciones que no tienen ningún instituto asociado en `instituts`.

### Repaso C13

Crea una función que muestre el promedio de habitantes de las poblaciones y, a continuación, las poblaciones cuyo número de habitantes está por debajo de ese promedio.

### Repaso C14

Crea una función `establecer_lengua` que reciba el nombre de una población, el nombre de una comarca y un carácter de lengua, y establezca esa lengua para la población. La función debe indicar si no se ha modificado ninguna fila.

```sql
SELECT establecer_lengua('Almudaina', 'Comtat', 'V');
```

### Repaso C15

Crea una función `densidad_centros` que reciba el nombre de una comarca y devuelva la cantidad de institutos por unidad de superficie, es decir, el número de institutos de la comarca dividido entre la suma de `extensio` de sus poblaciones.

```sql
SELECT densidad_centros('Plana Alta');
```

### Repaso C16

Resuelve de nuevo el repaso C15, pero utilizando un cursor explícito.

### Repaso C17

Crea una función `altura_media`, que utilice al menos un cursor explícito, para obtener la altura media de las poblaciones donde están los institutos de una comarca y con una lengua determinada. Ambos criterios se pasan como parámetros.

```sql
SELECT altura_media('Comtat', 'V');
```

### Repaso C18

Crea una función `poblaciones_grandes`, que utilice cursores, y que reciba el nombre de una comarca. Debe devolver los nombres de las poblaciones de esa comarca cuyo número de habitantes supera en un 50 % la media de habitantes de las poblaciones de su provincia.

### Repaso C19

Crea una función `centros_duo`, que utilice cursores, y que reciba el nombre de una comarca. Debe devolver la cantidad total de institutos de las dos poblaciones de esa comarca con más habitantes.

### Repaso C20

Crea una función `introducir_instituto` con seis parámetros, uno por cada columna de `instituts` y en el mismo orden: `codi`, `nom`, `adreca`, `numero`, `codpostal` y `localitat`. La función debe comprobar que:

- El código tiene exactamente 8 caracteres y comienza por `03`, `12` o `46`.
- El código postal está comprendido entre 3001 y 3999, 12001 y 12999, o 46001 y 46999.
- La población indicada existe en `poblacions`.

Si todas las comprobaciones son correctas, inserta el instituto. En caso contrario, debe rechazar la operación con un mensaje de error claro. Pruébala con casos válidos y no válidos:

```sql
SELECT introducir_instituto('46000000', 'Institut de prova', 'Carrer Major', 's/n', 46001, 'Xàtiva');
SELECT introducir_instituto('03000000', 'Institut de prova', 'Carrer Major', 's/n', 3001, 'Castelló de la Plana');
```

## Triggers

### Repaso T1

Crea un trigger llamado `TR_ALT_POS` que compruebe que la altura de una nueva población sea estrictamente positiva. La función asociada al trigger puede llamarse `altura_positiva`.

### Repaso T2

Modifica el ejercicio anterior para que también compruebe la altura cuando se modifica una población.

### Repaso T3

Crea un trigger llamado `TR_EXT_0_1000` que controle que la extensión de una población esté siempre entre 0 y 1000, tanto al insertar una población como al modificarla. En lugar de generar un error, ajusta el valor: si supera 1000, asígnale 1000; si es negativo, asígnale 0. Para ello, modifica `NEW.extensio`. Como la función del trigger siempre devuelve `NEW`, se utilizará el valor ajustado. Llama `extension_0_1000` a la función del trigger.

### Repaso T4 

En la tabla `POBLACIONS3`, el tipo `lat` controla que la latitud introducida sea correcta. En la tabla `POBLACIONS`, en cambio, la latitud es de tipo `VARCHAR(50)`, por lo que se podría introducir fácilmente un valor incorrecto. Crea un trigger que compruebe que la latitud de `POBLACIONS` sea válida al insertarla o modificarla. Debe verificar que:

- Los caracteres 1 y 2 representan los grados, que deben estar entre `00` y `90`.
- El carácter 3 es `º`.
- Los caracteres 4 y 5 representan los minutos, que deben estar entre `00` y `59`.
- El carácter 6 es `'`.
- Los caracteres 7 y 8 representan los segundos, que deben estar entre `00` y `59`.
- El carácter 9 es `"`.
- El carácter 10 es `N` o `S`.

Si no se cumple alguna de estas condiciones, debe mostrarse un error que indique que la latitud debe estar entre `00º00'00"N` y `90º00'00"N`, o entre `00º00'00"S` y `90º00'00"S`.

### Repaso T5

Crea una tabla `provincies` con las columnas `nom` y `habitants`, e inicialízala con los habitantes de cada provincia calculados a partir de `poblacions` y `comarques`. Crea un trigger que, después de insertar una población en `poblacions`, sume sus habitantes a la provincia de su comarca.

### Repaso T6

Crea un trigger que impida modificar el nombre de una población de `poblacions` cuando ya tiene una comarca asignada. Si se intenta, la operación debe rechazarse con un mensaje de error claro.

### Repaso T7

Crea un trigger que impida insertar un instituto en `instituts` cuando su población no existe en `poblacions`. Debe mostrar un mensaje de error propio. Comprueba que el mensaje es el de tu trigger y no el de la clave externa.

### Repaso T8

Crea un trigger `mod_llen` que avise, con un mensaje, cuando una población cambie de lengua. El mensaje debe indicar el nombre de la población, la lengua anterior y la nueva. No debe mostrar nada si la lengua no cambia.

### Repaso T9

Crea una tabla `audit_institut` y un trigger que registre todas las inserciones, modificaciones y eliminaciones de `instituts`. La tabla debe contener:

| Columna | Contenido |
|---|---|
| `num_a` | Clave primaria autonumérica. |
| `operacio` | Tipo de operación: `INSERT`, `UPDATE` o `DELETE`. |
| `codi_institut` | Código del instituto afectado. |
| `usuari` | Usuario que realiza la operación; utiliza `current_user`. |
| `data_op` | Fecha y hora de la operación; utiliza `now()`. |

Realiza al menos una operación de cada tipo y consulta la tabla de auditoría.

### Repaso T10

Crea una tabla `audit_poblacions` con las columnas `nom` (nombre de la población), `data_mod` (fecha de la modificación) y `poblacio_anterior`. Crea un trigger que, cuando se actualice la columna `poblacio` en `poblacions`, registre una fila solo si la nueva cifra supera en más de un 10 % la anterior. En la fila se guarda la cifra anterior.
