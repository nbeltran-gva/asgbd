# Entorno de trabajo de la UD4: Servidor PostgreSQL con Docker Compose

Este anexo recoge únicamente las particularidades del entorno de la UD4. Para instalar Docker, iniciar y detener el servidor, comprobar su funcionamiento y conectarte con `psql`, pgAdmin o DBeaver, consulta el [anexo de PostgreSQL con Docker de la UD3](../ud3/08-anexo-postgresql-docker.md).

## 1. Despliegue de PostgreSQL con Docker Compose

1. Crea la carpeta `asgbd-postgres-ud4`, descarga en ella el [compose.yaml de la UD4](src/compose.yaml). 
2. Dentro de la carpeta `asgbd-postgres-ud4`, crea una subcarpeta `scripts`. 
3. Inicia el servicio desde la carpeta del proyecto.
4. Conectarse desde un cliente instalado en el ordenador, utiliza estos datos de conexión:

    - Servidor: `localhost`
    - Puerto: `5434`
    - Usuario: `postgres`
    - Contraseña inicial: `postgres`
    - Base de datos: `scott` o `geo`, según la actividad.

??? exemple "Entender el archivo Compose"

    ```yaml
    services:
      postgres:
        image: postgres:17
        container_name: asgbd-postgres-ud4

        environment:
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: postgres

        ports:
          - "127.0.0.1:5434:5432"

        volumes:
          - datos_postgresql:/var/lib/postgresql/data
          - ./scripts:/scripts

    volumes:
      datos_postgresql:
    ```

    | Configuración | Función |
    |---|---|
    | `postgres:17` | Utiliza PostgreSQL 17. |
    | `name` y `container_name` | Identifican el proyecto y el contenedor como `asgbd-postgres-ud4`, independientes de los de la UD3. |
    | `127.0.0.1:5434:5432` | Publica el puerto 5432 del contenedor como puerto 5434 en el ordenador. Si está ocupado, modifica el puerto de la izquierda en `compose.yaml` y utiliza el nuevo valor al conectar. |
    | `datos_postgresql` | Guarda los datos en un volumen propio de la UD4. |
    | `./scripts:/scripts` | Comparte la carpeta `scripts` del ordenador con `/scripts` dentro del contenedor. Así puedes reutilizar los archivos SQL sin copiarlos cada vez. |


!!! note "La carpeta"

    La carpeta `scripts` del ordenador está conectada a `/scripts` dentro del contenedor. Permite ejecutar con `psql` los archivos `.sql` guardados en el ordenador sin copiarlos cada vez, por ejemplo, mediante la ruta `/scripts/actividad01.sql`. Los archivos no se ejecutan automáticamente. Si trabajas solo con pgAdmin o DBeaver, esta carpeta compartida no es imprescindible.

## 2. Cargar la base de datos Scott

Los ejemplos y las [actividades de la UD4](00-actividades.md) utilizan Scott cuando trabajan con empleados o departamentos.

El guion `pg-scott-nd.sql` crea las tablas e inserta los datos, **pero no crea la base de datos**. Por eso debes crear primero una base de datos vacía llamada `scott` y ejecutar el guion conectado a ella.

1. Descarga [pg-scott-nd.sql](src/pg-scott-nd.sql) en la carpeta `scripts`.
2. Inicia el servicio desde la carpeta del proyecto:

    ```bash
    docker compose up -d
    ```
3. Crea la base de datos vacía con **una** de estas opciones:

    Desde la carpeta del proyecto, mediante Docker Compose:

    ```bash
    docker compose exec postgres createdb -U postgres scott
    ```
    O conéctate a `postgres` con `psql` o un cliente gráfico como `pgAdmin`o `DBeaver` y ejecuta:

    ```sql
    CREATE DATABASE scott;
    ```
4. Desde la carpeta del proyecto, ejecuta el guion una sola vez:

    ```bash
    docker compose exec -T postgres psql -U postgres -d scott -v ON_ERROR_STOP=1 -f /scripts/pg-scott-nd.sql
    ```
5. Comprueba las tablas y los datos:

    ```bash
    docker compose exec postgres psql -U postgres -d scott -c "\dt"
    docker compose exec postgres psql -U postgres -d scott -c "SELECT COUNT(*) FROM emp;"
    ```
    Deberías ver las tablas `dept`, `emp` y `salgrade`, y un total inicial de 14 empleados. 

!!! warning "Ejecución del guion"

    El guion crea tablas y no está preparado para ejecutarse de nuevo sobre tablas Scott existentes. Si aparece un error, revisa su mensaje antes de continuar; `ON_ERROR_STOP` detiene la ejecución ante el primer error.

## 3. Realizar las prácticas

Puedes realizar las prácticas desde la terminal o desde un cliente gráfico. En ambos casos, inicia primero el servicio de la UD4 y carga la base de datos `scott`.

### Desde la terminal

Desde la carpeta del proyecto, abre `psql` conectado a Scott:

```bash
docker compose exec postgres psql -U postgres -d scott
```

Puedes escribir las sentencias directamente en `psql` y salir con `\q`. Para conservar una solución, guárdala como archivo `.sql` en la carpeta local `scripts` y ejecútala desde la terminal. Por ejemplo:

```bash
docker compose exec -T postgres psql -U postgres -d scott -v ON_ERROR_STOP=1 -f /scripts/actividad01.sql
```

`ON_ERROR_STOP=1` detiene el guion ante errores, pero no deshace por sí solo las sentencias ya confirmadas.

### Desde un cliente gráfico

1. Abre `pgAdmin` o `DBeaver` y conecta al servidor de la UD4 con los datos del primer apartado.
2. Selecciona la base de datos `scott` y abre su editor SQL: **Query Tool** en pgAdmin o **Editor SQL** en DBeaver.
3. Escribe o abre el archivo `.sql` de la actividad y ejecuta el guion. Comprueba los resultados y los mensajes, incluidos los avisos `NOTICE`.
4. Guarda la solución como archivo `.sql` y realiza la captura solicitada en las actividades.

Para configurar la conexión gráfica, consulta el [anexo de la UD3](../ud3/08-anexo-postgresql-docker.md), utilizando el puerto y la base de datos de la UD4.

