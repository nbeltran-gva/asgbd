# 1. Automatización de tareas administrativas

La administración de bases de datos incluye tareas que se repiten con frecuencia, como comprobar información, mantener los datos o realizar copias de seguridad. Automatizarlas mediante guiones permite ejecutarlas de forma consistente, reducir errores y ahorrar tiempo.

Un guion reúne instrucciones que realizan una tarea determinada. Para programar su ejecución periódica pueden utilizarse herramientas externas de planificación.

## ¿Qué tareas se pueden automatizar?

- Consultar información para supervisar el estado de la base de datos.
- Ejecutar comprobaciones y tareas de mantenimiento.
- Registrar cambios o incidencias mediante disparadores.
- Preparar copias de seguridad y comprobar sus resultados con herramientas apropiadas.

Las herramientas de PostgreSQL, como los guiones SQL, los bloques anónimos y las rutinas almacenadas, pueden combinarse con un planificador externo. Un bloque o una rutina no se ejecuta periódicamente por sí solo: debe invocarlo un cliente u otra herramienta.

## Buenas prácticas

Antes de automatizar una tarea, conviene definir qué hará, con qué frecuencia se ejecutará y qué permisos necesita. También hay que comprobar sus resultados y registrar los errores.

Prueba los guiones en un entorno de prácticas antes de aplicarlos a datos reales y revisa qué ocurre si se ejecutan más de una vez. No incluyas contraseñas en los guiones.

Para los ejemplos de la unidad utilizaremos la [base de datos de prácticas Scott](12-base-datos-scott.md).
