# Bases de Datos — UD5: Definición de datos (DDL) e implementación del diseño

**Ciclo:** CFGS Desarrollo de Aplicaciones Web (DAW) — 1.º curso
**Módulo:** Bases de Datos (0484)
**Unidad didáctica:** 5 — Bases de datos relacionales
**Duración:** 24 horas · 2.ª evaluación
**Curso:** 2026-2027

## Vinculación con RA y CE

**RA2.** *Crea bases de datos definiendo su estructura y las características de sus elementos según el modelo relacional* (RD 686/2010, en la redacción dada por el RD 405/2023, anexo I).

| CE | Criterio de evaluación (redacción vigente) | Apartado |
|----|--------------------------------------------|----------|
| RA2.a | Se ha analizado el formato de almacenamiento de la información | Apartado 1 |
| RA2.b | Se han creado las tablas y las relaciones entre ellas | Apartados 1, 2, 5 y 7 |
| RA2.c | Se han seleccionado los tipos de datos adecuados | Apartado 2 |
| RA2.d | Se han definido los campos clave en las tablas | Apartados 3 y 5 |
| RA2.e | Se han implantado las restricciones reflejadas en el diseño lógico | Apartados 3, 5, 6 y 7 |
| RA2.f | Se han creado vistas | Apartado 9 |
| RA2.g | Se han creado los usuarios y se les han asignado privilegios | Apartado 10 |
| RA2.h | Se han utilizado asistentes, herramientas gráficas y los lenguajes de definición y control de datos | Apartados 0, 1, 8 y 10 |

## Al terminar esta unidad sabrás...

- Convertir un esquema como los de la UD3 en una base de datos que funciona, escribiendo tú cada sentencia.
- Elegir el tipo de dato de cada columna y explicar por qué ese y no otro.
- Declarar claves primarias, claves alternativas y claves ajenas, con lo que debe pasar al borrar.
- Hacer que la base de datos rechace sola los datos que no deben entrar, y demostrarlo.
- Crear vistas, usuarios y permisos.
- Usar la herramienta gráfica sin dejar de entender el SQL que escribe por ti.
- Entregar un guion que cualquiera puede ejecutar desde cero y obtiene lo mismo que tú.

## Cómo está organizada la unidad

En la UD3 decidiste **qué** tablas hacían falta. En la UD4 consultaste tablas que ya estaban hechas. Aquí las construyes.

La unidad tiene **dos tramos**, porque en medio te vas a la empresa:

| Tramo | Apartados | Qué construyes |
|---|---|---|
| Primero, antes de la formación en empresa | 0 a 3 | Tablas sueltas bien hechas: tipos, claves y datos obligatorios |
| Segundo, a la vuelta | 4 a 10 | Las tablas se relacionan y se protegen; herramienta gráfica, vistas y usuarios |

El apartado 4 está pensado para el primer día de la vuelta: en veinte minutos te deja donde lo dejaste.

Toda la teoría trabaja sobre un caso que ya conoces: la **biblioteca municipal** de la UD3, con sus lectores, sus libros, sus ejemplares y sus préstamos. Las filas son las mismas que viste allí.

!!! info "Tres sentencias prestadas de la UD6"
    Para comprobar que una tabla rechaza lo que debe, hay que intentar meterle un dato malo. Eso se hace con `INSERT`, que pertenece a la UD6. Aquí la usamos solo como **herramienta de prueba**, explicada en lo justo la primera vez que aparece. Lo que se evalúa en esta unidad es la definición de la base de datos, no el manejo de los datos.

---

<div style="page-break-before: always;"></div>

## Apartado 0. Puesta en marcha

Necesitas lo mismo que en la UD4: MySQL Server arrancado y MySQL Workbench con una conexión que funcione. Si cambias de equipo o algo no arranca, la [guía de instalación de MySQL Server y MySQL Workbench](../recursos/instalacion-mysql-workbench.md) lo explica paso a paso.

### Comprueba que el servidor responde

1. Abre Workbench y haz clic en tu conexión.
2. Escribe la contraseña de `root`. Es la que **tú** elegiste al instalar: cada equipo tiene la suya.
3. En la pestaña de consulta, escribe esta sentencia y ejecútala con el rayo del cursor (apartado 5 de la guía):

```sql
SHOW DATABASES;
```

`SHOW DATABASES` lista las bases de datos que hay en tu servidor.

Resultado:

```text
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| tiendadaw          |
+--------------------+
```

Cómo leerlo:

- `tiendadaw` es la tuya de la UD4. Tiene que estar: la leeremos varias veces. Si no aparece, vuelve a cargar el guion del apartado 0 de la [UD4](ud4-consultas-sql.md).
- Las otras cuatro son del propio gestor. No se tocan.
- Si hiciste el cuaderno de prácticas, verás también `transporte`. Es normal.

### Prepara tu carpeta y tu guion

Un **guion** (en inglés, *script*) es un fichero de texto con sentencias SQL, una detrás de otra, que se ejecutan de arriba abajo. Su nombre acaba en `.sql`. En esta unidad todo tu trabajo vive en guiones guardados, no en pestañas sueltas que se pierden al cerrar.

1. Crea en Documentos una carpeta que se llame `bbdd-ud5`.
2. En Workbench, abre una pestaña de consulta nueva con **Ctrl+T**.
3. Guárdala con el menú **File → Save Script As…**, dentro de `bbdd-ud5`, con el nombre `biblioteca.sql`.
4. Repite los pasos 2 y 3 para un segundo fichero: `pruebas.sql`.

**Comprobación.** Las dos pestañas muestran el nombre de su fichero. En la carpeta `bbdd-ud5` hay dos ficheros.

A partir de ahora, **Ctrl+S** guarda la pestaña en la que estás. Otro día, abre cada fichero con **File → Open SQL Script…**.

**Si trabajas en dos equipos** (el del aula y el de casa), no copies la carpeta a mano. Cuando aceptes la tarea `bbdd-ud5` (el enlace estará en Classroom), guarda tus guiones dentro de la carpeta de ese repositorio. La costumbre tiene dos mitades. **Al terminar**, sube lo que has hecho (apartado 3.4 de la [guía de Git](../recursos/guia-git-entregas.md)). **Al empezar** en el otro equipo, trae antes lo que subiste: desde dentro de la carpeta del repositorio, escribe `git pull --no-rebase --no-edit`, la orden que explica el apartado 5.5 de la guía. La primera vez que uses un equipo no hay carpeta que actualizar: se clona el repositorio (apartado 3.2). Si empiezas a trabajar sin traer lo último, tu siguiente envío será rechazado, y ese mismo apartado 5.5 dice cómo arreglarlo.

| Fichero | Qué va dentro | Cómo se ejecuta |
|---|---|---|
| `biblioteca.sql` | Solo las sentencias que **construyen** la base de datos | Entero, con el primer rayo, sin seleccionar nada |
| `pruebas.sql` | Las sentencias sueltas con las que pruebas y miras | Una a una, con el rayo del cursor |

La primera línea de `pruebas.sql` será `USE biblioteca;` en cuanto la base exista (apartado 1). Ejecútala cada vez que abras Workbench.

### Las tres bases de datos de la unidad

| Base | Para qué | Regla |
|---|---|---|
| `biblioteca` | La que construyes en la unidad | La crea y la rehace tu guion |
| `pruebas_ud5` | Experimentos de un rato | Se puede borrar siempre |
| `tiendadaw` | La de la UD4 | **Solo se mira.** Los resultados de la UD4 dependen de sus datos. El examen de la evaluación también pregunta consultas, pero sobre otra base que se te dará ese día |

### Cómo se leen los resultados y los errores

Debajo de cada sentencia de estos apuntes está lo que devuelve el servidor, copiado tal cual. En Workbench las filas se ven en una rejilla, con los mismos datos.

Muchas sentencias de esta unidad **no devuelven filas**: crean o cambian algo. En ese caso no hay rejilla. Mira el panel **Output**, abajo: cada sentencia ejecutada tiene su línea, con una marca verde si ha ido bien y una roja si ha fallado.

Los errores salen aquí con esta forma:

```text
ERROR 1007 (HY000): Can't create database 'biblioteca'; database exists
```

En el panel Output de Workbench el mismo error se lee `Error Code: 1007. Can't create database 'biblioteca'; database exists`. El número y el texto son los mismos. El código entre paréntesis es otra manera de numerar el error: no lo necesitas.

En esta unidad vas a provocar errores a propósito. Un error esperado es una buena noticia: quiere decir que la base de datos se defiende.

---

<div style="page-break-before: always;"></div>

## Apartado 1. Del esquema a la base de datos

### Apartado 1.1. Tres familias de sentencias

El SQL se reparte en familias según para qué sirve cada sentencia. Ya has usado dos sin saberlo: están en el guion de TiendaDAW que pegaste en la UD4.

| Familia | Nombre | Para qué sirve | Sentencias | ¿La has usado? |
|---|---|---|---|---|
| **DDL** | Lenguaje de definición de datos | Crear, cambiar y borrar la **estructura**: bases, tablas, columnas, claves | `CREATE`, `ALTER`, `DROP` | Sí: `CREATE TABLE clientes (...)` |
| **DML** | Lenguaje de manipulación de datos | Trabajar con las **filas**: meter, cambiar, borrar y consultar | `INSERT`, `UPDATE`, `DELETE`, `SELECT` | Sí: toda la UD4 fue `SELECT` |
| **DCL** | Lenguaje de control de datos | Decidir **quién** puede hacer qué | `GRANT`, `REVOKE` | Todavía no (apartado 10) |

La diferencia entre las dos primeras es la de la UD3 entre esquema e instancia. El DDL escribe el esquema: lo que se diseña una vez. El DML mueve la instancia: las filas de hoy.

En ese guion hay además dos líneas que no son de ninguna familia: `SET NAMES` y `USE`. No crean ni cambian nada en la base; preparan la conexión para lo que viene detrás.

Esta unidad es de DDL, con un apartado de DCL al final.

### Apartado 1.2. Crear, elegir y borrar una base de datos

Una **base de datos** es, para el gestor, un contenedor con nombre donde viven tablas. MySQL la llama también *schema*: en Workbench, el panel de la izquierda se titula **Schemas** y lista tus bases.

Trabaja en `pruebas.sql`. Ejecuta cada sentencia con el rayo del cursor.

```sql
CREATE DATABASE biblioteca;
```

No devuelve filas. En Output, marca verde. Comprueba que existe:

```sql
SHOW DATABASES;
```

Resultado:

```text
+--------------------+
| Database           |
+--------------------+
| biblioteca         |
| information_schema |
| mysql              |
| performance_schema |
| sys                |
| tiendadaw          |
+--------------------+
```

Hay una línea nueva: `biblioteca`. En el panel Schemas no la verás hasta que lo actualices: clic derecho sobre el panel y **Refresh All**.

Ahora ejecuta el mismo `CREATE DATABASE` otra vez:

```sql
CREATE DATABASE biblioteca;
```

Resultado:

```text
ERROR 1007 (HY000): Can't create database 'biblioteca'; database exists
```

Léelo: «no se puede crear la base `biblioteca`; la base ya existe». No se ha roto nada. El gestor se niega a crear dos veces lo mismo.

Crear una base no es entrar en ella. Para trabajar dentro hay que **elegirla** con `USE`, como hacías con `USE tiendadaw;`:

```sql
USE biblioteca;
SELECT DATABASE();
```

`SELECT DATABASE()` pregunta al servidor qué base tienes elegida ahora mismo.

Resultado:

```text
+------------+
| DATABASE() |
+------------+
| biblioteca |
+------------+
```

Para borrar una base se usa `DROP DATABASE`:

```sql
DROP DATABASE biblioteca;
```

!!! warning "DROP no pregunta"
    `DROP DATABASE` borra la base con todas sus tablas y todas sus filas. No pide confirmación y no hay papelera. En esta unidad es seguro porque tu guion la vuelve a crear entera. En una base con datos de verdad, es la sentencia más peligrosa del lenguaje.

Pregunta otra vez qué base tienes elegida:

```sql
SELECT DATABASE();
```

Resultado:

```text
+------------+
| DATABASE() |
+------------+
| NULL       |
+------------+
```

`NULL`: la base elegida ya no existe, así que no tienes ninguna. Si ahora intentaras crear una tabla, recibirías el `ERROR 1046: No database selected` que conoces de la UD4.

Y si intentas borrar lo que no existe:

```sql
DROP DATABASE biblioteca;
```

Resultado:

```text
ERROR 1008 (HY000): Can't drop database 'biblioteca'; database doesn't exist
```

Resumen de los dos errores: crear lo que ya existe (1007) y borrar lo que no existe (1008). Los dos tienen la misma solución, y es la base del apartado siguiente.

### Apartado 1.3. Un guion que se puede repetir

Vas a ejecutar tu guion muchas veces: cada vez que cambies una tabla. Si la segunda vez falla porque «la base ya existe», no sirve. Un guion bien hecho se puede ejecutar **entero, las veces que haga falta, y deja siempre el mismo resultado**.

La solución son dos palabras, `IF EXISTS` («si existe»). Pruébalo en `pruebas.sql`, ahora que la base no existe:

```sql
DROP DATABASE IF EXISTS biblioteca;
```

Resultado:

```text
Note (Code 1008): Can't drop database 'biblioteca'; database doesn't exist
```

Compara con el final del apartado 1.2. El número y el texto son los mismos, pero ya no empieza por `ERROR`: empieza por `Note`, una nota. Con `IF EXISTS`, borrar lo que no existe deja de ser un fallo y pasa a ser un **aviso**. En Workbench la sentencia no sale con marca roja: sale como ejecutada, y en la columna Message del panel Output pone que ha dejado un aviso (`1 warning(s)`) seguido de ese mismo texto. El guion sigue adelante.

Con eso, estas son las primeras líneas de `biblioteca.sql`. Escríbelas en ese fichero y guarda:

```sql
SET NAMES utf8mb4;

DROP DATABASE IF EXISTS biblioteca;
CREATE DATABASE biblioteca;
USE biblioteca;
```

Línea a línea:

- `SET NAMES utf8mb4;` ya la conoces del guion de TiendaDAW: avisa al servidor de que el guion está escrito en UTF-8, para que tildes y eñes se guarden bien.
- `DROP DATABASE IF EXISTS biblioteca;` borra la base si estaba. La primera vez no hay nada que borrar y deja el aviso que acabas de ver.
- `CREATE DATABASE biblioteca;` la crea, siempre vacía.
- `USE biblioteca;` entra en ella. Todo lo que el guion cree después caerá dentro.

**Comprobación.** Ejecuta el guion entero con el primer rayo, sin seleccionar nada. Después, ejecútalo otra vez. Ninguna de las dos veces debe salir una marca roja.

Cada tabla que definas en la unidad irá en este guion, debajo de estas líneas. La manera de trabajar es siempre la misma: **cambias el guion, lo guardas y lo ejecutas entero**. Así la base y el fichero dicen siempre lo mismo.

!!! tip "¿Y por qué no arreglar la tabla sin borrarlo todo?"
    Se puede, con `ALTER TABLE`, y lo verás en el apartado 7. Es lo que se hace cuando la tabla ya tiene datos que no se pueden perder. Mientras diseñas, rehacer desde cero es más limpio: nunca queda un resto de un intento anterior.

### Apartado 1.4. Dónde y cómo guarda el gestor lo que defines

Has creado una base con una línea. El gestor ha decidido por ti tres cosas que conviene conocer, porque tienen consecuencias.

**El catálogo.** El gestor apunta la descripción de todo lo que creas: bases, tablas, columnas, claves. Ese registro es el **catálogo**, y se consulta con `SELECT`, como cualquier tabla. Vive en una base especial, `information_schema`, una de las cuatro del gestor que viste en el apartado 0. Pregúntale por tu base:

```sql
SELECT schema_name, default_character_set_name, default_collation_name
FROM information_schema.schemata
WHERE schema_name = 'biblioteca';
```

`information_schema.schemata` es la tabla del catálogo que tiene una fila por cada base de datos. El punto separa la base de la tabla: así se nombra una tabla de otra base sin hacer `USE`.

Resultado:

```text
+-------------+----------------------------+------------------------+
| SCHEMA_NAME | DEFAULT_CHARACTER_SET_NAME | DEFAULT_COLLATION_NAME |
+-------------+----------------------------+------------------------+
| biblioteca  | utf8mb4                    | utf8mb4_0900_ai_ci     |
+-------------+----------------------------+------------------------+
```

El catálogo escribe los nombres de sus columnas en mayúsculas; da igual cómo los escribas tú. Las dos últimas columnas son las otras dos decisiones.

**El juego de caracteres.** Es la lista de letras y símbolos que la base sabe guardar. `utf8mb4` los admite todos: tildes, eñes, letras de otros alfabetos. No hay que cambiarlo.

**La colación.** Es la regla con la que el gestor **compara y ordena** los textos. El final del nombre lo explica: `ai` quiere decir que no distingue tildes y `ci` que no distingue mayúsculas de minúsculas. Compruébalo:

```sql
SELECT 'arba' = 'ARBA' AS sin_mayusculas,
       'rio'  = 'río'  AS sin_tildes,
       'arba' = 'ebro' AS distintos;
```

Cada columna compara dos textos. MySQL responde 1 si los considera iguales y 0 si no.

Resultado:

```text
+----------------+------------+-----------+
| sin_mayusculas | sin_tildes | distintos |
+----------------+------------+-----------+
|              1 |          1 |         0 |
+----------------+------------+-----------+
```

Para esta base, `arba` y `ARBA` son el mismo texto, y `rio` y `río` también. Tiene dos consecuencias prácticas:

- Buscar `WHERE nombre = 'marta'` encuentra a `Marta`. Cómodo.
- Cuando declares que un valor no se puede repetir (apartado 3), `Marta@example.org` y `marta@example.org` contarán como repetidos.

**El motor.** Es la pieza del gestor que escribe las filas en el disco y las lee. El de MySQL se llama InnoDB. Guarda cada tabla en un fichero propio dentro de la carpeta de datos del servidor. No es un fichero de texto como el `prestamos.csv` de la UD1: no se abre con el Bloc de notas ni se copia a mano. A los datos se llega siempre **a través del gestor**, y por eso el gestor puede vigilar las reglas.

Todo esto se ve junto en una sentencia: `SHOW CREATE TABLE`. Le pides una tabla y te devuelve el `CREATE TABLE` completo, tal como el gestor la tiene apuntada. Pídele la tabla `clientes` de TiendaDAW:

```sql
SHOW CREATE TABLE tiendadaw.clientes;
```

En Workbench el resultado es una sola celda, y se ve cortada. Haz clic derecho sobre ella y elige **Open Value in Viewer** para leerla entera.

Resultado (el contenido de la celda `Create Table`):

```text
CREATE TABLE `clientes` (
  `id` int NOT NULL AUTO_INCREMENT,
  `nombre` varchar(100) NOT NULL,
  `email` varchar(150) NOT NULL,
  `provincia` varchar(50) DEFAULT NULL,
  `alta` date NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci
```

Compáralo con lo que escribiste en la UD4 (apartado 0 de aquella unidad). El gestor ha guardado lo mismo, dicho a su manera:

- Los nombres van entre acentos graves (`` ` ``). Es la forma en que MySQL marca un nombre; tú no necesitas escribirlos.
- Escribiste `id INT PRIMARY KEY AUTO_INCREMENT` en una línea. Él lo guarda en dos: la columna, y más abajo `PRIMARY KEY (id)`.
- `UNIQUE KEY email (email)` es el `UNIQUE` que pusiste en `email`.
- `DEFAULT NULL` en `provincia`: no pusiste nada, y él apunta que, si no se da valor, queda a NULL.
- La última línea no la escribiste tú. `ENGINE=InnoDB` es el motor. `AUTO_INCREMENT=6` es el siguiente `id` que repartirá: hay cinco clientes. `DEFAULT CHARSET` y `COLLATE` son el juego de caracteres y la colación.

`SHOW CREATE TABLE` es la manera más rápida de saber **qué hay de verdad** en una tabla. La usarás en toda la unidad para comprobar tu trabajo.

La misma información, para todas las tablas de una base, está en el catálogo:

```sql
SELECT table_name, engine, table_collation
FROM information_schema.tables
WHERE table_schema = 'tiendadaw'
ORDER BY table_name;
```

`information_schema.tables` tiene una fila por cada tabla del servidor; `table_schema` es la base a la que pertenece.

Resultado:

```text
+---------------+--------+--------------------+
| TABLE_NAME    | ENGINE | TABLE_COLLATION    |
+---------------+--------+--------------------+
| clientes      | InnoDB | utf8mb4_0900_ai_ci |
| lineas_pedido | InnoDB | utf8mb4_0900_ai_ci |
| pedidos       | InnoDB | utf8mb4_0900_ai_ci |
| productos     | InnoDB | utf8mb4_0900_ai_ci |
+---------------+--------+--------------------+
```

Si en tu equipo ves también `pedidos_hist`, es la tabla del apartado 10 de la UD4.

### Ejercicios del apartado

- **E1.** Abre el guion de TiendaDAW (apartado 0 de la UD4). Haz una lista con sus sentencias, en orden, y clasifica cada una como DDL o DML, dejando aparte las dos de preparación. ¿Hay alguna de DCL?
- **E2.** En `pruebas.sql`: crea una base llamada `ensayo`, entra en ella, comprueba con `SELECT DATABASE();` que estás dentro y bórrala. Anota qué devuelve cada sentencia.
- **E3.** Escribe una sola sentencia que cree la base `ensayo` solo si no existe. Pista: las dos palabras del apartado 1.3 llevan aquí un `NOT` en medio, y están en la primera línea útil del guion de TiendaDAW. Ejecútala dos veces y explica, leyendo el panel Output, qué pasa la segunda. Al acabar, borra `ensayo`.
- **E4.** Ejecuta `SHOW CREATE TABLE tiendadaw.lineas_pedido;`. Señala tres cosas que el gestor ha escrito y que no estaban en el guion de la UD4.
- **E5.** Predice el resultado (1 o 0) de estas tres comparaciones y después ejecútalas: `'Tauste' = 'TAUSTE'`, `'canon' = 'cañon'`, `'Ejea' = 'Egea'`. Una de las tres sorprende: explica qué enseña sobre la colación.

---

<div style="page-break-before: always;"></div>

## Apartado 2. Tablas y tipos de datos

### Apartado 2.1. La sentencia CREATE TABLE

En la UD3 escribías una tabla así: `libros(`**isbn**`, titulo)`. Un nombre, y entre paréntesis sus columnas. `CREATE TABLE` es eso mismo, con un dato más por columna: su **tipo**, es decir, qué clase de valores admite.

Añade esto a `biblioteca.sql`, debajo de las líneas del apartado 1.3:

```sql
CREATE TABLE libros (
    isbn   CHAR(17),
    titulo VARCHAR(150)
);
```

Línea a línea:

- `CREATE TABLE libros (` abre la definición. El nombre va en minúsculas y en plural, como manda el estándar de estilo del módulo.
- `isbn CHAR(17),` es la primera columna: nombre, tipo y una **coma**, porque detrás viene otra.
- `titulo VARCHAR(150)` es la segunda. **Sin coma**: es la última.
- `);` cierra el paréntesis y la sentencia.

Los tipos `CHAR` y `VARCHAR` se explican en el apartado 2.2. Y falta algo que sí estaba en el esquema: la negrita de **isbn**, la clave primaria. Llega en el apartado 3; por ahora la tabla no tiene clave, y verás qué problema trae eso.

Ejecuta el guion entero. Después, en `pruebas.sql`:

```sql
SHOW TABLES;
```

Resultado:

```text
+----------------------+
| Tables_in_biblioteca |
+----------------------+
| libros               |
+----------------------+
```

```sql
DESCRIBE libros;
```

Resultado:

```text
+--------+--------------+------+-----+---------+-------+
| Field  | Type         | Null | Key | Default | Extra |
+--------+--------------+------+-----+---------+-------+
| isbn   | char(17)     | YES  |     | NULL    |       |
| titulo | varchar(150) | YES  |     | NULL    |       |
+--------+--------------+------+-----+---------+-------+
```

`DESCRIBE` ya lo usaste en la UD4. Ahora puedes leer más columnas:

- `Field` y `Type` son lo que has escrito.
- `Null` dice `YES`: las dos columnas admiten quedarse vacías. No lo has pedido; es lo que hace MySQL si no dices nada.
- `Key` está vacía: no hay ninguna clave.

**Los dos errores de siempre.** El primero es la coma. Ejecuta en `pruebas.sql`:

```sql
CREATE TABLE prueba_coma (
    a INT,
    b INT,
);
```

Resultado:

```text
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ')' at line 4
```

Es el error 1064 de la UD4: un fallo de escritura. Lee lo que sigue a `near`: el gestor dejó de entender en el `)`. Lo que sobra está **justo antes**: la coma detrás de `b INT`. Tras la última columna no va coma.

El segundo es crear una tabla que ya está:

```sql
CREATE TABLE libros (
    isbn CHAR(17)
);
```

Resultado:

```text
ERROR 1050 (42S01): Table 'libros' already exists
```

Con tu guion esto no te pasará nunca, porque empieza borrando la base. Te pasará si ejecutas un `CREATE TABLE` suelto por segunda vez.

### Apartado 2.2. Textos: CHAR y VARCHAR

Elegir el tipo de una columna es decidir **qué valores son posibles** en ella. Es la integridad de dominio de la UD3 (apartado 3 de aquella unidad): fechas que son fechas, cantidades que son números. Un tipo bien elegido rechaza disparates sin que tú hagas nada más.

Para textos hay dos tipos, y el número entre paréntesis es la longitud en caracteres:

| Tipo | Qué guarda | Cuándo se usa | En la biblioteca |
|---|---|---|---|
| `CHAR(n)` | Textos de **exactamente** *n* caracteres | Códigos que miden siempre lo mismo | `isbn CHAR(17)` |
| `VARCHAR(n)` | Textos de **hasta** *n* caracteres | Todo lo demás: nombres, títulos, correos | `titulo VARCHAR(150)` |

¿Por qué 17 en el ISBN? Cuenta los caracteres de `978-84-0000-101-8`: 13 cifras y 4 guiones. 13 + 4 = 17. Todos los ISBN de la biblioteca se escriben así.

¿Y por qué 150 en el título? Es un tope razonable: nadie espera un título más largo. Si llega uno, queremos enterarnos.

Para probarlo hace falta meter una fila. Esta es la sentencia prestada de la UD6:

```sql
INSERT INTO libros (isbn, titulo)
VALUES ('978-84-0000-101-8', 'Aves del río Arba');
```

- `INSERT INTO libros (isbn, titulo)` dice en qué tabla se mete la fila y qué columnas se van a dar.
- `VALUES (...)` da un valor por cada columna, en el mismo orden. Los textos van entre comillas simples.

No devuelve filas. Mira lo que hay en la tabla:

```sql
SELECT isbn, titulo
FROM libros;
```

Resultado:

```text
+-------------------+-------------------+
| isbn              | titulo            |
+-------------------+-------------------+
| 978-84-0000-101-8 | Aves del río Arba |
+-------------------+-------------------+
```

Ahora un ISBN mal tecleado, con una cifra de más al final (18 caracteres):

```sql
INSERT INTO libros (isbn, titulo)
VALUES ('978-84-0000-102-55', 'Setas de las Cinco Villas');
```

Resultado:

```text
ERROR 1406 (22001): Data too long for column 'isbn' at row 1
```

«Dato demasiado largo para la columna `isbn` en la fila 1». La fila **no ha entrado**: repite el `SELECT` y sigue habiendo un solo libro. Eso es lo que compra un tipo ajustado: el error de tecleo se queda fuera.

!!! warning "La tentación: VARCHAR(255) para todo"
    Funciona, y por eso tienta. Pero una columna `isbn VARCHAR(255)` habría aceptado el ISBN de 18 caracteres sin decir nada. Cada longitud que eliges es una regla que el gestor vigila por ti.

Un caso que engaña: el **teléfono**. Son cifras, pero no es un número: nadie suma teléfonos, y un prefijo como `0034` perdería sus ceros si se guardara como número. Regla práctica: si no vas a hacer cuentas con ello, es texto. En la biblioteca, `telefono CHAR(9)`.

### Apartado 2.3. Números: INT, DECIMAL y el peligro de FLOAT

| Tipo | Qué guarda | Cuándo se usa | Ejemplo |
|---|---|---|---|
| `INT` | Números enteros, hasta unos 2.147 millones | Códigos numéricos, cantidades, contadores | `carne INT`, `num_ejemplar INT` |
| `DECIMAL(p,s)` | Números con decimales **exactos** | Dinero y cualquier medida que no admita redondeos | `precio DECIMAL(8,2)` en TiendaDAW |
| `FLOAT` | Números con decimales **aproximados** | Casi nunca en una base de datos de gestión | — |

En `DECIMAL(p,s)`, *p* es el total de cifras y *s* cuántas de ellas son decimales. La cuenta para `DECIMAL(8,2)`: 8 cifras en total menos 2 decimales dejan 6 para la parte entera. El mayor precio que cabe es 999999,99.

La biblioteca no maneja dinero, así que este experimento va a la base de pruebas. En `pruebas.sql`:

```sql
DROP DATABASE IF EXISTS pruebas_ud5;
CREATE DATABASE pruebas_ud5;
USE pruebas_ud5;

CREATE TABLE tipos_prueba (
    exacto     DECIMAL(6,2),
    aproximado FLOAT,
    si_no      BOOLEAN
);

INSERT INTO tipos_prueba (exacto, aproximado, si_no)
VALUES (0.10, 0.10, TRUE),
       (0.20, 0.20, FALSE),
       (0.70, 0.70, TRUE);
```

Las tres primeras líneas son las del apartado 1.3 con otro nombre. La tabla tiene una columna de cada tipo que queremos comparar. El `INSERT` mete tres filas de una vez, separadas por comas, con los mismos importes en las dos primeras columnas: 10, 20 y 70 céntimos. En SQL los decimales se escriben con punto.

Suma cada columna. Diez más veinte más setenta céntimos es un euro justo:

```sql
SELECT SUM(exacto)     AS suma_exacta,
       SUM(aproximado) AS suma_aproximada
FROM tipos_prueba;
```

Resultado:

```text
+-------------+--------------------+
| suma_exacta | suma_aproximada    |
+-------------+--------------------+
|        1.00 | 0.9999999925494194 |
+-------------+--------------------+
```

La columna `DECIMAL` da 1.00. La columna `FLOAT` da un número que casi es 1, pero no lo es. `FLOAT` guarda una aproximación de cada valor, y al sumar las aproximaciones el error asoma. En una factura, ese «casi» es un céntimo que no cuadra. **El dinero va siempre en `DECIMAL`.**

`DECIMAL` también vigila el tamaño. `DECIMAL(6,2)` deja 6 − 2 = 4 cifras para la parte entera: el máximo es 9999,99. Prueba con cinco:

```sql
INSERT INTO tipos_prueba (exacto)
VALUES (12345.67);
```

Resultado:

```text
ERROR 1264 (22003): Out of range value for column 'exacto' at row 1
```

«Valor fuera de rango para la columna `exacto`». No ha entrado.

La tercera columna era un **sí o no**. Mira cómo la ha guardado el gestor:

```sql
DESCRIBE tipos_prueba;
```

Resultado:

```text
+------------+--------------+------+-----+---------+-------+
| Field      | Type         | Null | Key | Default | Extra |
+------------+--------------+------+-----+---------+-------+
| exacto     | decimal(6,2) | YES  |     | NULL    |       |
| aproximado | float        | YES  |     | NULL    |       |
| si_no      | tinyint(1)   | YES  |     | NULL    |       |
+------------+--------------+------+-----+---------+-------+
```

Escribiste `BOOLEAN` y pone `tinyint(1)`: un entero pequeño. MySQL no tiene un tipo propio para sí o no. Guarda 1 para sí y 0 para no, y `TRUE` y `FALSE` son otra forma de escribir 1 y 0. Ya lo habías visto si hiciste el cuaderno de la UD4: `marquesina` y `adaptado` valían 1 o 0.

Vuelve a la biblioteca antes de seguir:

```sql
USE biblioteca;
```

### Apartado 2.4. Fechas

| Tipo | Qué guarda | Cómo se escribe |
|---|---|---|
| `DATE` | Un día | `'2026-10-01'` |
| `TIME` | Una hora | `'17:30:00'` |
| `DATETIME` | Un día con su hora | `'2026-10-01 17:30:00'` |

Las fechas se escriben entre comillas, con el año delante: año, mes, día. Es el formato que ya usabas en los `WHERE` de la UD4.

La tabla de préstamos tiene dos fechas. Añádela a `biblioteca.sql`, debajo de `libros`:

```sql
CREATE TABLE prestamos (
    num_prestamo INT,
    carne        INT,
    isbn         CHAR(17),
    num_ejemplar INT,
    fecha_prest  DATE,
    fecha_dev    DATE
);
```

No hay nada nuevo: cuatro columnas de tipos que ya conoces y dos `DATE`. El esquema de la UD3 era `prestamos(`**num_prestamo**`, carne → lectores, isbn, num_ejemplar, fecha_prest, fecha_dev)`. La negrita y la flecha siguen pendientes: apartados 3 y 5.

Ejecuta el guion entero. Después, en `pruebas.sql`, intenta apuntar un préstamo el 30 de febrero:

```sql
INSERT INTO prestamos (num_prestamo, carne, isbn, num_ejemplar, fecha_prest)
VALUES (1, 101, '978-84-0000-102-5', 1, '2026-02-30');
```

Resultado:

```text
ERROR 1292 (22007): Incorrect date value: '2026-02-30' for column 'fecha_prest' at row 1
```

«Valor de fecha incorrecto». Un `DATE` no admite días que no existen. Si la fecha se guardara como texto, `'2026-02-30'` habría entrado sin problema, igual que `'ayer'`. Por eso **una fecha nunca se guarda en un `VARCHAR`**: además de aceptar cualquier cosa, no se podría ordenar ni restar.

Fíjate también en que el `INSERT` no nombra `fecha_dev`. Una columna que no se nombra se queda a NULL. Aquí tiene sentido: el libro aún no se ha devuelto.

### Apartado 2.5. Una lista cerrada de valores: ENUM

El estado de conservación de un ejemplar solo puede ser uno de tres: `bueno`, `regular` o `malo`. Un `VARCHAR(10)` admitiría también `buen`, `Bien` o `asdf`. Para una lista corta y fija existe `ENUM`: se escriben los valores permitidos y la columna no admite ningún otro.

Añade a `biblioteca.sql`:

```sql
CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT,
    estado       ENUM('bueno', 'regular', 'malo')
);
```

Lo único nuevo es la tercera columna: `ENUM` y, entre paréntesis, la lista de textos permitidos, cada uno entre comillas simples.

Ejecuta el guion. En `pruebas.sql`, un estado que no está en la lista:

```sql
INSERT INTO ejemplares (isbn, num_ejemplar, estado)
VALUES ('978-84-0000-101-8', 1, 'nuevo');
```

Resultado:

```text
ERROR 1265 (01000): Data truncated for column 'estado' at row 1
```

Este mensaje despista. «Dato truncado» parece hablar de un texto cortado, pero lo que quiere decir es que `nuevo` no es ninguno de los valores de la lista. Cuando veas el error 1265 en una columna `ENUM`, léelo así: **valor no permitido**.

!!! warning "ENUM solo para listas que no cambian"
    Añadir un valor a un `ENUM` obliga a cambiar la definición de la tabla. Sirve para listas cortas y estables: estados, tipos, días de la semana. Si la lista crece con el negocio (categorías, provincias, marcas), no es un `ENUM`: es otra tabla, como decidiste en la UD3.

### Apartado 2.6. Los tipos de la biblioteca, decididos

Falta la tabla de lectores. Añádela a `biblioteca.sql`:

```sql
CREATE TABLE lectores (
    carne    INT,
    nombre   VARCHAR(60),
    telefono CHAR(9),
    correo   VARCHAR(100)
);
```

Ejecuta el guion entero y comprueba en `pruebas.sql`:

```sql
SHOW TABLES;
```

Resultado:

```text
+----------------------+
| Tables_in_biblioteca |
+----------------------+
| ejemplares           |
| lectores             |
| libros               |
| prestamos            |
+----------------------+
```

Cuatro tablas. Esta es la decisión de tipo de cada columna, con su motivo. En una entrega, esta tabla es lo que se te pedirá justificar:

| Tabla | Columna | Tipo | Por qué |
|---|---|---|---|
| `lectores` | `carne` | `INT` | Número de carné: un código numérico |
| `lectores` | `nombre` | `VARCHAR(60)` | Texto de longitud variable |
| `lectores` | `telefono` | `CHAR(9)` | Nueve cifras siempre, y no se hacen cuentas con él |
| `lectores` | `correo` | `VARCHAR(100)` | Texto de longitud variable |
| `libros` | `isbn` | `CHAR(17)` | Código de longitud fija: 13 cifras y 4 guiones |
| `libros` | `titulo` | `VARCHAR(150)` | Texto de longitud variable |
| `ejemplares` | `isbn` | `CHAR(17)` | **El mismo tipo** que en `libros`: es el mismo dato |
| `ejemplares` | `num_ejemplar` | `INT` | Número de orden dentro de su libro |
| `ejemplares` | `estado` | `ENUM(...)` | Lista cerrada de tres valores |
| `prestamos` | `num_prestamo` | `INT` | Código numérico |
| `prestamos` | `carne` | `INT` | El mismo tipo que en `lectores` |
| `prestamos` | `isbn`, `num_ejemplar` | `CHAR(17)`, `INT` | Los mismos tipos que en `ejemplares` |
| `prestamos` | `fecha_prest`, `fecha_dev` | `DATE` | Días, sin hora |

Hay una regla escondida en esta tabla, y en el apartado 5 será obligatoria: **cuando una columna guarda el mismo dato que otra de otra tabla, lleva exactamente el mismo tipo**. `carne` es `INT` en `lectores` y en `prestamos`. Si en una fuese `INT` y en la otra `CHAR(5)`, no se podrían enlazar.

### Ejercicios del apartado

- **E6.** En `pruebas.sql`, dentro de `pruebas_ud5`, crea la tabla `estantes(cod_estante, planta_estante)` de la UD3 (apartado 6.4 de aquella unidad). Los códigos eran `E1` y `E2` y las plantas, 1 y 2. Elige los tipos, compruébala con `DESCRIBE` y justifica cada tipo en un comentario.
- **E7.** Elige el tipo de cada columna y justifícalo en una línea: (a) el código postal; (b) el precio de una multa por retraso, en euros; (c) el número de páginas de un libro; (d) la fecha y la hora en que se registra una propuesta de compra; (e) si un lector ha aceptado recibir avisos; (f) el DNI; (g) la planta de un estante; (h) el día de la semana en que abre una sala.
- **E8.** Repite el experimento del apartado 2.3 con tus propios importes: tres precios con céntimos cuya suma conozcas. ¿Coincide la columna `FLOAT`? Explica a un compañero, en dos líneas, por qué el dinero no se guarda en `FLOAT`.
- **E9.** Antes de ejecutar nada, predice el número de error de cada sentencia. Después ejecútalas en `pruebas.sql` y compara: (a) un libro con un título de 151 caracteres (puedes fabricarlo con `REPEAT('a', 151)`, que repite un texto las veces que le digas); (b) un préstamo con `fecha_prest` igual a `'2026-13-01'`; (c) un ejemplar con estado `'Regular'`, con mayúscula. Una de las tres **no** falla: explica por qué con lo que sabes del apartado 1.4.
- **E10.** Revisa los tipos del guion de TiendaDAW sin cambiar nada. Para `precio`, `stock`, `email` y `fecha`, di si el tipo te parece bien elegido y qué dato absurdo dejaría entrar todavía cada columna.
- **E11.** La biblioteca quiere guardar de cada libro su año de publicación y su número de páginas. Escribe cómo quedaría el `CREATE TABLE libros` con esas dos columnas, sin tocar tu guion: en un comentario de `pruebas.sql`.

---

<div style="page-break-before: always;"></div>

## Apartado 3. Claves y restricciones de una sola tabla

Las cuatro tablas existen, pero todavía aceptan casi cualquier cosa. Una **restricción** es una regla que se escribe en la definición de la tabla y que el gestor comprueba **cada vez** que alguien mete o cambia una fila. Si la fila la incumple, no entra. En este apartado ves las que afectan a una sola tabla.

### Apartado 3.1. La clave primaria

Empieza por ver el problema. Tu guion acaba de rehacer la base, así que `libros` está vacía. En `pruebas.sql`, mete el mismo libro dos veces y mira:

```sql
INSERT INTO libros (isbn, titulo)
VALUES ('978-84-0000-101-8', 'Aves del río Arba');

INSERT INTO libros (isbn, titulo)
VALUES ('978-84-0000-101-8', 'Aves del río Arba');

SELECT isbn, titulo
FROM libros;
```

Resultado:

```text
+-------------------+-------------------+
| isbn              | titulo            |
+-------------------+-------------------+
| 978-84-0000-101-8 | Aves del río Arba |
| 978-84-0000-101-8 | Aves del río Arba |
+-------------------+-------------------+
```

Dos filas idénticas. Es justo lo que la UD3 prohibía (apartado 1.2 de aquella unidad): dos filas iguales son la misma información dicha dos veces, y ya no hay manera de señalar una sola. La tabla lo permite porque no le has dicho cuál es su clave.

La **clave primaria** es la columna, o el grupo de columnas, que identifica cada fila. En el esquema era la negrita. En SQL son dos palabras: `PRIMARY KEY`. Cambia la tabla `libros` de tu guion para que quede así:

```sql
CREATE TABLE libros (
    isbn   CHAR(17) PRIMARY KEY,
    titulo VARCHAR(150)
);
```

Solo ha cambiado la primera columna: detrás del tipo, `PRIMARY KEY`.

Ejecuta el guion entero y repite la prueba:

```sql
INSERT INTO libros (isbn, titulo)
VALUES ('978-84-0000-101-8', 'Aves del río Arba');

INSERT INTO libros (isbn, titulo)
VALUES ('978-84-0000-101-8', 'Aves del río Arba');
```

Resultado:

```text
ERROR 1062 (23000): Duplicate entry '978-84-0000-101-8' for key 'libros.PRIMARY'
```

El primer `INSERT` entra. El segundo no: «entrada duplicada `978-84-0000-101-8` para la clave `libros.PRIMARY`». El mensaje te dice qué valor se repite y en qué clave de qué tabla.

Una clave primaria vigila una segunda cosa. Intenta meter un libro sin ISBN:

```sql
INSERT INTO libros (isbn, titulo)
VALUES (NULL, 'Setas de las Cinco Villas');
```

Resultado:

```text
ERROR 1048 (23000): Column 'isbn' cannot be null
```

«La columna `isbn` no puede ser nula». Es la **integridad de entidad** de la UD3: ningún atributo de la clave primaria admite NULL. No has tenido que escribirlo: va incluido en `PRIMARY KEY`.

Míralo en la definición:

```sql
DESCRIBE libros;
```

Resultado:

```text
+--------+--------------+------+-----+---------+-------+
| Field  | Type         | Null | Key | Default | Extra |
+--------+--------------+------+-----+---------+-------+
| isbn   | char(17)     | NO   | PRI | NULL    |       |
| titulo | varchar(150) | YES  |     | NULL    |       |
+--------+--------------+------+-----+---------+-------+
```

Compara con el `DESCRIBE` del apartado 2.1. En la fila de `isbn`, `Key` dice ahora `PRI` (primaria) y `Null` ha pasado de `YES` a `NO`.

### Apartado 3.2. La clave primaria compuesta

Un ejemplar no se identifica solo con su número: hay un ejemplar 1 de cada libro. En la UD3 era una entidad débil, y su clave eran dos atributos a la vez: `ejemplares(`**isbn** `→ libros,` **num_ejemplar**`, estado)`.

Una clave de varias columnas no se puede escribir detrás de una de ellas. Se escribe **aparte, al final de la tabla**, con las columnas entre paréntesis. Cambia `ejemplares` en tu guion:

```sql
CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT,
    estado       ENUM('bueno', 'regular', 'malo'),
    PRIMARY KEY (isbn, num_ejemplar)
);
```

Dos cambios: hay una **coma** detrás de la columna `estado`, que ya no es la última línea, y una línea nueva, `PRIMARY KEY (isbn, num_ejemplar)`. Esa línea no es una columna: es una restricción de la tabla entera.

Ejecuta el guion. En `pruebas.sql`, mete los tres ejemplares de la UD3 y repite el primero:

```sql
INSERT INTO ejemplares (isbn, num_ejemplar, estado)
VALUES ('978-84-0000-101-8', 1, 'bueno'),
       ('978-84-0000-101-8', 2, 'regular'),
       ('978-84-0000-102-5', 1, 'bueno');

INSERT INTO ejemplares (isbn, num_ejemplar, estado)
VALUES ('978-84-0000-101-8', 1, 'malo');
```

Resultado:

```text
ERROR 1062 (23000): Duplicate entry '978-84-0000-101-8-1' for key 'ejemplares.PRIMARY'
```

Los tres primeros entran, aunque el ISBN `…101-8` se repite y el número 1 también. Lo que no se puede repetir es **la pareja**. El cuarto repite la pareja (`…101-8`, 1) y se rechaza. El mensaje la escribe con un guion en medio: `978-84-0000-101-8-1`.

!!! warning "El error típico: dos PRIMARY KEY"
    Una tabla tiene **una sola** clave primaria, aunque esté formada por dos columnas. Quien escribe `PRIMARY KEY` detrás de cada una está pidiendo dos claves.

Compruébalo:

```sql
CREATE TABLE mal_hecha (
    isbn         CHAR(17) PRIMARY KEY,
    num_ejemplar INT PRIMARY KEY
);
```

Resultado:

```text
ERROR 1068 (42000): Multiple primary key defined
```

«Definidas varias claves primarias». La tabla no se ha creado.

La forma «aparte, al final» vale también para claves de una sola columna: `PRIMARY KEY (isbn)` al final de `libros` hace lo mismo que el `PRIMARY KEY` que pusiste detrás del tipo. Es, además, como lo guarda el gestor: lo viste en el `SHOW CREATE TABLE` del apartado 1.4.

### Apartado 3.3. Una clave que se numera sola: AUTO_INCREMENT

Los préstamos se numeran 1, 2, 3… según llegan. Nadie quiere tener que averiguar cuál fue el último para escribir el siguiente. `AUTO_INCREMENT` le pide al gestor que ponga él el número. Lo conoces de vista: todas las tablas de TiendaDAW tenían `id INT PRIMARY KEY AUTO_INCREMENT`.

Cambia la primera columna de `prestamos` en tu guion:

```sql
CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT,
    isbn         CHAR(17),
    num_ejemplar INT,
    fecha_prest  DATE,
    fecha_dev    DATE
);
```

Ejecuta el guion. En `pruebas.sql`, apunta los tres préstamos de la UD3 **sin dar** el número:

```sql
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (101, '978-84-0000-102-5', 1, '2026-10-01'),
       (102, '978-84-0000-102-5', 1, '2026-10-06'),
       (102, '978-84-0000-102-5', 1, '2026-10-20');

SELECT num_prestamo, carne, fecha_prest, fecha_dev
FROM prestamos;
```

Resultado:

```text
+--------------+-------+-------------+-----------+
| num_prestamo | carne | fecha_prest | fecha_dev |
+--------------+-------+-------------+-----------+
|            1 |   101 | 2026-10-01  | NULL      |
|            2 |   102 | 2026-10-06  | NULL      |
|            3 |   102 | 2026-10-20  | NULL      |
+--------------+-------+-------------+-----------+
```

La columna `num_prestamo` no estaba en el `INSERT`, y el gestor ha puesto 1, 2 y 3. `fecha_dev` tampoco estaba y se ha quedado a NULL.

¿Cuándo se usa? Cuando la clave es un número de orden sin significado propio, como aquí. **No** se usa cuando la clave ya existe en el mundo: el ISBN viene impreso en el libro y el número de carné, en el carné. Y en una tabla cuya clave es una pareja, como `ejemplares`, añadir un número automático «porque es más cómodo» es el error 4 de la UD3 (apartado 7 de aquella unidad): la pareja se queda sin proteger.

### Apartado 3.4. Claves alternativas: UNIQUE

En la UD3, las claves candidatas que no elegías como primaria no se tiraban: quedaban como **alternativas**, y se anunció que aquí se declararían. Se declaran con `UNIQUE`: «este valor no se repite en la tabla».

En `lectores`, la primaria es `carne`. Pero dos lectores tampoco pueden compartir correo: era la regla (d) del ejercicio E14 de la UD3. Cambia `lectores` en tu guion:

```sql
CREATE TABLE lectores (
    carne    INT PRIMARY KEY,
    nombre   VARCHAR(60),
    telefono CHAR(9),
    correo   VARCHAR(100) UNIQUE
);
```

Dos cambios: `PRIMARY KEY` en `carne` y `UNIQUE` en `correo`.

Ejecuta el guion. En `pruebas.sql`:

```sql
INSERT INTO lectores (carne, nombre, telefono, correo)
VALUES (101, 'Marta', '600111222', 'marta@example.org');

INSERT INTO lectores (carne, nombre, telefono, correo)
VALUES (102, 'Rosa', '976555444', 'MARTA@EXAMPLE.ORG');
```

Resultado:

```text
ERROR 1062 (23000): Duplicate entry 'MARTA@EXAMPLE.ORG' for key 'lectores.correo'
```

Rosa tiene otro carné, así que la clave primaria no protesta. Protesta la otra: «entrada duplicada para la clave `lectores.correo`». Y fíjate en el valor: estaba en mayúsculas. Es la colación del apartado 1.4, que no distingue mayúsculas: para esta base es el mismo correo.

Como la clave primaria, un `UNIQUE` puede abarcar varias columnas. Entonces se escribe aparte, al final de la tabla: `UNIQUE (carne, isbn)` impide que se repita la pareja.

Diferencias entre las dos claves:

| | `PRIMARY KEY` | `UNIQUE` |
|---|---|---|
| ¿Cuántas por tabla? | Una | Las que hagan falta |
| ¿Admite NULL? | Nunca | Sí, salvo que lo prohíbas (apartado 3.5) |
| ¿Para qué? | Identificar la fila | Impedir un valor repetido |

### Apartado 3.5. Datos obligatorios y valores por defecto

**NOT NULL.** En la UD3 decidiste, columna a columna, cuáles podían quedarse sin valor (apartado 1.2 de aquella unidad: «se declara en la UD5»). Se declara con `NOT NULL` detrás del tipo: la columna es obligatoria. Si no escribes nada, la columna admite NULL, como viste en el primer `DESCRIBE`.

Las decisiones para la biblioteca:

| Columna | ¿Puede faltar? | Por qué |
|---|---|---|
| `lectores.nombre` | No | Un lector sin nombre no sirve en el mostrador |
| `lectores.telefono`, `lectores.correo` | Sí | No todo el mundo los da |
| `libros.titulo` | No | Un libro sin título no se puede buscar |
| `ejemplares.estado` | No | Todo ejemplar está en algún estado |
| `prestamos.carne`, `isbn`, `num_ejemplar`, `fecha_prest` | No | Un préstamo es de alguien, de un ejemplar y de un día |
| `prestamos.fecha_dev` | **Sí** | Mientras el libro está fuera, no hay fecha de devolución |

`fecha_dev` es el caso que hay que entender: ahí NULL no es un descuido, es **información**. Quiere decir «aún no devuelto».

**DEFAULT.** Un **valor por defecto** es el que el gestor pone cuando el `INSERT` no nombra la columna. Se declara con `DEFAULT` y el valor. Un ejemplar recién comprado está en buen estado, así que `estado` llevará `DEFAULT 'bueno'`.

Cambia las cuatro tablas en tu guion. Quedan así:

```sql
CREATE TABLE libros (
    isbn   CHAR(17) PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL
);
```

```sql
CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT NOT NULL,
    isbn         CHAR(17) NOT NULL,
    num_ejemplar INT NOT NULL,
    fecha_prest  DATE NOT NULL,
    fecha_dev    DATE NULL
);
```

```sql
CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT,
    estado       ENUM('bueno', 'regular', 'malo') NOT NULL DEFAULT 'bueno',
    PRIMARY KEY (isbn, num_ejemplar)
);
```

```sql
CREATE TABLE lectores (
    carne    INT PRIMARY KEY,
    nombre   VARCHAR(60) NOT NULL,
    telefono CHAR(9) NULL,
    correo   VARCHAR(100) NULL UNIQUE
);
```

Lo nuevo:

- `NOT NULL` en cada columna obligatoria.
- `NULL` escrito en las tres que pueden faltar. No hace falta, porque es lo que pasa si no pones nada. Se escribe para que quien lea el guion vea que **lo has decidido** y no que se te ha olvidado.
- `NOT NULL DEFAULT 'bueno'` en `estado`: obligatoria, y con un valor de partida.
- En `ejemplares`, `isbn` y `num_ejemplar` no llevan `NOT NULL`: forman la clave primaria, y eso ya lo incluye.

Ejecuta el guion entero y prueba en `pruebas.sql`. Primero, un lector sin nombre, de dos maneras:

```sql
INSERT INTO lectores (carne, telefono)
VALUES (101, '600111222');

INSERT INTO lectores (carne, nombre, telefono)
VALUES (101, NULL, '600111222');
```

Resultado:

```text
ERROR 1364 (HY000): Field 'nombre' doesn't have a default value
ERROR 1048 (23000): Column 'nombre' cannot be null
```

Dos errores distintos para el mismo problema. En el primero no se nombra la columna: «el campo `nombre` no tiene un valor por defecto», es decir, es obligatorio y no le has dado nada. En el segundo se le da NULL a propósito: «la columna `nombre` no puede ser nula».

Ahora, los tres lectores de la UD3. Jorge no ha dado correo:

```sql
INSERT INTO lectores (carne, nombre, telefono, correo)
VALUES (101, 'Marta', '600111222', 'marta@example.org'),
       (102, 'Rosa',  '976555444', 'rosa@example.org'),
       (103, 'Jorge', '650777888', NULL);

INSERT INTO lectores (carne, nombre)
VALUES (104, 'Lucía');

SELECT carne, nombre, telefono, correo
FROM lectores;
```

Resultado:

```text
+-------+--------+-----------+-------------------+
| carne | nombre | telefono  | correo            |
+-------+--------+-----------+-------------------+
|   101 | Marta  | 600111222 | marta@example.org |
|   102 | Rosa   | 976555444 | rosa@example.org  |
|   103 | Jorge  | 650777888 | NULL              |
|   104 | Lucía  | NULL      | NULL              |
+-------+--------+-----------+-------------------+
```

Jorge y Lucía tienen los dos el correo a NULL, y `UNIQUE` no ha protestado. Es la regla 5 de la UD3: dos NULL no son iguales entre sí. «No sabemos su correo» dos veces no es un correo repetido.

Por último, el valor por defecto. Un ejemplar sin decir su estado:

```sql
INSERT INTO ejemplares (isbn, num_ejemplar)
VALUES ('978-84-0000-102-5', 1);

SELECT isbn, num_ejemplar, estado
FROM ejemplares;
```

Resultado:

```text
+-------------------+--------------+--------+
| isbn              | num_ejemplar | estado |
+-------------------+--------------+--------+
| 978-84-0000-102-5 |            1 | bueno  |
+-------------------+--------------+--------+
```

El `INSERT` no nombraba `estado` y el gestor ha puesto `bueno`.

!!! warning "Por defecto no es lo mismo que obligatorio"
    `DEFAULT` actúa cuando la columna **no se nombra**. Si se nombra y se le da NULL, el valor por defecto no entra en juego: manda `NOT NULL`, y la fila se rechaza. Son dos reglas distintas que suelen ir juntas.

Toda la definición de una tabla se lee de un vistazo con `DESCRIBE`:

```sql
DESCRIBE lectores;
```

Resultado:

```text
+----------+--------------+------+-----+---------+-------+
| Field    | Type         | Null | Key | Default | Extra |
+----------+--------------+------+-----+---------+-------+
| carne    | int          | NO   | PRI | NULL    |       |
| nombre   | varchar(60)  | NO   |     | NULL    |       |
| telefono | char(9)      | YES  |     | NULL    |       |
| correo   | varchar(100) | YES  | UNI | NULL    |       |
+----------+--------------+------+-----+---------+-------+
```

```sql
DESCRIBE ejemplares;
```

Resultado:

```text
+--------------+--------------------------------+------+-----+---------+-------+
| Field        | Type                           | Null | Key | Default | Extra |
+--------------+--------------------------------+------+-----+---------+-------+
| isbn         | char(17)                       | NO   | PRI | NULL    |       |
| num_ejemplar | int                            | NO   | PRI | NULL    |       |
| estado       | enum('bueno','regular','malo') | NO   |     | bueno   |       |
+--------------+--------------------------------+------+-----+---------+-------+
```

Columna a columna: `Null` dice si puede faltar; `Key`, si es primaria (`PRI`) o única (`UNI`); `Default`, el valor por defecto. En `ejemplares` las dos columnas de la clave llevan `PRI`: es una sola clave, formada por las dos.

### Apartado 3.6. Los índices que nacen solos

En la UD4 (apartado 10.3 de aquella unidad) creaste un índice con `CREATE INDEX` y leíste que las claves primarias y las `UNIQUE` «ya llevan índice automático». Ahora puedes verlo. Un índice, recuerda, es una estructura ordenada que el gestor mantiene aparte para encontrar un valor sin leer la tabla entera.

El catálogo tiene una tabla con todos los índices, `information_schema.statistics`:

```sql
SELECT table_name, index_name, column_name, non_unique
FROM information_schema.statistics
WHERE table_schema = 'biblioteca'
ORDER BY table_name, index_name, seq_in_index;
```

Cada fila es una columna de un índice. `non_unique` vale 0 si el índice no admite repetidos. `seq_in_index` es la posición de la columna dentro del índice; aquí solo se usa para ordenar.

Resultado:

```text
+------------+------------+--------------+------------+
| TABLE_NAME | INDEX_NAME | COLUMN_NAME  | NON_UNIQUE |
+------------+------------+--------------+------------+
| ejemplares | PRIMARY    | isbn         |          0 |
| ejemplares | PRIMARY    | num_ejemplar |          0 |
| lectores   | correo     | correo       |          0 |
| lectores   | PRIMARY    | carne        |          0 |
| libros     | PRIMARY    | isbn         |          0 |
| prestamos  | PRIMARY    | num_prestamo |          0 |
+------------+------------+--------------+------------+
```

No has escrito ningún `CREATE INDEX` y hay cinco índices:

- Uno llamado `PRIMARY` en cada tabla: el de su clave primaria. El de `ejemplares` ocupa dos filas porque su clave tiene dos columnas.
- Uno llamado `correo` en `lectores`: el de su `UNIQUE`.

Tiene su lógica. Para saber si un valor está repetido, el gestor tiene que buscarlo cada vez que entra una fila. Sin índice, tendría que leer toda la tabla en cada `INSERT`.

Consecuencia práctica: **antes de crear un índice a mano, mira si ya existe**. Las columnas de las claves ya lo tienen.

### Apartado 3.7. El guion del primer tramo

Este es `biblioteca.sql` tal como debe estar al acabar el apartado. Compáralo con el tuyo, línea a línea:

```sql
INSERT INTO lectores (carne, nombre, telefono, correo) VALUES
(101, 'Marta', '600111222', 'marta@example.org'),
(102, 'Rosa',  '976555444', 'rosa@example.org'),
(103, 'Jorge', '650777888', NULL);

INSERT INTO libros (isbn, titulo) VALUES
('978-84-0000-101-8', 'Aves del río Arba'),
('978-84-0000-102-5', 'Setas de las Cinco Villas');

INSERT INTO ejemplares (isbn, num_ejemplar, estado) VALUES
('978-84-0000-101-8', 1, 'bueno'),
('978-84-0000-101-8', 2, 'regular'),
('978-84-0000-102-5', 1, 'bueno');

INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest, fecha_dev) VALUES
(101, '978-84-0000-102-5', 1, '2026-10-01', '2026-10-05'),
(102, '978-84-0000-102-5', 1, '2026-10-06', '2026-10-19'),
(102, '978-84-0000-102-5', 1, '2026-10-20', NULL);
```

El bloque de arriba es lo último que añades: los datos de la biblioteca, que son los de la UD3. Así, cada vez que ejecutes el guion tendrás la base hecha **y** con sus filas. El guion completo queda así:

```sql
SET NAMES utf8mb4;

DROP DATABASE IF EXISTS biblioteca;
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE libros (
    isbn   CHAR(17) PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL
);

CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT NOT NULL,
    isbn         CHAR(17) NOT NULL,
    num_ejemplar INT NOT NULL,
    fecha_prest  DATE NOT NULL,
    fecha_dev    DATE NULL
);

CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT,
    estado       ENUM('bueno', 'regular', 'malo') NOT NULL DEFAULT 'bueno',
    PRIMARY KEY (isbn, num_ejemplar)
);

CREATE TABLE lectores (
    carne    INT PRIMARY KEY,
    nombre   VARCHAR(60) NOT NULL,
    telefono CHAR(9) NULL,
    correo   VARCHAR(100) NULL UNIQUE
);

INSERT INTO lectores (carne, nombre, telefono, correo) VALUES
(101, 'Marta', '600111222', 'marta@example.org'),
(102, 'Rosa',  '976555444', 'rosa@example.org'),
(103, 'Jorge', '650777888', NULL);

INSERT INTO libros (isbn, titulo) VALUES
('978-84-0000-101-8', 'Aves del río Arba'),
('978-84-0000-102-5', 'Setas de las Cinco Villas');

INSERT INTO ejemplares (isbn, num_ejemplar, estado) VALUES
('978-84-0000-101-8', 1, 'bueno'),
('978-84-0000-101-8', 2, 'regular'),
('978-84-0000-102-5', 1, 'bueno');

INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest, fecha_dev) VALUES
(101, '978-84-0000-102-5', 1, '2026-10-01', '2026-10-05'),
(102, '978-84-0000-102-5', 1, '2026-10-06', '2026-10-19'),
(102, '978-84-0000-102-5', 1, '2026-10-20', NULL);
```

**Comprobación.** Ejecútalo entero dos veces seguidas: ninguna marca roja. Después, cuenta las filas de cada tabla. La consulta apila cuatro recuentos con el `UNION ALL` de la UD4:

```sql
SELECT 'lectores' AS tabla, COUNT(*) AS filas FROM lectores
UNION ALL
SELECT 'libros', COUNT(*) FROM libros
UNION ALL
SELECT 'ejemplares', COUNT(*) FROM ejemplares
UNION ALL
SELECT 'prestamos', COUNT(*) FROM prestamos;
```

Resultado:

```text
+------------+-------+
| tabla      | filas |
+------------+-------+
| lectores   |     3 |
| libros     |     2 |
| ejemplares |     3 |
| prestamos  |     3 |
+------------+-------+
```

Si tus cuatro números coinciden, el primer tramo está terminado.

**Lo que esta base todavía no vigila.** Tiene tipos, claves y datos obligatorios. No tiene relaciones: las cuatro tablas no saben nada unas de otras. Compruébalo con un préstamo a un lector que no existe:

```sql
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (999, '978-84-0000-102-5', 1, '2026-10-21');

SELECT num_prestamo, carne, fecha_prest
FROM prestamos
WHERE carne = 999;
```

Resultado:

```text
+--------------+-------+-------------+
| num_prestamo | carne | fecha_prest |
+--------------+-------+-------------+
|            4 |   999 | 2026-10-21  |
+--------------+-------+-------------+
```

Ha entrado. No hay lector 999, y la base lo acepta. Era el ejemplo de violación de la integridad referencial de la UD3: «prohibido el préstamo del carné 999 si no hay lector 999». Falta la flecha del esquema, la clave ajena. Es lo primero del segundo tramo.

Vuelve a ejecutar el guion para borrar ese préstamo fantasma.

!!! tip "Mientras estás en la empresa (voluntario, sin entrega)"
    Si en la empresa hay una base de datos, fíjate en tres cosas y tráelas apuntadas: qué gestor usan; quién puede crear o cambiar tablas y quién solo consulta; y cómo se llaman las claves de alguna tabla que te enseñen. A la vuelta entenderás mejor los apartados 5 y 10.

### Ejercicios del apartado

- **E12.** En `pruebas_ud5`, crea la tabla `estantes` del ejercicio E6 con su clave primaria y con la planta obligatoria. Demuestra con dos `INSERT` que rechaza un código repetido y una planta vacía, y anota el número de error de cada uno.
- **E13.** La tabla `valoraciones(`**carne** `→ lectores,` **isbn** `→ libros, puntuacion, fecha)` de la UD3 traduce una relación N:M. Créala en `pruebas_ud5` de dos maneras, en dos tablas con nombres distintos: (a) con la clave compuesta del esquema; (b) con una columna nueva `id_valoracion` con `AUTO_INCREMENT` como clave. Mete en las dos la misma valoración dos veces. ¿Cuál lo impide? Explica qué habría que añadirle a la otra para arreglarla.
- **E14.** En la UD3 se dijo que `{carne}` y `{dni}` eran claves candidatas de `lectores`. Escribe, en un comentario, cómo quedaría el `CREATE TABLE lectores` si la biblioteca guardara también el DNI. ¿Qué tipo le pondrías? ¿`NULL` o `NOT NULL`?
- **E15.** Decide `NULL` o `NOT NULL` para cada columna y escribe el motivo en media línea: (a) la fecha de alta de un lector; (b) el segundo apellido; (c) la fecha de baja de un lector; (d) el título de una propuesta de compra; (e) el carné de quien hace una propuesta, sabiendo que se admiten propuestas anónimas en el buzón; (f) la puntuación de una valoración; (g) la planta de un estante; (h) el teléfono de un lector menor de edad.
- **E16.** Ejecuta la consulta de índices del apartado 3.6 cambiando `'biblioteca'` por `'tiendadaw'`. Explica de dónde sale cada índice. Hay alguno que no viene ni de una clave primaria ni de un `UNIQUE`: apunta en qué tablas y sobre qué columnas está. Sabrás de dónde sale en el apartado 5.

---

<div style="page-break-before: always;"></div>

## Apartado 4. A la vuelta de la empresa: repaso y comprobación

Has estado casi un mes fuera. Este apartado te devuelve al punto exacto donde lo dejaste. Hazlo entero antes de seguir: son veinte minutos.

### Apartado 4.1. Deja la base como estaba

1. Abre Workbench y tu conexión.
2. Abre `biblioteca.sql` con **File → Open SQL Script…**. Si no lo encuentras, crea el fichero de nuevo y copia dentro el guion completo del apartado 3.7.
3. Ejecútalo entero con el primer rayo.
4. Abre `pruebas.sql` y ejecuta su primera línea, `USE biblioteca;`.

**Comprobación.** Dos consultas. La primera, las tablas:

```sql
SHOW TABLES;
```

Resultado:

```text
+----------------------+
| Tables_in_biblioteca |
+----------------------+
| ejemplares           |
| lectores             |
| libros               |
| prestamos            |
+----------------------+
```

La segunda, las claves. Le pregunta al catálogo por las columnas que tienen algo en `Key`:

```sql
SELECT table_name, column_name, column_type, column_key
FROM information_schema.columns
WHERE table_schema = 'biblioteca'
  AND column_key <> ''
ORDER BY table_name, ordinal_position;
```

`information_schema.columns` tiene una fila por cada columna de cada tabla. `column_key` es lo mismo que la columna `Key` de `DESCRIBE`; la condición `<> ''` deja fuera las columnas que la tienen vacía. `ordinal_position` es el orden de la columna dentro de su tabla.

Resultado:

```text
+------------+--------------+--------------+------------+
| TABLE_NAME | COLUMN_NAME  | COLUMN_TYPE  | COLUMN_KEY |
+------------+--------------+--------------+------------+
| ejemplares | isbn         | char(17)     | PRI        |
| ejemplares | num_ejemplar | int          | PRI        |
| lectores   | carne        | int          | PRI        |
| lectores   | correo       | varchar(100) | UNI        |
| libros     | isbn         | char(17)     | PRI        |
| prestamos  | num_prestamo | int          | PRI        |
+------------+--------------+--------------+------------+
```

Seis filas: cinco columnas de clave primaria (`PRI`) y una única (`UNI`). Si te sale esto, tu base está como el último día.

### Apartado 4.2. Repaso en cinco preguntas

Contesta cada una **sin mirar**. Después compruébala como se indica. Si fallas alguna, tienes el apartado donde releerla.

| Pregunta | Cómo se comprueba | Dónde está |
|---|---|---|
| 1. ¿Qué pasa si ejecutas tu guion dos veces seguidas? | Ejecútalo dos veces y mira el panel Output | Apartado 1.3 |
| 2. Para esta base, ¿`'ROSA'` es igual a `'rosa'`? | `SELECT 'ROSA' = 'rosa';` | Apartado 1.4 |
| 3. ¿Entra un ISBN de 18 caracteres en `libros`? ¿Qué número de error da? | Un `INSERT` con una cifra de más | Apartado 2.2 |
| 4. ¿Puedes meter otro ejemplar número 1 del libro `978-84-0000-101-8`? ¿Y un ejemplar número 3? | Dos `INSERT` en `ejemplares` | Apartado 3.2 |
| 5. ¿Qué queda en `fecha_dev` si el `INSERT` de un préstamo no la nombra? ¿Y en `estado` si el de un ejemplar no lo nombra? | Dos `INSERT` y dos `SELECT` | Apartados 3.3 y 3.5 |

Cuando acabes, **ejecuta el guion otra vez** para limpiar las filas de prueba.

### Apartado 4.3. Lo que falta

Compara el esquema de la UD3 con lo que has construido:

| En el esquema de la UD3 | En tu base | Dónde se resuelve |
|---|---|---|
| Nombre de la tabla y columnas | Hecho | Apartado 2 |
| Negrita: clave primaria | Hecho | Apartado 3 |
| Claves alternativas, datos obligatorios | Hecho | Apartado 3 |
| **Flecha: clave ajena**, con su política de borrado | Falta | Apartado 5 |
| Reglas como «la devolución no puede ser anterior al préstamo» | Falta | Apartado 6 |

El último experimento del apartado 3.7 lo dejó claro: la base acepta un préstamo del carné 999. Las tablas están bien hechas, pero sueltas. Toca relacionarlas.

### Ejercicios del apartado

- **E17.** Sin mirar los apuntes, escribe en un comentario qué significan `PRI`, `UNI`, `YES` y `auto_increment` en la salida de un `DESCRIBE`, y en qué columna aparece cada uno. Compruébalo con `DESCRIBE prestamos;`.
- **E18.** Escribe en `pruebas.sql` cinco `INSERT` que la base **deba rechazar**, uno por cada regla distinta de las que has declarado (tipo, longitud, clave primaria, valor único, dato obligatorio). Delante de cada uno, en un comentario, el número de error que esperas. Ejecútalos y corrige tus predicciones. Guarda el fichero: es tu primer guion de pruebas, y en el apartado 6 lo ampliarás.

---

<div style="page-break-before: always;"></div>

## Apartado 5. Claves ajenas y políticas de borrado y actualización

### Apartado 5.1. De la flecha a FOREIGN KEY

En el esquema de la UD3, `prestamos(…, carne → lectores, …)` llevaba una flecha: el carné de un préstamo tiene que ser el de un lector que exista. Eso es una **clave ajena**: una columna cuyos valores deben existir en la clave de otra tabla. En SQL se llama `FOREIGN KEY`.

Dos palabras para todo el apartado. La tabla a la que se apunta es la **madre** (`lectores`). La tabla que apunta es la **hija** (`prestamos`).

Una clave ajena se escribe al final de la tabla hija, como la clave primaria compuesta. Cambia `prestamos` en tu guion:

```sql
CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT NOT NULL,
    isbn         CHAR(17) NOT NULL,
    num_ejemplar INT NOT NULL,
    fecha_prest  DATE NOT NULL,
    fecha_dev    DATE NULL,
    CONSTRAINT fk_prestamos_lectores
        FOREIGN KEY (carne) REFERENCES lectores (carne)
);
```

Hay una coma nueva detrás de `fecha_dev` y dos líneas nuevas, que son una sola restricción:

- `CONSTRAINT fk_prestamos_lectores` le pone **nombre** a la restricción. El nombre lo eliges tú; aquí, `fk_` (de *foreign key*), la hija y la madre. Sirve para reconocerla en los mensajes de error. Si no lo pones, MySQL inventa uno como `prestamos_ibfk_1`.
- `FOREIGN KEY (carne)` dice qué columna de **esta** tabla es la ajena.
- `REFERENCES lectores (carne)` dice a qué tabla y a qué columna apunta.

Ejecuta el guion entero. Falla:

```text
ERROR 1824 (HY000): Failed to open the referenced table 'lectores'
```

Si tu Workbench sigue ejecutando después de un error, verás más marcas rojas debajo. Mira siempre la **primera**: las demás son consecuencia de ella.

«No se ha podido abrir la tabla referenciada `lectores`». Mira el orden de tu guion: `prestamos` se crea **antes** que `lectores`. Cuando el gestor lee la clave ajena, la tabla madre todavía no existe.

Primera regla de las claves ajenas: **la madre se crea antes que la hija**. Reordena el guion cortando y pegando las tablas enteras. El orden que funciona es:

1. `lectores`
2. `libros`
3. `ejemplares`
4. `prestamos`


Los `INSERT` del final ya estaban en ese orden, y no es casualidad: las filas de la madre también tienen que entrar antes que las de la hija.

Ejecuta el guion otra vez: sin errores. Ahora repite en `pruebas.sql` el préstamo fantasma del apartado 3.7:

```sql
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (999, '978-84-0000-102-5', 1, '2026-10-21');
```

Resultado:

```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`biblioteca`.`prestamos`, CONSTRAINT `fk_prestamos_lectores` FOREIGN KEY (`carne`) REFERENCES `lectores` (`carne`))
```

El mensaje es largo, pero se lee por trozos:

- «No se puede añadir o actualizar una fila hija: falla una restricción de clave ajena».
- Entre paréntesis, cuál: la tabla hija (`biblioteca.prestamos`), el nombre que le pusiste (`fk_prestamos_lectores`) y su definición.

El carné 999 ya no entra. Es la **integridad referencial** de la UD3, vigilada por el gestor.

Otras dos reglas, además del orden:

- **La columna apuntada tiene que ser clave** de la madre: su clave primaria o una columna `UNIQUE`. Tiene sentido: la flecha debe llegar a una sola fila.
- **Las dos columnas tienen que ser del mismo tipo.** Era la regla escondida del apartado 2.6.

Comprueba la segunda con una tabla de prueba en la que el carné es un texto:

```sql
CREATE TABLE prueba_tipo (
    id    INT PRIMARY KEY,
    carne CHAR(5),
    FOREIGN KEY (carne) REFERENCES lectores (carne)
);
```

Resultado:

```text
ERROR 3780 (HY000): Referencing column 'carne' and referenced column 'carne' in foreign key constraint 'prueba_tipo_ibfk_1' are incompatible.
```

«La columna que referencia y la columna referenciada son incompatibles». La tabla no se ha creado. Fíjate en el nombre de la restricción: no le pusiste ninguno y el gestor ha inventado `prueba_tipo_ibfk_1`.

**Un índice más que nace solo.** Mira los índices de `prestamos` con la consulta del apartado 3.6, ahora para una sola tabla:

```sql
SELECT table_name, index_name, column_name, non_unique
FROM information_schema.statistics
WHERE table_schema = 'biblioteca'
  AND table_name = 'prestamos'
ORDER BY index_name, seq_in_index;
```

Resultado:

```text
+------------+-----------------------+--------------+------------+
| TABLE_NAME | INDEX_NAME            | COLUMN_NAME  | NON_UNIQUE |
+------------+-----------------------+--------------+------------+
| prestamos  | fk_prestamos_lectores | carne        |          1 |
| prestamos  | PRIMARY               | num_prestamo |          0 |
+------------+-----------------------+--------------+------------+
```

Hay un índice nuevo sobre `carne`, con el nombre de la clave ajena. MySQL lo crea para poder comprobar deprisa la restricción. `non_unique` vale 1: un mismo lector puede tener muchos préstamos. Es el índice «que nadie había creado» de la UD4, y la respuesta al ejercicio E16.

### Apartado 5.2. Claves ajenas de varias columnas

En la biblioteca hay otras dos flechas.

La primera es la de `ejemplares(`**isbn** `→ libros,` **num_ejemplar**`, estado)`. Aquí `isbn` hace el doble papel que anunciaba la UD3: es parte de la clave primaria **y** es clave ajena hacia `libros`. No hay conflicto: son dos restricciones sobre la misma columna.

La segunda es la del ejemplar prestado. Un ejemplar se identifica con dos columnas, así que la clave ajena de `prestamos` hacia `ejemplares` tiene **dos columnas**. Se escriben las dos entre paréntesis, en el mismo orden a los dos lados.

Cambia las dos tablas en tu guion:

```sql
CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT,
    estado       ENUM('bueno', 'regular', 'malo') NOT NULL DEFAULT 'bueno',
    PRIMARY KEY (isbn, num_ejemplar),
    CONSTRAINT fk_ejemplares_libros
        FOREIGN KEY (isbn) REFERENCES libros (isbn)
);
```

```sql
CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT NOT NULL,
    isbn         CHAR(17) NOT NULL,
    num_ejemplar INT NOT NULL,
    fecha_prest  DATE NOT NULL,
    fecha_dev    DATE NULL,
    CONSTRAINT fk_prestamos_lectores
        FOREIGN KEY (carne) REFERENCES lectores (carne),
    CONSTRAINT fk_prestamos_ejemplares
        FOREIGN KEY (isbn, num_ejemplar) REFERENCES ejemplares (isbn, num_ejemplar)
);
```

Ejecuta el guion. En `pruebas.sql`, presta el ejemplar 3 de *Aves del río Arba*. Ese libro existe, pero solo tiene los ejemplares 1 y 2:

```sql
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (101, '978-84-0000-101-8', 3, '2026-10-21');
```

Resultado:

```text
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`biblioteca`.`prestamos`, CONSTRAINT `fk_prestamos_ejemplares` FOREIGN KEY (`isbn`, `num_ejemplar`) REFERENCES `ejemplares` (`isbn`, `num_ejemplar`))
```

Rechazado, y por `fk_prestamos_ejemplares`. Lo que se comprueba es **la pareja**: no basta con que exista el ISBN y exista algún ejemplar número 3 en otro libro.

!!! warning "El error típico: dos claves ajenas sueltas"
    Escribir una clave ajena para `isbn` y otra para `num_ejemplar` no es lo mismo. La primera comprobaría que el libro existe; la segunda no tendría a dónde apuntar, porque `num_ejemplar` solo no es clave de nada. Si la madre tiene clave compuesta, la hija lleva **una** clave ajena compuesta.

### Apartado 5.3. Qué pasa al borrar, si no dices nada

La UD3 planteaba la pregunta que falta (apartado 3 de aquella unidad): ¿qué pasa cuando alguien toca **la fila a la que otras apuntan**? Rosa, carné 102, tiene dos préstamos. Intenta darla de baja:

```sql
DELETE FROM lectores
WHERE carne = 102;
```

`DELETE FROM lectores WHERE carne = 102` borra de `lectores` las filas que cumplen el `WHERE`. Es otra sentencia prestada de la UD6. Una sola advertencia: **sin `WHERE` borraría todas**.

Resultado:

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`biblioteca`.`prestamos`, CONSTRAINT `fk_prestamos_lectores` FOREIGN KEY (`carne`) REFERENCES `lectores` (`carne`))
```

«No se puede borrar o actualizar una fila madre: falla una restricción de clave ajena». Rosa sigue en la tabla. No has escrito ninguna política y el gestor ha aplicado una. Pregúntale al catálogo cuál:

```sql
SELECT constraint_name, table_name, referenced_table_name, delete_rule, update_rule
FROM information_schema.referential_constraints
WHERE constraint_schema = 'biblioteca'
ORDER BY constraint_name;
```

`information_schema.referential_constraints` tiene una fila por cada clave ajena. `delete_rule` es lo que hace al borrar la fila madre y `update_rule`, lo que hace al cambiarle la clave.

Resultado:

```text
+-------------------------+------------+-----------------------+-------------+-------------+
| CONSTRAINT_NAME         | TABLE_NAME | REFERENCED_TABLE_NAME | DELETE_RULE | UPDATE_RULE |
+-------------------------+------------+-----------------------+-------------+-------------+
| fk_ejemplares_libros    | ejemplares | libros                | NO ACTION   | NO ACTION   |
| fk_prestamos_ejemplares | prestamos  | ejemplares            | NO ACTION   | NO ACTION   |
| fk_prestamos_lectores   | prestamos  | lectores              | NO ACTION   | NO ACTION   |
+-------------------------+------------+-----------------------+-------------+-------------+
```

`NO ACTION` en todas. Lo decía la UD3: en MySQL, `NO ACTION` equivale a **rechazar**. Es la política que se aplica cuando no escribes ninguna.

Rechazar es prudente, y muchas veces es lo correcto. El problema de no escribirla no es lo que hace el gestor: es que **nadie lo ha decidido**. Quien lea tu guion no sabrá si querías rechazar o si te olvidaste. Era el error 3 de la UD3: cada flecha lleva su política anotada. Aquí, escrita.

### Apartado 5.4. Las tres políticas, escritas

Esta es la tabla de la UD3, con la columna que entonces era «vocabulario» convertida en sintaxis:

| Política (UD3) | Palabra | Al borrar la fila madre | Al cambiar su clave |
|---|---|---|---|
| Rechazar | `RESTRICT` | Falla si hay hijas que apuntan | Falla si hay hijas que apuntan |
| Propagar | `CASCADE` | Se borran también las hijas | Las hijas reciben la clave nueva |
| Poner a NULL | `SET NULL` | La clave ajena de las hijas pasa a NULL | La clave ajena de las hijas pasa a NULL |

La palabra se escribe detrás de la clave ajena, precedida de `ON DELETE` («al borrar») o de `ON UPDATE` («al actualizar»). Son dos decisiones separadas y cada clave ajena lleva las suyas.

Las decisiones de la biblioteca. Las de borrado son las que se razonaron en la UD3:

| Clave ajena | Al borrar | Por qué | Al actualizar |
|---|---|---|---|
| `prestamos.carne → lectores` | `RESTRICT` | Un lector con préstamos tiene historia que conservar | `CASCADE` |
| `prestamos.(isbn, num_ejemplar) → ejemplares` | `RESTRICT` | Un ejemplar prestado no desaparece sin más | `RESTRICT` |
| `ejemplares.isbn → libros` | `CASCADE` | Los ejemplares no tienen sentido sin su libro | `RESTRICT` |
| `propuestas_compra.carne → lectores` | `SET NULL` | La propuesta sobrevive, sin autor | `CASCADE` |

En la columna de actualizar: si la biblioteca renumera un carné, el cambio viaja a los préstamos y a las propuestas (`CASCADE`, como en el ejemplo de la UD3). Un ISBN no cambia nunca: si alguien lo intenta, es un error, y debe fallar (`RESTRICT`).

La última fila trae una tabla nueva. Es la de la UD3: `propuestas_compra(`**num_propuesta**`, titulo, carne → lectores)`, con propuestas que pueden ser anónimas. Por eso su `carne` admite NULL.

Cambia en tu guion `ejemplares` y `prestamos`, y añade `propuestas_compra` detrás de `prestamos`:

```sql
CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT,
    estado       ENUM('bueno', 'regular', 'malo') NOT NULL DEFAULT 'bueno',
    PRIMARY KEY (isbn, num_ejemplar),
    CONSTRAINT fk_ejemplares_libros
        FOREIGN KEY (isbn) REFERENCES libros (isbn)
        ON DELETE CASCADE
        ON UPDATE RESTRICT
);
```

```sql
CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT NOT NULL,
    isbn         CHAR(17) NOT NULL,
    num_ejemplar INT NOT NULL,
    fecha_prest  DATE NOT NULL,
    fecha_dev    DATE NULL,
    CONSTRAINT fk_prestamos_lectores
        FOREIGN KEY (carne) REFERENCES lectores (carne)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CONSTRAINT fk_prestamos_ejemplares
        FOREIGN KEY (isbn, num_ejemplar) REFERENCES ejemplares (isbn, num_ejemplar)
        ON DELETE RESTRICT
        ON UPDATE RESTRICT
);
```

```sql
CREATE TABLE propuestas_compra (
    num_propuesta INT PRIMARY KEY AUTO_INCREMENT,
    titulo        VARCHAR(150) NOT NULL,
    carne         INT NULL,
    CONSTRAINT fk_propuestas_lectores
        FOREIGN KEY (carne) REFERENCES lectores (carne)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);
```

Cada clave ajena ocupa ahora cuatro líneas: el nombre, la flecha, qué pasa al borrar y qué pasa al actualizar. La coma va solo al final de la restricción entera, y solo si detrás viene otra.

Y al final del guion, detrás de los `INSERT` que ya tienes, las tres propuestas de la UD3. La tercera es la del buzón, sin autor:

```sql
INSERT INTO lectores (carne, nombre, telefono, correo) VALUES
(101, 'Marta', '600111222', 'marta@example.org'),
(102, 'Rosa',  '976555444', 'rosa@example.org'),
(103, 'Jorge', '650777888', NULL);

INSERT INTO libros (isbn, titulo) VALUES
('978-84-0000-101-8', 'Aves del río Arba'),
('978-84-0000-102-5', 'Setas de las Cinco Villas');

INSERT INTO ejemplares (isbn, num_ejemplar, estado) VALUES
('978-84-0000-101-8', 1, 'bueno'),
('978-84-0000-101-8', 2, 'regular'),
('978-84-0000-102-5', 1, 'bueno');

INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest, fecha_dev) VALUES
(101, '978-84-0000-102-5', 1, '2026-10-01', '2026-10-05'),
(102, '978-84-0000-102-5', 1, '2026-10-06', '2026-10-19'),
(102, '978-84-0000-102-5', 1, '2026-10-20', NULL);

INSERT INTO propuestas_compra (titulo, carne) VALUES
('Árboles del Moncayo', 102),
('Historia del Canal de Tauste', 103),
('Recetario de la huerta del Arba', NULL);
```


Ejecuta el guion entero y repite la consulta al catálogo del apartado 5.3:

```sql
SELECT constraint_name, table_name, referenced_table_name, delete_rule, update_rule
FROM information_schema.referential_constraints
WHERE constraint_schema = 'biblioteca'
ORDER BY constraint_name;
```

Resultado:

```text
+-------------------------+-------------------+-----------------------+-------------+-------------+
| CONSTRAINT_NAME         | TABLE_NAME        | REFERENCED_TABLE_NAME | DELETE_RULE | UPDATE_RULE |
+-------------------------+-------------------+-----------------------+-------------+-------------+
| fk_ejemplares_libros    | ejemplares        | libros                | CASCADE     | RESTRICT    |
| fk_prestamos_ejemplares | prestamos         | ejemplares            | RESTRICT    | RESTRICT    |
| fk_prestamos_lectores   | prestamos         | lectores              | RESTRICT    | CASCADE     |
| fk_propuestas_lectores  | propuestas_compra | lectores              | SET NULL    | CASCADE     |
+-------------------------+-------------------+-----------------------+-------------+-------------+
```

Cuatro claves ajenas, y cada una con lo que has decidido. Compara fila a fila con la tabla de decisiones de arriba: esta consulta es la manera de **comprobar** que tu guion dice lo que tú querías.

Ahora, las escenas de la UD3, ejecutadas. Después de cada una, **vuelve a ejecutar el guion** para dejar la base como estaba.

**Escena 1. Rechazar.** Rosa (102) pide la baja. Tiene dos préstamos y una propuesta:

```sql
DELETE FROM lectores
WHERE carne = 102;

SELECT num_propuesta, titulo, carne
FROM propuestas_compra
WHERE carne = 102;
```

Resultado:

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`biblioteca`.`prestamos`, CONSTRAINT `fk_prestamos_lectores` FOREIGN KEY (`carne`) REFERENCES `lectores` (`carne`) ON DELETE RESTRICT ON UPDATE CASCADE)
+---------------+---------------------+-------+
| num_propuesta | titulo              | carne |
+---------------+---------------------+-------+
|             1 | Árboles del Moncayo |   102 |
+---------------+---------------------+-------+
```

El borrado falla por `fk_prestamos_lectores`. Y mira la propuesta de Rosa: sigue con su 102. Esa clave ajena decía «poner a NULL», pero no ha llegado a actuar. **Basta una clave ajena que rechace para detener el borrado entero.**

**Escena 2. Propagar.** Se descataloga *Aves del río Arba*, que nunca se prestó:

```sql
DELETE FROM libros
WHERE isbn = '978-84-0000-101-8';

SELECT isbn, num_ejemplar, estado
FROM ejemplares
ORDER BY isbn, num_ejemplar;
```

Resultado:

```text
+-------------------+--------------+--------+
| isbn              | num_ejemplar | estado |
+-------------------+--------------+--------+
| 978-84-0000-102-5 |            1 | bueno  |
+-------------------+--------------+--------+
```

Has borrado una fila de `libros` y han desaparecido dos de `ejemplares`, sin nombrarlas. Queda solo el ejemplar del otro libro.

**Escena 3. Poner a NULL.** Jorge (103) pide la baja. No tiene préstamos; solo una propuesta:

```sql
DELETE FROM lectores
WHERE carne = 103;

SELECT num_propuesta, titulo, carne
FROM propuestas_compra
ORDER BY num_propuesta;
```

Resultado:

```text
+---------------+---------------------------------+-------+
| num_propuesta | titulo                          | carne |
+---------------+---------------------------------+-------+
|             1 | Árboles del Moncayo             |   102 |
|             2 | Historia del Canal de Tauste    |  NULL |
|             3 | Recetario de la huerta del Arba |  NULL |
+---------------+---------------------------------+-------+
```

Jorge ya no está, y su propuesta, la 2, sigue ahí con el carné a NULL. Es la misma tabla «después» que dibujó la UD3.


Ejecuta el guion para recuperar a Jorge y el libro.

**Escena 4. Propagar al actualizar.** La biblioteca renumera carnés y el de Rosa pasa del 102 al 202:

```sql
UPDATE lectores
SET carne = 202
WHERE carne = 102;

SELECT num_prestamo, carne
FROM prestamos
ORDER BY num_prestamo;

SELECT num_propuesta, carne
FROM propuestas_compra
ORDER BY num_propuesta;
```

`UPDATE lectores SET carne = 202 WHERE carne = 102` cambia el valor de `carne` en las filas que cumplen el `WHERE`. Tercera y última sentencia prestada de la UD6.

Resultado:

```text
+--------------+-------+
| num_prestamo | carne |
+--------------+-------+
|            1 |   101 |
|            2 |   202 |
|            3 |   202 |
+--------------+-------+
+---------------+-------+
| num_propuesta | carne |
+---------------+-------+
|             1 |   202 |
|             2 |   103 |
|             3 |  NULL |
+---------------+-------+
```

Has cambiado una fila de `lectores`. Los préstamos 2 y 3 y la propuesta 1 han recibido el 202 solos.


Ejecuta el guion otra vez.

**Escena 5. Una cascada que se encuentra con un rechazo.** Intenta descatalogar el otro libro, *Setas de las Cinco Villas*, que sí se ha prestado:

```sql
DELETE FROM libros
WHERE isbn = '978-84-0000-102-5';
```

Resultado:

```text
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`biblioteca`.`prestamos`, CONSTRAINT `fk_prestamos_ejemplares` FOREIGN KEY (`isbn`, `num_ejemplar`) REFERENCES `ejemplares` (`isbn`, `num_ejemplar`) ON DELETE RESTRICT ON UPDATE RESTRICT)
```

Lee qué restricción falla: `fk_prestamos_ejemplares`. El borrado del libro quiso propagarse a su ejemplar (`CASCADE`), pero ese ejemplar tiene préstamos que lo protegen (`RESTRICT`). Resultado: no se borra **nada**, ni el ejemplar ni el libro. Las políticas se encadenan, y la más prudente gana.

!!! warning "Las dos tentaciones"
    **`CASCADE` por comodidad.** «Así no me da errores al borrar». Con `ON DELETE CASCADE` en `prestamos.carne`, dar de baja a Rosa borraría su historial de préstamos sin avisar. `CASCADE` solo cuando las hijas no tienen sentido sin la madre.

    **`SET NULL` donde no cabe.** Solo vale si la columna admite NULL.

Comprueba la segunda. `prestamos.carne` es `NOT NULL`; una tabla de prueba igual:

```sql
CREATE TABLE prueba_set_null (
    id    INT PRIMARY KEY,
    carne INT NOT NULL,
    FOREIGN KEY (carne) REFERENCES lectores (carne)
        ON DELETE SET NULL
);
```

Resultado:

```text
ERROR 1830 (HY000): Column 'carne' cannot be NOT NULL: needed in a foreign key constraint 'prueba_set_null_ibfk_1' SET NULL
```

«La columna `carne` no puede ser NOT NULL: se necesita en una clave ajena con SET NULL». El gestor ve la contradicción al crear la tabla, antes de que haya una sola fila.

### Ejercicios del apartado

- **E19.** En la UD3 (apartado 6.4 de aquella unidad) los libros acababan como `libros(`**isbn**`, titulo, cod_estante → estantes)`. En `pruebas_ud5`, crea `estantes` (ejercicio E12) y una tabla `libros_estante` con esas tres columnas y su clave ajena con nombre. Mete los estantes `E1` y `E2` y demuestra que un libro del estante `E9` no entra. Anota el número de error.
- **E20.** La UD3 guardaba los teléfonos en `telefonos_lector(`**carne** `→ lectores,` **telefono**`)`. Con esa tabla y las cinco de la biblioteca, escribe en un comentario un orden válido para **crear** las seis y un orden válido para **borrarlas** una a una. ¿Hay más de un orden válido? ¿Por qué?
- **E21.** Añade `telefonos_lector` a tu guion, con su clave primaria compuesta y su clave ajena. En la UD3, el caso gemelo del club deportivo decía «los teléfonos no sobreviven a su dueño»: escribe la política que lo cumple. Demuéstralo metiendo dos teléfonos de Jorge y dándolo de baja.
- **E22.** Añade a tu guion la tabla `valoraciones(`**carne** `→ lectores,` **isbn** `→ libros, puntuacion, fecha)`. Decide la política de borrado y de actualización de sus dos claves ajenas y justifica cada una en un comentario de una línea. Comprueba con la consulta al catálogo que ha quedado lo que querías.
- **E23.** Abre el apartado 4.4 de la UD3: el esquema del club deportivo trae la política de borrado de cada clave ajena escrita en palabras. Haz una tabla con cinco filas (una por clave ajena) y las columnas: tabla hija, columna, tabla madre, política en palabras, cláusula `ON DELETE`.
- **E24.** Escribe el guion completo del club deportivo, `club.sql`: base `club`, las seis tablas con tipos, claves primarias, datos obligatorios y claves ajenas con sus políticas, en un orden que funcione. Tiene que poder ejecutarse dos veces seguidas. Mete dos filas en cada tabla y comprueba una política de cada clase.
- **E25.** Las claves ajenas de TiendaDAW no llevan política. **Sin borrar nada**, averigua con el catálogo qué pasaría al borrar el cliente 1, que tiene pedidos. Después propón, en un comentario, la política de borrado que le pondrías a cada una de sus tres claves ajenas y por qué.

---

<div style="page-break-before: always;"></div>

## Apartado 6. Restricciones de validación y pruebas de rechazo

### Apartado 6.1. CHECK: una condición que cada fila cumple

Los tipos, las claves y las claves ajenas no lo cubren todo. En la lista de restricciones de la UD3 (apartado 5 de aquella unidad) había reglas como esta: «la fecha de devolución, si existe, es posterior a la de préstamo». Ningún tipo la vigila: las dos son fechas correctas.

Para eso está `CHECK`: una **condición** escrita en la tabla, que cada fila tiene que cumplir para entrar. La condición se escribe como las de un `WHERE`. Es lo que el currículo llama restricción de validación.

Cambia `prestamos` en tu guion. Solo se añade la última restricción:

```sql
CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT NOT NULL,
    isbn         CHAR(17) NOT NULL,
    num_ejemplar INT NOT NULL,
    fecha_prest  DATE NOT NULL,
    fecha_dev    DATE NULL,
    CONSTRAINT fk_prestamos_lectores
        FOREIGN KEY (carne) REFERENCES lectores (carne)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CONSTRAINT fk_prestamos_ejemplares
        FOREIGN KEY (isbn, num_ejemplar) REFERENCES ejemplares (isbn, num_ejemplar)
        ON DELETE RESTRICT
        ON UPDATE RESTRICT,
    CONSTRAINT chk_prestamos_fechas
        CHECK (fecha_dev >= fecha_prest)
);
```

- `CONSTRAINT chk_prestamos_fechas` le pone nombre, igual que a las claves ajenas; `chk_` de *check*.
- `CHECK (fecha_dev >= fecha_prest)` es la condición, entre paréntesis: la devolución, el mismo día o después.

Ejecuta el guion. En `pruebas.sql`, un préstamo devuelto la víspera de hacerse:

```sql
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest, fecha_dev)
VALUES (101, '978-84-0000-101-8', 1, '2026-10-21', '2026-10-20');
```

Resultado:

```text
ERROR 3819 (HY000): Check constraint 'chk_prestamos_fechas' is violated.
```

«Se incumple la restricción de comprobación `chk_prestamos_fechas`». El nombre que le pusiste te dice qué regla ha saltado.

Queda una duda: ¿y los préstamos sin devolver? Su `fecha_dev` es NULL. Pruébalo:

```sql
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest, fecha_dev)
VALUES (101, '978-84-0000-101-8', 1, '2026-10-21', NULL);

SELECT num_prestamo, fecha_prest, fecha_dev
FROM prestamos
WHERE fecha_dev IS NULL;
```

Resultado:

```text
+--------------+-------------+-----------+
| num_prestamo | fecha_prest | fecha_dev |
+--------------+-------------+-----------+
|            3 | 2026-10-20  | NULL      |
|            4 | 2026-10-21  | NULL      |
+--------------+-------------+-----------+
```

Ha entrado. Comparar con NULL no da ni verdadero ni falso: da «desconocido», la lógica de tres valores de la UD4. Y un `CHECK` solo rechaza cuando la condición es **falsa**. Aquí es justo lo que queremos, el «si existe» de la regla. Pero recuérdalo: **un `CHECK` no impide los NULL**. Para eso está `NOT NULL`.

Un `CHECK` que mira una sola columna se puede escribir también detrás de ella. Un ejemplar no puede tener el número 0 ni un número negativo. Cambia `ejemplares`:

```sql
CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT CHECK (num_ejemplar >= 1),
    estado       ENUM('bueno', 'regular', 'malo') NOT NULL DEFAULT 'bueno',
    PRIMARY KEY (isbn, num_ejemplar),
    CONSTRAINT fk_ejemplares_libros
        FOREIGN KEY (isbn) REFERENCES libros (isbn)
        ON DELETE CASCADE
        ON UPDATE RESTRICT
);
```

Ejecuta el guion y prueba:

```sql
INSERT INTO ejemplares (isbn, num_ejemplar)
VALUES ('978-84-0000-102-5', 0);
```

Resultado:

```text
ERROR 3819 (HY000): Check constraint 'ejemplares_chk_1' is violated.
```

Funciona igual, pero el nombre lo ha inventado el gestor: `ejemplares_chk_1`. Con una restricción por tabla da lo mismo. Con cinco, un mensaje que dice `chk_1` obliga a ir a mirar cuál era. **Ponles nombre.**

### Apartado 6.2. Lo que un CHECK no puede vigilar

Un `CHECK` mira **la fila que entra**, y nada más. No puede mirar otras filas, ni otras tablas, ni el calendario. Dos reglas de la biblioteca lo demuestran.

«Un ejemplar no puede tener dos préstamos vivos a la vez» (la RS-03 de la UD3). Para saberlo habría que mirar los demás préstamos de ese ejemplar, es decir, hacer una consulta dentro del `CHECK`:

```sql
CREATE TABLE prueba_check_1 (
    carne INT,
    CHECK (carne IN (SELECT carne FROM lectores))
);
```

Resultado:

```text
ERROR 3815 (HY000): An expression of a check constraint 'prueba_check_1_chk_1' contains disallowed function.
```

«La expresión de la restricción contiene una función no permitida». MySQL no deja poner una consulta dentro de un `CHECK`.

«No se apunta un préstamo con fecha futura». Habría que comparar con el día de hoy, que en MySQL se obtiene con `CURDATE()`:

```sql
CREATE TABLE prueba_check_2 (
    fecha_prest DATE,
    CHECK (fecha_prest <= CURDATE())
);
```

Resultado:

```text
ERROR 3814 (HY000): An expression of a check constraint 'prueba_check_2_chk_1' contains disallowed function: curdate.
```

Tampoco, y esta vez nombra la función: `curdate`. La razón es de fondo: una fila que hoy cumple la condición podría dejar de cumplirla mañana sin que nadie la toque, y un `CHECK` tiene que ser verdad siempre.

Con esto ya puedes repartir las reglas de la UD3 por mecanismo:

| Regla de la biblioteca | Mecanismo | Dónde |
|---|---|---|
| Todo préstamo pertenece a un lector existente | Clave ajena | Apartado 5 |
| El correo del lector es único | `UNIQUE` | Apartado 3.4 |
| La devolución no es anterior al préstamo | `CHECK` | Apartado 6.1 |
| La puntuación de una valoración está entre 1 y 5 | `CHECK` | Ejercicio E26 |
| Un ejemplar no tiene dos préstamos vivos a la vez | Ninguno de esta unidad: disparador | UD7 |
| No se presta a quien tiene préstamos vencidos | Ninguno de esta unidad: disparador o la aplicación | UD7 |

Las dos últimas siguen en tu lista de restricciones semánticas, con su «mecanismo previsto». No es un fallo de tu base: es saber hasta dónde llega cada herramienta.

### Apartado 6.3. El guion de pruebas

Llevas toda la unidad haciendo lo mismo: escribir una regla y, acto seguido, intentar romperla. Eso es un método, y tiene nombre: **prueba de rechazo**. Una restricción que no has intentado romper es una restricción que no sabes si funciona.

Reúne las pruebas en un fichero aparte, `biblioteca-pruebas.sql`, en la misma carpeta. Cada prueba lleva delante, en un comentario, qué regla ataca y qué error esperas:

```sql
USE biblioteca;

-- P1 · tipo: fecha imposible · espero 1292
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (101, '978-84-0000-101-8', 1, '2026-02-30');

-- P2 · longitud: ISBN de 18 caracteres · espero 1406
INSERT INTO libros (isbn, titulo)
VALUES ('978-84-0000-103-22', 'Recetario de la huerta del Arba');

-- P3 · clave primaria: ejemplar repetido · espero 1062
INSERT INTO ejemplares (isbn, num_ejemplar)
VALUES ('978-84-0000-101-8', 1);

-- P4 · clave alternativa: correo repetido · espero 1062
INSERT INTO lectores (carne, nombre, correo)
VALUES (104, 'Lucía', 'rosa@example.org');

-- P5 · obligatorio: libro sin título · espero 1364
INSERT INTO libros (isbn)
VALUES ('978-84-0000-103-2');

-- P6 · clave ajena: préstamo a un lector que no existe · espero 1452
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (999, '978-84-0000-102-5', 1, '2026-10-21');

-- P7 · política RESTRICT: baja de una lectora con préstamos · espero 1451
DELETE FROM lectores
WHERE carne = 102;

-- P8 · CHECK: devolución anterior al préstamo · espero 3819
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest, fecha_dev)
VALUES (101, '978-84-0000-101-8', 1, '2026-10-21', '2026-10-20');

-- P9 · CHECK: ejemplar número 0 · espero 3819
INSERT INTO ejemplares (isbn, num_ejemplar)
VALUES ('978-84-0000-102-5', 0);
```

Este guion es raro: **tiene que fallar entero**. Para ejecutarlo de una vez, Workbench no debe pararse en el primer error: es el botón de la barra que explica el apartado 5 de la guía de instalación. Si prefieres no tocarlo, ejecuta las pruebas una a una con el rayo del cursor.

Resultado:

```text
ERROR 1292 (22007): Incorrect date value: '2026-02-30' for column 'fecha_prest' at row 1
ERROR 1406 (22001): Data too long for column 'isbn' at row 1
ERROR 1062 (23000): Duplicate entry '978-84-0000-101-8-1' for key 'ejemplares.PRIMARY'
ERROR 1062 (23000): Duplicate entry 'rosa@example.org' for key 'lectores.correo'
ERROR 1364 (HY000): Field 'titulo' doesn't have a default value
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`biblioteca`.`prestamos`, CONSTRAINT `fk_prestamos_lectores` FOREIGN KEY (`carne`) REFERENCES `lectores` (`carne`) ON DELETE RESTRICT ON UPDATE CASCADE)
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`biblioteca`.`prestamos`, CONSTRAINT `fk_prestamos_lectores` FOREIGN KEY (`carne`) REFERENCES `lectores` (`carne`) ON DELETE RESTRICT ON UPDATE CASCADE)
ERROR 3819 (HY000): Check constraint 'chk_prestamos_fechas' is violated.
ERROR 3819 (HY000): Check constraint 'ejemplares_chk_1' is violated.
```

Nueve pruebas, nueve errores, y cada número coincide con el esperado. Si una prueba **no** da error, has encontrado un agujero en tu base: la fila mala ha entrado. Arregla el guion de la base, ejecútalo de nuevo y repite las pruebas.

Dos guiones, entonces: el que construye (`biblioteca.sql`) y el que demuestra que lo construido se defiende (`biblioteca-pruebas.sql`). En la actividad evaluativa entregarás los dos.

### Ejercicios del apartado

- **E26.** Añade a la tabla `valoraciones` de tu guion (ejercicio E22) la regla (a) del E14 de la UD3: la puntuación está entre 1 y 5. Ponle nombre. Demuestra con tres `INSERT` qué pasa con un 0, con un 6 y con un NULL. Si el NULL entra y no debería, arréglalo.
- **E27.** Clasifica cada regla: ¿tipo, clave primaria, `UNIQUE`, `NOT NULL`, clave ajena, `CHECK`, o ninguna de las de esta unidad? (a) Un lector no puede valorar dos veces el mismo libro. (b) El teléfono tiene nueve caracteres. (c) El estado de un ejemplar es uno de tres. (d) Un lector no puede tener más de cinco préstamos vivos. (e) Toda propuesta de compra tiene título. (f) La fecha de una valoración no es anterior al préstamo de ese libro a ese lector.
- **E28.** Amplía el guion de pruebas que empezaste en el ejercicio E18 con las tablas que has añadido en este tramo (`telefonos_lector`, `valoraciones`): al menos seis pruebas nuevas, cada una con la regla que ataca y el error que esperas. Ejecútalo y corrige lo que no coincida.
- **E29.** **Sin tocar la base `tiendadaw`**, escribe en un comentario los `CHECK` que le faltan al guion de la UD4: al menos uno para `productos.precio`, uno para `productos.stock` y uno para `lineas_pedido.cantidad`. Para cada uno, di qué fila absurda entra hoy.

---

<div style="page-break-before: always;"></div>

## Apartado 7. Cambiar lo ya creado: ALTER, DROP e índices

### Apartado 7.1. ALTER TABLE

Hasta ahora, cada cambio ha sido «edito el guion y lo ejecuto entero». Funciona porque los datos de la biblioteca caben en el propio guion. En una base en uso, con miles de filas que no están en ningún guion, borrar y rehacer no es una opción. Para cambiar una tabla **sin perder sus filas** está `ALTER TABLE`.

Trabaja en `pruebas.sql`. Añade a `libros` el año de publicación:

```sql
ALTER TABLE libros
    ADD COLUMN anio_publicacion INT NULL;

SELECT isbn, titulo, anio_publicacion
FROM libros;
```

`ALTER TABLE libros` dice qué tabla se cambia. `ADD COLUMN` añade una columna, que se define igual que en un `CREATE TABLE`: nombre, tipo y, si hace falta, `NULL` o `NOT NULL`.

Resultado:

```text
+-------------------+---------------------------+------------------+
| isbn              | titulo                    | anio_publicacion |
+-------------------+---------------------------+------------------+
| 978-84-0000-101-8 | Aves del río Arba         |             NULL |
| 978-84-0000-102-5 | Setas de las Cinco Villas |             NULL |
+-------------------+---------------------------+------------------+
```

Los dos libros siguen ahí, con la columna nueva a NULL. Tiene que admitir NULL: el gestor no puede inventarse el año de los libros que ya estaban.

Las operaciones de `ALTER TABLE` que usarás:

| Para | Se escribe |
|---|---|
| Añadir una columna | `ADD COLUMN nombre tipo …` |
| Cambiar la definición de una columna | `MODIFY nombre tipo …` |
| Quitar una columna | `DROP COLUMN nombre` |
| Añadir una restricción | `ADD CONSTRAINT nombre …` |
| Quitar una restricción | `DROP CONSTRAINT nombre` |

Añadir y quitar una restricción con nombre:

```sql
ALTER TABLE libros
    ADD CONSTRAINT chk_libros_anio CHECK (anio_publicacion > 0);

INSERT INTO libros (isbn, titulo, anio_publicacion)
VALUES ('978-84-0000-103-2', 'Recetario de la huerta del Arba', -5);

ALTER TABLE libros
    DROP CONSTRAINT chk_libros_anio;
```

Resultado:

```text
ERROR 3819 (HY000): Check constraint 'chk_libros_anio' is violated.
```

El `CHECK` añadido ha rechazado el año negativo. La tercera sentencia lo quita, y para quitarlo hace falta su nombre: otra razón para ponérselo.

**Los datos mandan.** Un `ALTER TABLE` falla si las filas que ya hay incumplen lo que pides. Intenta hacer obligatorio el correo:

```sql
ALTER TABLE lectores
    MODIFY correo VARCHAR(100) NOT NULL;
```

Resultado:

```text
ERROR 1138 (22004): Invalid use of NULL value
```

«Uso no válido del valor NULL». Jorge no tiene correo, así que la columna no puede pasar a obligatoria. Primero habría que darle uno, o renunciar al cambio.

!!! warning "MODIFY reescribe la columna entera"
    `MODIFY` no retoca: **sustituye** la definición. Lo que no repitas, se pierde.

Compruébalo. Alguien quiere alargar el nombre de los lectores a 80 caracteres y escribe solo eso:

```sql
ALTER TABLE lectores
    MODIFY nombre VARCHAR(80);

DESCRIBE lectores;
```

Resultado:

```text
+----------+--------------+------+-----+---------+-------+
| Field    | Type         | Null | Key | Default | Extra |
+----------+--------------+------+-----+---------+-------+
| carne    | int          | NO   | PRI | NULL    |       |
| nombre   | varchar(80)  | YES  |     | NULL    |       |
| telefono | char(9)      | YES  |     | NULL    |       |
| correo   | varchar(100) | YES  | UNI | NULL    |       |
+----------+--------------+------+-----+---------+-------+
```

El tipo ha cambiado, pero mira la columna `Null` de `nombre`: ahora dice `YES`. Era `NOT NULL` y ha dejado de serlo, porque el `MODIFY` no lo repetía. Lo correcto era `MODIFY nombre VARCHAR(80) NOT NULL`.


Ejecuta tu guion para deshacer todas estas pruebas.

**¿`ALTER` o rehacer el guion?** Mientras diseñas y los datos están en el guion, edita el guion: es más limpio. `ALTER TABLE` es para cuando hay datos que conservar. Y en ese caso, lleva también el cambio a tu guion. Si no, el guion y la base dejan de decir lo mismo, y el próximo que lo ejecute construirá una base distinta de la tuya.

### Apartado 7.2. DROP TABLE y el orden

`DROP TABLE` borra una tabla con todas sus filas. Como `DROP DATABASE`, no pregunta. Intenta borrar `lectores`:

```sql
DROP TABLE lectores;
```

Resultado:

```text
ERROR 3730 (HY000): Cannot drop table 'lectores' referenced by a foreign key constraint 'fk_prestamos_lectores' on table 'prestamos'.
```

«No se puede borrar la tabla `lectores`: la referencia una clave ajena». Mientras haya una hija apuntando, la madre no se puede quitar. Y el mensaje nombra **una** de las hijas; aquí hay dos.

Es la regla del apartado 5.1, al revés:

- **Para crear:** primero las madres, después las hijas.
- **Para borrar:** primero las hijas, después las madres.

Ahora puedes leer una línea del guion de TiendaDAW que pegaste sin entender:

```text
DROP TABLE IF EXISTS lineas_pedido, pedidos, productos, clientes, pedidos_hist;
```

Borra varias tablas de una vez, y el orden no es casual: `lineas_pedido`, que apunta a `pedidos` y a `productos`, va la primera; `clientes`, a la que apunta `pedidos`, va detrás de ella. Las hijas, antes.

Tu guion no necesita esa línea porque empieza con `DROP DATABASE IF EXISTS`, que se lo lleva todo sin mirar el orden.

### Apartado 7.3. Dos tablas que se apuntan entre sí

La regla «la madre, antes que la hija» tiene un caso que no se puede cumplir: cuando cada tabla es madre de la otra. La UD3 tenía `bibliotecas(`**cod_biblioteca**`, nombre, director → bibliotecarios)`. Supón que, además, de cada bibliotecario se guarda en qué biblioteca trabaja: `bibliotecarios(`**cod_bibliotecario**`, nombre, cod_biblioteca → bibliotecas)`. Las dos flechas forman un círculo: no hay ninguna que pueda crearse la primera con su clave ajena dentro.

La salida usa lo que acabas de aprender: se crea una de las dos **sin** su clave ajena, se crea la otra, y la clave ajena que faltaba se añade al final con `ALTER TABLE`. En `pruebas.sql`:

```sql
DROP DATABASE IF EXISTS pruebas_ud5;
CREATE DATABASE pruebas_ud5;
USE pruebas_ud5;

CREATE TABLE bibliotecarios (
    cod_bibliotecario INT PRIMARY KEY,
    nombre            VARCHAR(60) NOT NULL,
    cod_biblioteca    INT NULL
);

CREATE TABLE bibliotecas (
    cod_biblioteca INT PRIMARY KEY,
    nombre         VARCHAR(60) NOT NULL,
    director       INT NOT NULL,
    CONSTRAINT fk_bibliotecas_director
        FOREIGN KEY (director) REFERENCES bibliotecarios (cod_bibliotecario)
        ON DELETE RESTRICT
        ON UPDATE CASCADE
);

ALTER TABLE bibliotecarios
    ADD CONSTRAINT fk_bibliotecarios_bibliotecas
        FOREIGN KEY (cod_biblioteca) REFERENCES bibliotecas (cod_biblioteca)
        ON DELETE RESTRICT
        ON UPDATE CASCADE;

SELECT constraint_name, table_name, referenced_table_name
FROM information_schema.referential_constraints
WHERE constraint_schema = 'pruebas_ud5'
ORDER BY constraint_name;
```

Tres pasos: `bibliotecarios` nace con la columna `cod_biblioteca` pero sin restricción; `bibliotecas` ya puede apuntarle; y el `ALTER TABLE` cierra el círculo.

Resultado:

```text
+-------------------------------+----------------+-----------------------+
| CONSTRAINT_NAME               | TABLE_NAME     | REFERENCED_TABLE_NAME |
+-------------------------------+----------------+-----------------------+
| fk_bibliotecarios_bibliotecas | bibliotecarios | bibliotecas           |
| fk_bibliotecas_director       | bibliotecas    | bibliotecarios        |
+-------------------------------+----------------+-----------------------+
```

Las dos claves ajenas están. Fíjate en un detalle de diseño: `bibliotecarios.cod_biblioteca` admite NULL. Tiene que ser así en al menos una de las dos: si las dos columnas fueran obligatorias, no se podría meter ni la primera biblioteca (le faltaría director) ni el primer bibliotecario (le faltaría biblioteca).

Un caso más sencillo, y de la misma familia, es la tabla que se apunta **a sí misma**. La UD3 tenía `lectores(`**carne**`, nombre, avalista → lectores)`: el avalista de un lector es otro lector. No necesita `ALTER TABLE`: la clave ajena se escribe dentro del `CREATE TABLE` como cualquier otra, con `REFERENCES lectores (carne)`, y la columna admite NULL porque no todos tienen avalista.

Vuelve a la biblioteca antes de seguir:

```sql
USE biblioteca;
```

### Apartado 7.4. Los índices, en su sitio

La UD4 dejó una cuenta pendiente (apartado 10.3 de aquella unidad): «`CREATE INDEX` es formalmente DDL y lo situaremos en la UD5». Este es su sitio. Un índice no cambia qué datos caben en una tabla; cambia lo rápido que se encuentran. Forma parte de la definición de la base y, por tanto, de tu guion.

Ya sabes que tres cosas crean índice sin pedirlo: la clave primaria, cada `UNIQUE` y cada clave ajena. Los demás se crean a mano. Si la biblioteca busca a menudo préstamos por fecha:

```sql
CREATE INDEX idx_prestamos_fecha ON prestamos (fecha_prest);

SELECT table_name, index_name, column_name, non_unique
FROM information_schema.statistics
WHERE table_schema = 'biblioteca'
  AND table_name = 'prestamos'
ORDER BY index_name, seq_in_index;
```

La primera sentencia es la de la UD4: nombre del índice, tabla y, entre paréntesis, la columna.

Resultado:

```text
+------------+-------------------------+--------------+------------+
| TABLE_NAME | INDEX_NAME              | COLUMN_NAME  | NON_UNIQUE |
+------------+-------------------------+--------------+------------+
| prestamos  | fk_prestamos_ejemplares | isbn         |          1 |
| prestamos  | fk_prestamos_ejemplares | num_ejemplar |          1 |
| prestamos  | fk_prestamos_lectores   | carne        |          1 |
| prestamos  | idx_prestamos_fecha     | fecha_prest  |          1 |
| prestamos  | PRIMARY                 | num_prestamo |          0 |
+------------+-------------------------+--------------+------------+
```

Cuatro índices: el que acabas de crear, los dos de las claves ajenas y el de la clave primaria. El de `fk_prestamos_ejemplares` ocupa dos filas porque esa clave ajena tiene dos columnas.

Se borra con `DROP INDEX`, diciendo de qué tabla:

```sql
DROP INDEX idx_prestamos_fecha ON prestamos;
```

Cuándo crear uno ya lo sabes, y no ha cambiado: columnas por las que se busca, se filtra o se ordena a menudo, y comprobando con `EXPLAIN` que se usa (apartados 10.3 y 10.4 de la UD4). Lo nuevo de esta unidad es lo que **no** hay que hacer: crear a mano un índice sobre una columna que ya es clave primaria, `UNIQUE` o clave ajena. Ya lo tiene.

Este es el guion completo de la biblioteca al acabar el apartado. Compáralo con el tuyo (el tuyo tendrá además las tablas de los ejercicios):

```sql
SET NAMES utf8mb4;

DROP DATABASE IF EXISTS biblioteca;
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE lectores (
    carne    INT PRIMARY KEY,
    nombre   VARCHAR(60) NOT NULL,
    telefono CHAR(9) NULL,
    correo   VARCHAR(100) NULL UNIQUE
);

CREATE TABLE libros (
    isbn   CHAR(17) PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL
);

CREATE TABLE ejemplares (
    isbn         CHAR(17),
    num_ejemplar INT CHECK (num_ejemplar >= 1),
    estado       ENUM('bueno', 'regular', 'malo') NOT NULL DEFAULT 'bueno',
    PRIMARY KEY (isbn, num_ejemplar),
    CONSTRAINT fk_ejemplares_libros
        FOREIGN KEY (isbn) REFERENCES libros (isbn)
        ON DELETE CASCADE
        ON UPDATE RESTRICT
);

CREATE TABLE prestamos (
    num_prestamo INT PRIMARY KEY AUTO_INCREMENT,
    carne        INT NOT NULL,
    isbn         CHAR(17) NOT NULL,
    num_ejemplar INT NOT NULL,
    fecha_prest  DATE NOT NULL,
    fecha_dev    DATE NULL,
    CONSTRAINT fk_prestamos_lectores
        FOREIGN KEY (carne) REFERENCES lectores (carne)
        ON DELETE RESTRICT
        ON UPDATE CASCADE,
    CONSTRAINT fk_prestamos_ejemplares
        FOREIGN KEY (isbn, num_ejemplar) REFERENCES ejemplares (isbn, num_ejemplar)
        ON DELETE RESTRICT
        ON UPDATE RESTRICT,
    CONSTRAINT chk_prestamos_fechas
        CHECK (fecha_dev >= fecha_prest)
);

CREATE TABLE propuestas_compra (
    num_propuesta INT PRIMARY KEY AUTO_INCREMENT,
    titulo        VARCHAR(150) NOT NULL,
    carne         INT NULL,
    CONSTRAINT fk_propuestas_lectores
        FOREIGN KEY (carne) REFERENCES lectores (carne)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);

INSERT INTO lectores (carne, nombre, telefono, correo) VALUES
(101, 'Marta', '600111222', 'marta@example.org'),
(102, 'Rosa',  '976555444', 'rosa@example.org'),
(103, 'Jorge', '650777888', NULL);

INSERT INTO libros (isbn, titulo) VALUES
('978-84-0000-101-8', 'Aves del río Arba'),
('978-84-0000-102-5', 'Setas de las Cinco Villas');

INSERT INTO ejemplares (isbn, num_ejemplar, estado) VALUES
('978-84-0000-101-8', 1, 'bueno'),
('978-84-0000-101-8', 2, 'regular'),
('978-84-0000-102-5', 1, 'bueno');

INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest, fecha_dev) VALUES
(101, '978-84-0000-102-5', 1, '2026-10-01', '2026-10-05'),
(102, '978-84-0000-102-5', 1, '2026-10-06', '2026-10-19'),
(102, '978-84-0000-102-5', 1, '2026-10-20', NULL);

INSERT INTO propuestas_compra (titulo, carne) VALUES
('Árboles del Moncayo', 102),
('Historia del Canal de Tauste', 103),
('Recetario de la huerta del Arba', NULL);
```

**Comprobación.** Ejecútalo dos veces seguidas sin errores. Después ejecuta `biblioteca-pruebas.sql`: nueve errores, los nueve esperados.

### Ejercicios del apartado

- **E30.** En `pruebas_ud5`, sobre la tabla `estantes` con sus dos filas (ejercicio E19): añade con `ALTER TABLE` una columna `capacidad` y una restricción con nombre que impida capacidades de cero o menos. Comprueba con `DESCRIBE` y con un `INSERT` que rechace. Después escribe el `CREATE TABLE estantes` tal como quedaría en un guion.
- **E31.** En la misma tabla, mete un estante en la planta 0. Después intenta añadir la restricción «la planta es 1 o mayor». Explica el mensaje, di qué dos salidas tienes y aplica una.
- **E32.** Crea en `biblioteca` un índice sobre el título de los libros, compruébalo en el catálogo y bórralo. Después contesta sin ejecutar nada: ¿hace falta crear un índice sobre `prestamos.carne`? ¿Y sobre `lectores.correo`? ¿Por qué?

---

<div style="page-break-before: always;"></div>

## Apartado 8. Herramientas gráficas y asistentes

Hasta aquí lo has escrito todo a mano, y así tiene que seguir siendo. Pero Workbench trae además una parte que **dibuja** tu base y **escribe SQL** por ti, y conviene conocerla. Este apartado enseña tres cosas que hace y, sobre todo, a leer con desconfianza lo que escribe:

| Herramienta | De dónde parte | Qué te da |
|---|---|---|
| **Ingeniería inversa** | De una base que ya existe en el servidor | Un diagrama con sus tablas y sus relaciones |
| **Ingeniería directa** | De un diagrama | Un guion SQL que crearía esa base |
| **Editor de tablas** | De una tabla del diagrama | Un formulario con casillas en vez de un `CREATE TABLE` |

!!! info "De dónde salen las capturas y el guion de este apartado"
    Las capturas y el guion generado están tomados en un equipo del aula de 1.º, con la base `tiendadaw` de la UD4. Tú harás lo mismo con `biblioteca`: las pantallas son las mismas y cambian las tablas.

### Apartado 8.1. Ingeniería inversa: de la base al diagrama

En la UD3 dibujabas el diagrama y después escribías el esquema. La **ingeniería inversa** recorre el camino al revés: lee del servidor una base que ya existe y la dibuja.

1. Ejecuta tu `biblioteca.sql`, para que la base esté como dice el guion.
2. En el menú **Database**, elige **Reverse Engineer**. Se abre el asistente **Reverse Engineer Database**.
3. La primera pantalla, **Connection Options**, pregunta a qué servidor conectarse. En la captura están los del servidor del equipo: `127.0.0.1`, puerto `3306` y usuario `root`. Si en tu pantalla no vienen puestos, elige tu conexión en **Stored Connection**. No escribas la contraseña ahí: como dice el texto de la derecha, te la pedirá después. Pulsa **Next**.
4. La columna de la izquierda enseña los pasos que quedan: **Connect to DBMS**, **Select Schemas**, **Retrieve Objects**, **Select Objects**, **Reverse Engineer** y **Results**. En **Select Schemas** marca **solo** `biblioteca`. En los demás no cambies nada: lee lo que dice cada pantalla y avanza hasta el final.

![Captura del asistente Reverse Engineer Database de MySQL Workbench en su primera pantalla. A la izquierda, la lista de pasos: Connection Options, resaltado, y debajo Connect to DBMS, Select Schemas, Retrieve Objects, Select Objects, Reverse Engineer y Results. A la derecha, el título Set Parameters for Connecting to a DBMS y los campos Stored Connection, vacío; Connection Method, con Standard (TCP/IP); Hostname, con 127.0.0.1; Port, con 3306; Username, con root; y Password, con los botones Store in Vault y Clear y el texto de ayuda The user's password. Will be requested later if it's not set. Abajo, los botones Back, Next y Cancel.](img/ud5-cap1-asistente-ingenieria-inversa.png)

*Captura 1 de la UD5. Primera pantalla del asistente de ingeniería inversa, en un equipo del aula. La lista de la izquierda son los pasos que vas a recorrer.*

Al terminar tienes un **modelo**: una pestaña nueva de Workbench con un diagrama dentro. Este es el que salió de `tiendadaw`:

![Captura de un diagrama de MySQL Workbench con cuatro cajas, una por tabla de la base tiendadaw. La caja clientes tiene las líneas id INT con una llave amarilla, nombre VARCHAR cortado, email VARCHAR(150), provincia VARCHAR cortado con un rombo vacío y alta DATE; las demás columnas llevan un rombo azul relleno. La caja lineas_pedido, con el nombre cortado, tiene pedido_id INT y producto_id INT con llave roja y cantidad INT con rombo azul. La caja pedidos, con el nombre cortado, tiene id INT con llave amarilla, cliente_id INT con rombo rojo y fecha DATE con rombo azul. La caja productos tiene id INT con llave amarilla y nombre, categoria, precio DECIMAL(8,2) y stock INT con rombo azul. Cada caja termina en una banda gris titulada Indexes. Una línea continua une lineas_pedido con pedidos y otra continua la une con productos; una línea discontinua sale de pedidos, pasa por detrás de la caja productos y sube hasta clientes. Las líneas acaban en tres patas en el lado de lineas_pedido y de pedidos, y en dos rayas en el otro extremo.](img/ud5-cap2-diagrama-tiendadaw.png)

*Captura 2 de la UD5. El diagrama que la ingeniería inversa obtuvo de `tiendadaw` en un equipo del aula, tal como lo colocó la herramienta.*

### Apartado 8.2. Leer el diagrama

Es un **diagrama lógico**, como el de la figura 6 de la UD3: una caja por tabla, con todas sus columnas, y una línea por cada clave ajena. La diferencia es que este no lo ha dibujado nadie: sale de la base.

Delante de cada columna hay un icono. Compara la captura con el guion de TiendaDAW y verás la regla:

| Icono | En la captura lo llevan | Qué tienen en común |
|---|---|---|
| Llave amarilla | `id` en `clientes`, `pedidos` y `productos` | Son la clave primaria |
| Llave roja | `pedido_id` y `producto_id` en `lineas_pedido` | Son clave primaria y, a la vez, clave ajena |
| Rombo rojo | `cliente_id` en `pedidos` | Es clave ajena y no es clave primaria |
| Rombo azul relleno | `nombre`, `email`, `alta`, `precio`… | Columnas corrientes con `NOT NULL` |
| Rombo vacío | `provincia` | La única columna que admite NULL |

Las líneas también dicen algo. Acaban en **pata de gallo** en la tabla que tiene la clave ajena y en dos rayas en la tabla a la que apunta: es la notación de pata de gallo de la UD2, con su «muchos» y su «uno». Y las hay de dos trazos:

- **Continua**, las dos que salen de `lineas_pedido`: su clave ajena forma parte de su clave primaria. Es el mismo trazo con el que la UD3 dibujaba la entidad débil.
- **Discontinua**, la de `pedidos` a `clientes`: la clave ajena es una columna más.

Ahora, lo que el dibujo **no** dice. Míralo con el guion de TiendaDAW al lado:

- `email` es `UNIQUE`, y en la caja lleva el mismo rombo que `nombre`.
- `stock` tiene `DEFAULT 0`, y no se ve.
- Los nombres largos salen cortados: `nombre VARCHAR(10…`.
- La colocación es automática y no siempre ayuda. La línea discontinua de `pedidos` pasa **por detrás** de la caja `productos` antes de subir a `clientes`: a primera vista parece que `pedidos` se relaciona con `productos`, y no es así.

!!! warning "Un diagrama enseña la forma, no las reglas"
    Tablas, columnas, tipos, claves y relaciones: eso es lo que hay en las cajas y en las líneas. Para saber qué pasa al borrar o qué valores rechaza una columna, hay que ir al guion o al catálogo.

### Apartado 8.3. Exportar el diagrama

Con el diagrama delante, abre **File → Export**. La opción que buscas es **Export as PNG...**: guarda el dibujo como una imagen.

![Captura del menú File de MySQL Workbench con el submenú Export desplegado. Sus cinco opciones son Forward Engineer SQL CREATE Script, con el atajo Ctrl+Mayús.+G; Export as PNG; Export as SVG; Export as Single Page PDF; y Export as Single Page PostScript File.](img/ud5-cap3-menu-exportar.png)

*Captura 3 de la UD5. El submenú Export. La primera opción es la del apartado 8.4; la segunda, la que guarda el diagrama como imagen.*

Guárdalo con un nombre que diga qué es, por ejemplo `diagrama-biblioteca.png`, en la carpeta de tu repositorio. Un PNG se abre en cualquier equipo y se ve en GitHub sin instalar nada: por eso es el formato que se pide.

### Apartado 8.4. Ingeniería directa: del diagrama al SQL

La primera opción de ese mismo submenú, **Forward Engineer SQL CREATE Script...**, hace el camino contrario: escribe el guion que crearía lo que hay en el modelo. Abre otro asistente. No marques ninguna de sus opciones y avanza: la última pantalla, **Review Generated Script**, enseña el guion.

Este es el que salió en el aula. El modelo tenía las cuatro tablas de `tiendadaw` y una tabla de prueba, `table1`, creada con el editor del apartado 8.5. Va copiado tal cual; solo se han quitado los comentarios de separación y dos tablas que repiten el patrón, y la línea entre paréntesis es de estos apuntes:

```sql
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

CREATE SCHEMA IF NOT EXISTS `mydb` DEFAULT CHARACTER SET utf8 ;
CREATE SCHEMA IF NOT EXISTS `tiendadaw` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci ;
USE `mydb` ;

CREATE TABLE IF NOT EXISTS `mydb`.`table1` (
  `prueba` INT NOT NULL,
  PRIMARY KEY (`prueba`))
ENGINE = InnoDB;

USE `tiendadaw` ;

CREATE TABLE IF NOT EXISTS `tiendadaw`.`clientes` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `nombre` VARCHAR(100) NOT NULL,
  `email` VARCHAR(150) NOT NULL,
  `provincia` VARCHAR(50) NULL DEFAULT NULL,
  `alta` DATE NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE INDEX `email` (`email` ASC) VISIBLE)
ENGINE = InnoDB
AUTO_INCREMENT = 6
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;

CREATE TABLE IF NOT EXISTS `tiendadaw`.`pedidos` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `cliente_id` INT NOT NULL,
  `fecha` DATE NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `cliente_id` (`cliente_id` ASC) VISIBLE,
  CONSTRAINT `pedidos_ibfk_1`
    FOREIGN KEY (`cliente_id`)
    REFERENCES `tiendadaw`.`clientes` (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 5
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;

-- (aquí van productos y lineas_pedido, con el mismo patrón)

SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```

Es SQL válido y se parece poco al tuyo. Léelo despacio, porque cada diferencia enseña algo:

**Crea una base que nadie ha pedido.** `mydb` es una base de relleno que el modelo de Workbench traía puesta. La tabla de prueba cayó dentro porque nadie dijo otra cosa. Y la crea con `CHARACTER SET utf8`, a secas. Para MySQL, `utf8` es hoy otro nombre de `utf8mb3`, un juego de caracteres antiguo: el servidor lo acepta, pero contesta con un aviso.

```text
Warning (Code 3719): 'utf8' is currently an alias for the character set UTF8MB3, but will be an alias for UTF8MB4 in a future release. Please consider using UTF8MB4 in order to be unambiguous.
```

Tus bases son `utf8mb4` (apartado 1.4). Aquí la herramienta escribe por ti algo que tú no habrías escrito.

**Usa `IF NOT EXISTS` en todo.** `CREATE SCHEMA IF NOT EXISTS` y `CREATE TABLE IF NOT EXISTS` no fallan nunca: si la base o la tabla ya están, dejan una nota y pasan de largo. Eso permite ejecutar el guion dos veces, pero **no** cumple la regla del apartado 1.3, que pedía dejar *siempre el mismo resultado*. Comprobado en un servidor de pruebas: a `productos` se le quitó la columna `stock` y se volvió a ejecutar el guion generado. Contestó esto, entre otras notas, y la tabla siguió sin su columna:

```text
Note (Code 1050): Table 'productos' already exists
```

Tu `biblioteca.sql` empieza borrando la base y la rehace entera. Ese sí deja siempre lo mismo.

**Lleva `AUTO_INCREMENT = 6`.** No es diseño: es el **estado del contador** de la tabla `clientes` en el momento de leerla, que tenía cinco filas. El guion no lleva ningún `INSERT`, así que en un servidor nuevo crea la tabla vacía… con el contador en 6. Comprobado: el primer cliente que se inserta recibe el `id` 6.

**No escribe ninguna política.** Las tres claves ajenas (arriba ves la de `pedidos`; las otras dos están en `lineas_pedido`) salen sin `ON DELETE` y sin `ON UPDATE`. La herramienta no se ha dejado nada: el guion de TiendaDAW no las tenía (ejercicio E25), y ha copiado lo que había. Tampoco ha decidido nada por ti. Un asistente **reproduce** un diseño, con sus huecos; no lo mejora.

**Los nombres son los del servidor.** `pedidos_ibfk_1` no lo eligió nadie: es el nombre que el gestor le puso a una clave ajena declarada sin `CONSTRAINT`. Con el estándar del módulo se llamaría `fk_pedidos_clientes`.

**Y sobra ruido.** Comillas invertidas en todos los nombres, la base delante de cada tabla, `ASC`, `VISIBLE`, `ENGINE`, y tres `SET` al principio que apagan comprobaciones mientras dura el guion (entre ellas, la de las claves ajenas) y otros tres al final que las vuelven a encender. Nada de eso es un error. Pero para entenderlo hay que saber ya lo que tú sabes.

!!! warning "Este guion se lee, no se ejecuta"
    No ejecutes en tu servidor un guion generado sin haberlo leído entero. Este, por ejemplo, te dejaría una base `mydb` que no quieres.

### Apartado 8.5. El editor de tablas

En la barra del diagrama hay un botón con el aviso **Place a New Table**, que también se activa con la tecla **T**. Con él pulsado, un clic sobre el diagrama coloca una caja nueva, `table1`. Un doble clic sobre la caja abre su editor:

![Captura del editor de tablas de MySQL Workbench, en una pestaña titulada table1 - Table. Arriba, el campo Table Name, con table1, y a su derecha Schema: mydb. Debajo, una rejilla con las columnas Column Name, Datatype, las casillas PK, NN, UQ, B, UN, ZF, AI y G, y Default/Expression. Tiene dos filas: prueba, de tipo INT, con las casillas PK y NN marcadas y una llave amarilla delante; y table1col, de tipo VARCHAR(45), sin ninguna casilla marcada. Más abajo, los campos Column Name, Charset/Collation, Comments, Data Type y Expression, vacíos. Al pie, las pestañas Columns, Indexes, Foreign Keys, Triggers, Partitioning, Options, Inserts y Privileges.](img/ud5-cap4-editor-de-tabla.png)

*Captura 4 de la UD5. El editor de la tabla de prueba, en un equipo del aula. Cada fila de la rejilla es una columna de la tabla; cada casilla, una palabra del `CREATE TABLE`.*

Cada fila de la rejilla es una columna, con su nombre y su tipo. Las casillas son palabras que ya conoces:

| Casilla | Equivale a | Dónde lo viste |
|---|---|---|
| **PK** | `PRIMARY KEY` | Apartado 3.1 |
| **NN** | `NOT NULL` | Apartado 3.5 |
| **UQ** | `UNIQUE` | Apartado 3.4 |
| **AI** | `AUTO_INCREMENT` | Apartado 3.3 |
| **B**, **UN**, **ZF** y **G** | Opciones que no se usan en este curso | — |

Las claves ajenas tienen su pestaña, **Foreign Keys**. Fíjate en tres cosas de la captura:

- **Schema: `mydb`.** La tabla nueva no ha caído en `tiendadaw`, sino en la base de relleno del modelo. Es la que después apareció en el guion.
- **La segunda fila no la escribió nadie.** `table1col`, `VARCHAR(45)`, es lo que la herramienta propone para la columna siguiente. En el guion generado no está: `table1` solo tiene `prueba`.
- **No hay casilla ni pestaña para `CHECK`.** Repasa la lista de pestañas del pie.

Y este es el SQL que salió de ese formulario, que ya has leído arriba:

```sql
CREATE TABLE IF NOT EXISTS `mydb`.`table1` (
  `prueba` INT NOT NULL,
  PRIMARY KEY (`prueba`))
ENGINE = InnoDB;
```

Compáralo con cómo lo habrías escrito tú: `CREATE TABLE table1 (prueba INT PRIMARY KEY);`. Dice lo mismo.

### Apartado 8.6. Cuándo usar cada cosa

| Para… | Sirve | Porque |
|---|---|---|
| Entender una base que no has hecho tú | La ingeniería inversa | En un minuto ves las tablas y cómo se relacionan |
| Documentar la tuya | La ingeniería inversa y el PNG | El dibujo sale de la base: no puede estar desfasado |
| Esbozar una tabla | El editor | Es rápido y no hay que recordar la sintaxis |
| **Entregar** una base | **Tu guion, escrito a mano** | Lleva tus nombres, tus políticas y tus `CHECK`, y deja siempre el mismo resultado |

La herramienta ahorra tiempo a quien ya sabe leer lo que escribe. Por eso este apartado va el octavo y no el primero.

### Ejercicios del apartado

- **E33.** Vas a obtener el diagrama de `biblioteca`. **Antes**, con la tabla de iconos del apartado 8.2 y tu guion delante, predice en un comentario de `pruebas.sql`: qué icono llevará cada columna de `ejemplares` y de `prestamos`, y cuáles de las claves ajenas de la base se dibujarán con línea continua. Después haz la ingeniería inversa, exporta el diagrama como `diagrama-biblioteca.png` y compara. Apunta en qué acertaste y cómo dibuja tu Workbench la columna `carne` de `propuestas_compra`, que es un caso que no sale en la captura de TiendaDAW.
- **E34.** Lee el guion generado del apartado 8.4 y contesta en un comentario: (a) qué bases crea y cuál no ha pedido nadie; (b) qué pasaría al ejecutarlo en tu servidor, donde `tiendadaw` ya existe; (c) de dónde sale el 5 de `AUTO_INCREMENT = 5` y qué `id` recibiría el primer pedido en un servidor nuevo; (d) cómo se llama la clave ajena de `pedidos`, quién le puso ese nombre y qué política tiene. Después, genera el guion del modelo de `biblioteca` del ejercicio E33, **sin ejecutarlo**, y busca en él `CHECK`, `ON DELETE` y `fk_`: apunta cuántas veces sale cada uno y cuántas sale en tu `biblioteca.sql`.
- **E35.** En el modelo de `biblioteca`, coloca una tabla nueva y defínela con el editor para que sea la tabla `estantes` del ejercicio E12: sus dos columnas, su clave primaria y la planta obligatoria. Apunta en qué *schema* dice el editor que está. Genera de nuevo el guion, localiza su `CREATE TABLE` y señala tres diferencias con el que escribiste a mano. Para terminar: ¿en qué parte del editor escribirías la restricción del ejercicio E30?

---

<div style="page-break-before: always;"></div>

## Apartado 9. Vistas

### Apartado 9.1. Una consulta con nombre

En el mostrador de la biblioteca hay una pregunta que se hace veinte veces al día: ¿qué libros están fuera y quién los tiene? Contestarla pide enlazar tres tablas, como en el apartado 7 de la UD4:

```sql
SELECT p.num_prestamo, l.nombre AS lector, li.titulo, p.fecha_prest
FROM prestamos p
INNER JOIN lectores l ON l.carne = p.carne
INNER JOIN libros li  ON li.isbn = p.isbn
WHERE p.fecha_dev IS NULL
ORDER BY p.num_prestamo;
```

Resultado:

```text
+--------------+--------+---------------------------+-------------+
| num_prestamo | lector | titulo                    | fecha_prest |
+--------------+--------+---------------------------+-------------+
|            3 | Rosa   | Setas de las Cinco Villas | 2026-10-20  |
+--------------+--------+---------------------------+-------------+
```

Funciona, pero nadie quiere teclear eso veinte veces, ni que cada persona lo teclee a su manera. Una **vista** es una consulta guardada en la base de datos con un nombre. Una vez creada, se consulta **como si fuera una tabla**.

Se crea con `CREATE VIEW`, el nombre, la palabra `AS` y la consulta. Añádela a tu guion, detrás de la última tabla y antes de los `INSERT`:

```sql
CREATE VIEW v_prestamos_vivos AS
SELECT p.num_prestamo, l.nombre AS lector, li.titulo, p.fecha_prest
FROM prestamos p
INNER JOIN lectores l ON l.carne = p.carne
INNER JOIN libros li  ON li.isbn = p.isbn
WHERE p.fecha_dev IS NULL;
```

- `CREATE VIEW v_prestamos_vivos AS` es lo único nuevo. El prefijo `v_` es una costumbre de esta unidad: así se ve de lejos que no es una tabla.
- Lo demás es la consulta de arriba, sin el `ORDER BY`: el orden lo pone quien consulta la vista.
- Los alias de columna (`AS lector`) pasan a ser los **nombres de las columnas** de la vista.

Ejecuta el guion entero. Ahora la pregunta del mostrador es esta:

```sql
SELECT num_prestamo, lector, titulo, fecha_prest
FROM v_prestamos_vivos
ORDER BY num_prestamo;
```

Resultado:

```text
+--------------+--------+---------------------------+-------------+
| num_prestamo | lector | titulo                    | fecha_prest |
+--------------+--------+---------------------------+-------------+
|            3 | Rosa   | Setas de las Cinco Villas | 2026-10-20  |
+--------------+--------+---------------------------+-------------+
```

El mismo resultado, sin un solo `JOIN` a la vista. Para qué sirve una vista, en dos líneas: **simplifica** (la consulta difícil se escribe una vez, bien) y **protege** (apartado 9.3).

### Apartado 9.2. Una vista no guarda datos

Es el malentendido de este apartado, así que compruébalo. Presta un libro más: Jorge (103) se lleva el ejemplar 1 de *Aves del río Arba*. Y vuelve a consultar la vista, sin tocarla:

```sql
INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (103, '978-84-0000-101-8', 1, '2026-10-21');

SELECT num_prestamo, lector, titulo, fecha_prest
FROM v_prestamos_vivos
ORDER BY num_prestamo;
```

Resultado:

```text
+--------------+--------+---------------------------+-------------+
| num_prestamo | lector | titulo                    | fecha_prest |
+--------------+--------+---------------------------+-------------+
|            3 | Rosa   | Setas de las Cinco Villas | 2026-10-20  |
|            4 | Jorge  | Aves del río Arba         | 2026-10-21  |
+--------------+--------+---------------------------+-------------+
```

El préstamo nuevo ya está en la vista. Nadie la ha actualizado: no hay nada que actualizar. La vista **no guarda filas**; guarda la consulta, y la ejecuta cada vez que alguien la usa. Por eso siempre enseña los datos de ahora.

Lo mismo al revés. Rosa devuelve su libro, el préstamo 3:

```sql
UPDATE prestamos
SET fecha_dev = '2026-10-27'
WHERE num_prestamo = 3;

SELECT num_prestamo, lector, titulo, fecha_prest
FROM v_prestamos_vivos
ORDER BY num_prestamo;
```

Resultado:

```text
+--------------+--------+-------------------+-------------+
| num_prestamo | lector | titulo            | fecha_prest |
+--------------+--------+-------------------+-------------+
|            4 | Jorge  | Aves del río Arba | 2026-10-21  |
+--------------+--------+-------------------+-------------+
```

El préstamo 3 ha salido de la vista en cuanto ha dejado de cumplir su `WHERE`.

El catálogo sabe distinguir una tabla de una vista:

```sql
SELECT table_name, table_type
FROM information_schema.tables
WHERE table_schema = 'biblioteca'
ORDER BY table_type, table_name;
```

Resultado:

```text
+-------------------+------------+
| TABLE_NAME        | TABLE_TYPE |
+-------------------+------------+
| ejemplares        | BASE TABLE |
| lectores          | BASE TABLE |
| libros            | BASE TABLE |
| prestamos         | BASE TABLE |
| propuestas_compra | BASE TABLE |
| v_prestamos_vivos | VIEW       |
+-------------------+------------+
```

`BASE TABLE` es una tabla de verdad, con sus filas en el disco. `VIEW` es una vista. Cuidado con `SHOW TABLES`: lista las dos cosas mezcladas, sin decir cuál es cuál.


Ejecuta tu guion para deshacer el préstamo de Jorge y la devolución de Rosa.

### Apartado 9.3. Una vista para enseñar solo una parte

La tabla `lectores` tiene teléfonos y correos. Son datos personales, y la UD1 dejó un principio para ellos: cada persona ve **lo mínimo** que necesita para su trabajo. Quien coloca libros en las estanterías necesita saber que el carné 102 es de Rosa; no necesita su teléfono.

Una vista puede enseñar solo unas columnas. Añade a tu guion, detrás de la otra vista:

```sql
CREATE VIEW v_prestamos_vivos AS
SELECT p.num_prestamo, l.nombre AS lector, li.titulo, p.fecha_prest
FROM prestamos p
INNER JOIN lectores l ON l.carne = p.carne
INNER JOIN libros li  ON li.isbn = p.isbn
WHERE p.fecha_dev IS NULL;

CREATE VIEW v_lectores_sala AS
SELECT carne, nombre
FROM lectores;
```

Ejecuta el guion y consulta la segunda:

```sql
SELECT carne, nombre
FROM v_lectores_sala
ORDER BY carne;
```

Resultado:

```text
+-------+--------+
| carne | nombre |
+-------+--------+
|   101 | Marta  |
|   102 | Rosa   |
|   103 | Jorge  |
+-------+--------+
```

Dentro de la vista no existen ni el teléfono ni el correo. Si pides una columna que la vista no tiene, es como pedírsela a una tabla que no la tiene:

```sql
SELECT carne, nombre, telefono
FROM v_lectores_sala;
```

Resultado:

```text
ERROR 1054 (42S22): Unknown column 'telefono' in 'field list'
```

«Columna `telefono` desconocida». De momento esto protege poco, porque tú entras como `root` y puedes consultar `lectores` directamente. La protección llega en el apartado 10: se le da permiso a una persona **sobre la vista y no sobre la tabla**.

### Apartado 9.4. Cambiar y borrar una vista

En tu guion no hace falta nada especial: empieza borrando la base, y las vistas se van con ella. Fuera del guion hay dos sentencias:

| Para | Se escribe |
|---|---|
| Cambiar la consulta de una vista que ya existe | `CREATE OR REPLACE VIEW nombre AS …` |
| Borrar una vista | `DROP VIEW nombre;` |

`CREATE OR REPLACE` quiere decir «créala o, si ya existe, sustitúyela». Sin el `OR REPLACE`, crear una vista que ya está da el mismo error que con una tabla:

```sql
CREATE VIEW v_lectores_sala AS
SELECT carne
FROM lectores;
```

Resultado:

```text
ERROR 1050 (42S01): Table 'v_lectores_sala' already exists
```

Fíjate en que dice `Table`: para este error, una vista ocupa el mismo sitio que una tabla. Por eso una vista y una tabla de la misma base no pueden llamarse igual.

Borrar una vista **no borra ningún dato**: los datos están en las tablas.

```sql
DROP VIEW v_lectores_sala;

SELECT COUNT(*) AS lectores
FROM lectores;
```

Resultado:

```text
+----------+
| lectores |
+----------+
|        3 |
+----------+
```

Los tres lectores siguen ahí. Al revés no es igual de inocente. Ejecuta tu guion para recuperar la vista y, después, quítale a `lectores` una columna que la vista usa:


```sql
ALTER TABLE lectores
    DROP COLUMN nombre;

SELECT carne, nombre
FROM v_lectores_sala;
```

Resultado:

```text
ERROR 1356 (HY000): View 'biblioteca.v_lectores_sala' references invalid table(s) or column(s) or function(s) or definer/invoker of view lack rights to use them
```

«La vista referencia tablas o columnas que no son válidas». La vista sigue existiendo, pero está rota: guarda una consulta que ya no se puede ejecutar. Quien cambia una tabla tiene que mirar antes qué vistas dependen de ella.


Ejecuta tu guion para dejarlo todo como estaba.

### Ejercicios del apartado

- **E36.** Añade a tu guion una vista `v_ejemplares` que enseñe, de cada ejemplar, el título de su libro, el número de ejemplar y su estado. Consúltala ordenada por título y número.
- **E37.** Demuestra con tus propias filas que `v_ejemplares` no es una copia: cambia el estado de un ejemplar en la tabla, con `UPDATE`, y enseña la vista antes y después. Deshaz el cambio ejecutando el guion. En el `WHERE` pon la clave primaria completa, `isbn` y `num_ejemplar`: si filtras solo por el número, Workbench contesta con el error 1175 y no cambia nada.
- **E38.** La biblioteca quiere publicar en su web la lista de propuestas de compra, **sin** decir quién hizo cada una. Escribe la vista. Después explica en dos líneas qué principio de la UD1 se está aplicando y por qué una vista lo cumple mejor que «acordarse de no enseñar esa columna».
- **E39.** Escribe una vista `v_prestamos_por_lector` con una fila por lector: carné, nombre y número de préstamos que ha hecho. Jorge, que no tiene ninguno, debe salir con un 0. Pista: es una consulta de resumen con composición externa, como las de la UD4. Compruébala contra los datos del guion.

---

<div style="page-break-before: always;"></div>

## Apartado 10. Usuarios y privilegios

### Apartado 10.1. Por qué no todo el mundo entra como root

Desde la UD4 entras en tu servidor como `root`. `root` es el administrador: puede hacerlo todo, también `DROP DATABASE`. En tu equipo no importa, porque la base es tuya y tu guion la rehace. En la biblioteca de verdad, la persona del mostrador no debería poder borrar la tabla de lectores ni por error.

La solución es que cada persona, o cada programa, entre con **su propio usuario**, y que cada usuario pueda hacer **solo lo que necesita**. Las sentencias que lo consiguen forman el DCL, el lenguaje de control de datos del apartado 1.1.

Un detalle antes de empezar: los usuarios no viven dentro de una base de datos. Son **del servidor**. Eso tiene una consecuencia para tu guion, y la verás en el apartado 10.4.

Trabaja en `pruebas.sql`, como `root`. Crea el usuario del mostrador:

```sql
CREATE USER 'mostrador'@'localhost' IDENTIFIED BY 'Mostrador-2027';
```

- `CREATE USER` crea un usuario.
- `'mostrador'@'localhost'` es su nombre completo, y tiene dos partes unidas por una arroba: **quién** es (`mostrador`) y **desde dónde** puede entrar (`localhost`, que significa «desde este mismo equipo»). Cada parte va entre comillas simples.
- `IDENTIFIED BY '…'` le pone la contraseña. La de aquí es de ejemplo: elige otra para el tuyo y apúntala.

¿Qué puede hacer un usuario recién creado? Pregúntalo:

```sql
SHOW GRANTS FOR 'mostrador'@'localhost';
```

`SHOW GRANTS FOR` enseña los permisos de un usuario, escritos como las sentencias que se los darían.

Resultado:

```text
+-----------------------------------------------+
| Grants for mostrador@localhost                |
+-----------------------------------------------+
| GRANT USAGE ON *.* TO `mostrador`@`localhost` |
+-----------------------------------------------+
```

Una sola línea, y dice `USAGE`. `USAGE` es el permiso de **entrar**, y nada más. `ON *.*` se lee «en todas las bases, en todas las tablas»: el primer asterisco es la base y el segundo, la tabla.

Compruébalo entrando como él.

Para entrar como él hace falta **otra conexión**. En la pantalla inicial de Workbench, pulsa el **[+]** que hay junto a **MySQL Connections**, igual que en el apartado 4 de la [guía de instalación](../recursos/instalacion-mysql-workbench.md). Se abre el cuadro **Setup New Connection**. Cambia dos cosas y deja lo demás como viene:

- En **Connection Name**, escribe `mostrador`.
- En **Username**, borra `root` y escribe `mostrador`.

![Captura del cuadro Setup New Connection de MySQL Workbench. Arriba, el campo Connection Name, vacío, y Connection Method, con Standard (TCP/IP). Debajo, las pestañas Parameters, SSL y Advanced. En Parameters: Hostname, con 127.0.0.1; Port, con 3306; Username, con root; Password, con los botones Store in Vault y Clear; y Default Schema, vacío. Al pie, los botones Configure Server Management, Test Connection, Cancel y OK.](img/ud5-cap5-conexion-nueva.png)

*Captura 5 de la UD5. El cuadro de conexión nueva, en un equipo del aula. Donde viene `root` es donde se escribe el usuario.*

Pulsa **OK** y abre la conexión nueva desde la pantalla inicial. Workbench te pide la contraseña: es la que le acabas de poner a `mostrador`. En los equipos del aula la pide y no ofrece guardarla, así que tenla a mano. Las sentencias que siguen se ejecutan **en la pestaña de esa conexión**.

```sql
SELECT CURRENT_USER();

SHOW DATABASES;
```

`SELECT CURRENT_USER()` pregunta con qué usuario estás conectado. Úsala siempre que dudes en qué pestaña estás.

Resultado:

```text
+---------------------+
| CURRENT_USER()      |
+---------------------+
| mostrador@localhost |
+---------------------+
+--------------------+
| Database           |
+--------------------+
| information_schema |
| performance_schema |
+--------------------+
```

Para `mostrador`, la base `biblioteca` **no existe**: ni siquiera la ve en la lista. Si intenta entrar:

```sql
USE biblioteca;
```

Resultado:

```text
ERROR 1044 (42000): Access denied for user 'mostrador'@'localhost' to database 'biblioteca'
```

«Acceso denegado para el usuario `mostrador` a la base `biblioteca`». Un usuario nuevo no puede nada hasta que alguien se lo concede.

### Apartado 10.2. Conceder: GRANT

Un **privilegio** es el permiso para hacer una cosa concreta sobre un objeto concreto. Se concede con `GRANT`, que tiene tres partes: **qué** se puede hacer, **sobre qué** y **a quién**.

El mostrador necesita ver los préstamos vivos y saber de quién es cada carné. Para las dos cosas hay una vista. Vuelve a la pestaña de `root`:

```sql
GRANT SELECT ON biblioteca.v_prestamos_vivos TO 'mostrador'@'localhost';
GRANT SELECT ON biblioteca.v_lectores_sala   TO 'mostrador'@'localhost';

SHOW GRANTS FOR 'mostrador'@'localhost';
```

- `GRANT SELECT` es el qué: consultar.
- `ON biblioteca.v_prestamos_vivos` es el sobre qué: esa vista de esa base.
- `TO 'mostrador'@'localhost'` es el a quién.

Resultado:

```text
+-----------------------------------------------------------------------------+
| Grants for mostrador@localhost                                              |
+-----------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `mostrador`@`localhost`                               |
| GRANT SELECT ON `biblioteca`.`v_lectores_sala` TO `mostrador`@`localhost`   |
| GRANT SELECT ON `biblioteca`.`v_prestamos_vivos` TO `mostrador`@`localhost` |
+-----------------------------------------------------------------------------+
```

Tres líneas: la de entrar y una por cada privilegio. Ahora, en la pestaña de `mostrador`:

```sql
USE biblioteca;

SELECT num_prestamo, lector, titulo, fecha_prest
FROM v_prestamos_vivos;

SELECT carne, nombre, telefono
FROM lectores;

DELETE FROM v_lectores_sala
WHERE carne = 103;
```

Resultado:

```text
+--------------+--------+---------------------------+-------------+
| num_prestamo | lector | titulo                    | fecha_prest |
+--------------+--------+---------------------------+-------------+
|            3 | Rosa   | Setas de las Cinco Villas | 2026-10-20  |
+--------------+--------+---------------------------+-------------+
ERROR 1142 (42000): SELECT command denied to user 'mostrador'@'localhost' for table 'lectores'
ERROR 1142 (42000): DELETE command denied to user 'mostrador'@'localhost' for table 'v_lectores_sala'
```

Tres sentencias, tres respuestas distintas:

- La vista de préstamos vivos responde: tiene permiso.
- La tabla `lectores`, no: «orden SELECT denegada al usuario `mostrador` para la tabla `lectores`». Es el error **1142**, el de «no tienes permiso para eso».
- Borrar a través de la vista, tampoco: solo tiene `SELECT`.

Aquí se cierra lo que quedó abierto en el apartado 9.3. `mostrador` ve el nombre de cada lector porque la vista se lo enseña, y **no puede llegar al teléfono ni al correo de ninguna manera**, porque sobre la tabla no tiene nada. Vista más privilegio: así se protege un dato.

Los privilegios que usarás y los niveles a los que se conceden:

| Privilegio | Permite |
|---|---|
| `SELECT` | Consultar |
| `INSERT` | Meter filas |
| `UPDATE` | Cambiar filas |
| `DELETE` | Borrar filas |
| `ALL PRIVILEGES` | Todo, incluido crear y borrar tablas |

| Se escribe | Alcanza a |
|---|---|
| `ON biblioteca.prestamos` | Una tabla o una vista |
| `ON biblioteca.*` | Todas las tablas y vistas de una base |
| `ON *.*` | Todo el servidor |

Se pueden dar varios privilegios de una vez, separados por comas. La bibliotecaria consulta toda la base y, además, apunta préstamos y devoluciones:

```sql
CREATE USER 'bibliotecaria'@'localhost' IDENTIFIED BY 'Bibliotecaria-2027';

GRANT SELECT ON biblioteca.* TO 'bibliotecaria'@'localhost';
GRANT INSERT, UPDATE ON biblioteca.prestamos TO 'bibliotecaria'@'localhost';

SHOW GRANTS FOR 'bibliotecaria'@'localhost';
```

Resultado:

```text
+---------------------------------------------------------------------------------+
| Grants for bibliotecaria@localhost                                              |
+---------------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `bibliotecaria`@`localhost`                               |
| GRANT SELECT ON `biblioteca`.* TO `bibliotecaria`@`localhost`                   |
| GRANT INSERT, UPDATE ON `biblioteca`.`prestamos` TO `bibliotecaria`@`localhost` |
+---------------------------------------------------------------------------------+
```

Puede consultar todo (`biblioteca.*`), y meter y cambiar filas solo en `prestamos`. No tiene `DELETE` en ninguna parte.

Crea otra conexión, igual que la de `mostrador` en el apartado 10.1, con `bibliotecaria` en **Connection Name** y en **Username**. Al abrirla te pedirá su contraseña. En su pestaña:

```sql
USE biblioteca;

INSERT INTO prestamos (carne, isbn, num_ejemplar, fecha_prest)
VALUES (103, '978-84-0000-101-8', 1, '2026-10-21');

DELETE FROM prestamos
WHERE num_prestamo = 1;

DROP TABLE prestamos;
```

Resultado:

```text
ERROR 1142 (42000): DELETE command denied to user 'bibliotecaria'@'localhost' for table 'prestamos'
ERROR 1142 (42000): DROP command denied to user 'bibliotecaria'@'localhost' for table 'prestamos'
```

El `INSERT` entra, sin mensaje. Las otras dos se rechazan con el error 1142: ni borrar un préstamo ni borrar la tabla están entre sus privilegios.

!!! warning "La tentación: GRANT ALL para que no dé problemas"
    `GRANT ALL PRIVILEGES ON biblioteca.* TO …` hace desaparecer todos los errores 1142, y también toda la protección. La regla del oficio se llama **mínimo privilegio**: a cada usuario, lo justo para su tarea. Un error 1142 no es un problema: es la base de datos haciendo su trabajo.

La manera de decidirlo es una tabla como esta, antes de escribir ningún `GRANT`:

| Usuario | Tarea | Privilegios |
|---|---|---|
| `mostrador` | Ver qué está prestado y de quién es cada carné | `SELECT` sobre dos vistas |
| `bibliotecaria` | Consultar todo; apuntar préstamos y devoluciones | `SELECT` sobre la base; `INSERT` y `UPDATE` sobre `prestamos` |

### Apartado 10.3. Retirar: REVOKE

Lo que se concede se puede retirar. `REVOKE` se escribe como `GRANT`, cambiando `TO` por `FROM`. Desde `root`, quítale a `mostrador` la vista de lectores:

```sql
REVOKE SELECT ON biblioteca.v_lectores_sala FROM 'mostrador'@'localhost';

SHOW GRANTS FOR 'mostrador'@'localhost';
```

Resultado:

```text
+-----------------------------------------------------------------------------+
| Grants for mostrador@localhost                                              |
+-----------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `mostrador`@`localhost`                               |
| GRANT SELECT ON `biblioteca`.`v_prestamos_vivos` TO `mostrador`@`localhost` |
+-----------------------------------------------------------------------------+
```

La línea de `v_lectores_sala` ha desaparecido. `SHOW GRANTS` después de cada cambio es la comprobación de este apartado: lo que no sale ahí, el usuario no lo tiene.

Un usuario se borra con `DROP USER`. Se lleva con él todos sus privilegios:

```sql
DROP USER 'mostrador'@'localhost';
DROP USER 'bibliotecaria'@'localhost';
```

### Apartado 10.4. Los usuarios, en un guion que se pueda repetir

Los usuarios son del servidor, no de la base. `DROP DATABASE biblioteca` **no los borra**. Si tu guion crea un usuario y lo ejecutas dos veces, la segunda vez el usuario ya existe y el `CREATE USER` falla. Compruébalo: crea uno y repite la sentencia.

```sql
CREATE USER 'mostrador'@'localhost' IDENTIFIED BY 'Mostrador-2027';
CREATE USER 'mostrador'@'localhost' IDENTIFIED BY 'Mostrador-2027';
```

Resultado:

```text
ERROR 1396 (HY000): Operation CREATE USER failed for 'mostrador'@'localhost'
```

El mensaje es poco claro («la operación CREATE USER ha fallado»), pero el motivo es ese: ya existía. La solución es la del apartado 1.3: borrar primero, con `IF EXISTS`.

Los usuarios van en un guion propio, `biblioteca-usuarios.sql`, que se ejecuta **después** de `biblioteca.sql`, porque concede permisos sobre vistas y tablas que tienen que existir:

```sql
DROP USER IF EXISTS 'mostrador'@'localhost';
DROP USER IF EXISTS 'bibliotecaria'@'localhost';

CREATE USER 'mostrador'@'localhost'     IDENTIFIED BY 'Mostrador-2027';
CREATE USER 'bibliotecaria'@'localhost' IDENTIFIED BY 'Bibliotecaria-2027';

GRANT SELECT ON biblioteca.v_prestamos_vivos TO 'mostrador'@'localhost';
GRANT SELECT ON biblioteca.v_lectores_sala   TO 'mostrador'@'localhost';

GRANT SELECT ON biblioteca.* TO 'bibliotecaria'@'localhost';
GRANT INSERT, UPDATE ON biblioteca.prestamos TO 'bibliotecaria'@'localhost';
```

**Comprobación.** Ejecútalo entero dos veces seguidas, sin marcas rojas. Después, mira qué usuarios hay en tu servidor. Están apuntados en una tabla del propio gestor:

```sql
SELECT user, host
FROM mysql.user
WHERE user IN ('mostrador', 'bibliotecaria')
ORDER BY user;
```

`mysql.user` es la tabla donde el gestor guarda los usuarios; `mysql` es otra de sus cuatro bases.

Resultado:

```text
+---------------+-----------+
| user          | host      |
+---------------+-----------+
| bibliotecaria | localhost |
| mostrador     | localhost |
+---------------+-----------+
```

Los permisos se apuntan **por nombre**. Si después vuelves a ejecutar `biblioteca.sql`, la base se borra y se rehace, y los dos usuarios conservan sus permisos sobre las vistas y las tablas nuevas, porque se llaman igual. No hace falta repetir el guion de usuarios cada vez; sí cuando cambies un nombre o añadas un permiso.

!!! warning "Las contraseñas no se suben a ningún sitio"
    Este guion lleva contraseñas escritas. En clase son de ejemplo y no protegen nada de valor. En un trabajo real, una contraseña **nunca** se escribe en un fichero que se comparte o se sube a un repositorio: es el mismo criterio de la política de datos del módulo.

Tres guiones, entonces, y en este orden: `biblioteca.sql` construye, `biblioteca-usuarios.sql` reparte permisos y `biblioteca-pruebas.sql` demuestra que todo se defiende.

### Ejercicios del apartado

- **E40.** Crea un usuario `sala` que solo pueda entrar desde tu equipo, con la contraseña que quieras. Enseña su `SHOW GRANTS` y explica cada palabra de la línea que sale.
- **E41.** Dale a `sala` permiso de consulta sobre `v_lectores_sala` y sobre la vista `v_ejemplares` del ejercicio E36. Entra como `sala` y demuestra con tres sentencias una cosa que puede hacer y dos que no. Anota el número de error de las dos últimas.
- **E42.** Retírale a `sala` el permiso sobre `v_lectores_sala`. Comprueba de las dos maneras que ya no lo tiene: con `SHOW GRANTS` desde `root`, y con una consulta desde `sala`.
- **E43.** La biblioteca contrata a una persona para dar de alta lectores nuevos y corregir sus datos. No presta libros, no borra a nadie y no necesita ver los préstamos. Rellena su fila de la tabla usuario, tarea y privilegios, y escribe las sentencias. ¿Necesita `SELECT` sobre `lectores` para poder corregir un teléfono? Pruébalo y explica lo que pasa.
- **E44.** Deja el servidor como estaba: borra `sala` y los demás usuarios de prueba que hayas creado en los ejercicios, y comprueba con una consulta a `mysql.user` que solo quedan `mostrador` y `bibliotecaria`.

---

<div style="page-break-before: always;"></div>

## Apartado 11. Errores frecuentes y cómo leerlos

Todos estos mensajes han salido en la unidad, provocados a propósito. Cuando te salga uno sin querer, busca su número aquí.

**Al crear.**

| Número | El mensaje empieza por | Qué ha pasado | Qué hacer | Dónde |
|---|---|---|---|---|
| 1007 | `Can't create database` | La base ya existe | Empieza el guion con `DROP DATABASE IF EXISTS` | 1.3 |
| 1050 | `Table '…' already exists` | La tabla, o la vista, ya existe | Ejecuta el guion entero, no el `CREATE` suelto | 2.1 y 9.4 |
| 1064 | `You have an error in your SQL syntax` | Fallo de escritura | Mira lo que sigue a `near`: el fallo está ahí o justo antes. Casi siempre, una coma | 2.1 |
| 1068 | `Multiple primary key defined` | `PRIMARY KEY` escrito en dos columnas | Una sola línea `PRIMARY KEY (a, b)` al final | 3.2 |
| 1824 | `Failed to open the referenced table` | La hija se crea antes que la madre | Reordena: primero las madres | 5.1 |
| 3780 | `Referencing column '…' and referenced column '…' … are incompatible` | Las dos columnas de la clave ajena no son del mismo tipo | Iguala los tipos | 5.1 |
| 1830 | `Column '…' cannot be NOT NULL: needed in a foreign key constraint '…' SET NULL` | `SET NULL` sobre una columna obligatoria | Otra política, o la columna con `NULL` | 5.4 |
| 3814 y 3815 | `An expression of a check constraint '…' contains disallowed function` | El `CHECK` usa la fecha de hoy o una consulta | Esa regla no cabe en un `CHECK` | 6.2 |
| 1396 | `Operation CREATE USER failed` | El usuario ya existe | `DROP USER IF EXISTS` delante | 10.4 |

**Al meter, cambiar o borrar filas.** Casi siempre son buenas noticias: la base se defiende.

| Número | El mensaje empieza por | Qué regla ha saltado | Dónde |
|---|---|---|---|
| 1406 | `Data too long for column` | La longitud del tipo | 2.2 |
| 1264 | `Out of range value for column` | El tamaño del número | 2.3 |
| 1292 | `Incorrect date value` | El tipo fecha | 2.4 |
| 1265 | `Data truncated for column` | En un `ENUM`: valor que no está en la lista | 2.5 |
| 1062 | `Duplicate entry '…' for key '…'` | Clave primaria o `UNIQUE`. El final del mensaje dice cuál | 3.1 y 3.4 |
| 1048 | `Column '…' cannot be null` | `NOT NULL`, dándole NULL a propósito | 3.5 |
| 1364 | `Field '…' doesn't have a default value` | `NOT NULL`, sin nombrar la columna | 3.5 |
| 1452 | `Cannot add or update a child row` | Clave ajena: la fila madre no existe | 5.1 |
| 1451 | `Cannot delete or update a parent row` | Política de la clave ajena: hay hijas que lo impiden | 5.3 |
| 3819 | `Check constraint '…' is violated` | Un `CHECK`. El mensaje dice su nombre | 6.1 |
| 1175 | `You are using safe update mode` | Ninguna de las tuyas: es una protección de Workbench. Tu `WHERE` no usa la clave, y podría cambiar más filas de las que crees | E37 |
| 1138 | `Invalid use of NULL value` | Un `ALTER TABLE` que los datos ya incumplen | 7.1 |
| 3730 | `Cannot drop table '…' referenced by a foreign key constraint` | Se borra la madre antes que la hija | 7.2 |

**Al consultar, o al entrar con otro usuario.**

| Número | El mensaje empieza por | Qué ha pasado | Dónde |
|---|---|---|---|
| 1046 | `No database selected` | Falta el `USE` | UD4 |
| 1054 | `Unknown column` | Esa columna no existe en la tabla o en la vista | 9.3 |
| 1356 | `View '…' references invalid table(s) or column(s)` | Alguien ha cambiado una tabla de la que dependía la vista | 9.4 |
| 1044 | `Access denied for user '…' to database` | Ese usuario no tiene ningún permiso en esa base | 10.1 |
| 1142 | `… command denied to user` | Ese usuario no tiene ese permiso sobre esa tabla | 10.2 |

**Los cinco fallos que no dan error.** Son peores, porque nadie te avisa:

1. **La regla que no está escrita.** Una clave ajena sin declarar, un `CHECK` que falta. La base acepta el dato malo en silencio. Solo se descubre con el guion de pruebas (apartado 6.3).
2. **El `CHECK` que deja pasar los NULL.** Si el dato es obligatorio, además `NOT NULL` (apartado 6.1).
3. **El `MODIFY` que borra un `NOT NULL`.** Hay que repetir la definición entera (apartado 7.1).
4. **`CASCADE` donde debía ir `RESTRICT`.** Un borrado se lleva por delante filas que nadie nombró (apartado 5.4).
5. **El guion y la base, distintos.** Un cambio hecho con `ALTER TABLE` y no llevado al guion (apartado 7.1). Se descubre ejecutando el guion desde cero, que es lo que hará quien te corrija.

---

<div style="page-break-before: always;"></div>

## Apartado 12. La IA en esta unidad

Un asistente de IA escribe un `CREATE TABLE` correcto en segundos, y un esquema entero en un minuto. Uso razonable aquí: pedirle que te explique un mensaje de error que no entiendes, que te proponga tipos para una columna y te diga por qué, o que revise tu guion buscando una restricción que se te haya escapado.

Lo que sigue siendo tuyo, la uses o no:

1. **Que el guion se ejecute desde cero en tu servidor.** El código generado suele estar escrito para otro gestor o para otra versión, y falla en detalles: un tipo que aquí no existe, un `CHECK` con una función no permitida, tablas en un orden que no funciona.
2. **Que haga lo que dice tu diseño.** Sus fallos típicos son los de esta unidad: claves ajenas sin política, `CASCADE` por todas partes, una clave automática en la tabla intermedia que deja la pareja sin proteger, `VARCHAR(255)` en todas las columnas. Compáralo con tu esquema de la UD3, restricción a restricción, con las consultas al catálogo.
3. **Que cada regla esté probada.** Una restricción que no has intentado romper no sabes si funciona, la haya escrito quien la haya escrito.

Todo uso se declara en `DECISIONES.md`. En la defensa no se te pedirá recitar: se te pedirá **demostrar**. «¿Qué pasa si borro este parque?» se contesta ejecutándolo delante. «¿Por qué esta columna admite NULL?» se contesta con el negocio. «Me lo dio la IA» no es una respuesta; «lo comprobé así» sí lo es.

---

<div style="page-break-before: always;"></div>

## Apartado 13. Actividad evaluativa final

**Contexto.** La empresa comarcal de **mantenimiento de parques renovables** de la UD2 y la UD3: parques, activos, sensores y sus lecturas, técnicos en cuadrillas, órdenes de trabajo, intervenciones con consumo de repuestos y contratas homologadas. En la UD3 la diseñaste. Aquí la construyes.

**Tu plano es tu esquema relacional de la actividad evaluativa de la UD3**, con las correcciones que recibiste. Si no tienes un esquema que puedas usar, coge el **esquema de partida** que está en el repositorio de la tarea (`ud5/esquema-de-partida.md`) y dilo en `DECISIONES.md`: puntúa igual. Aquí se corrige la construcción, no el diseño, que ya se evaluó. Si al construir cambias algo de tu diseño, decláralo también.

Tu esquema tiene que incluir, como mínimo: una clave primaria compuesta, una tabla que traduzca una relación N:M, una clave alternativa, una clave ajena que admita NULL y dos reglas que se puedan llevar a un `CHECK`.

**Entrega.** En el repositorio de la tarea `bbdd-ud5`, con el enlace que tienes en tu Classroom:

| Fichero | Qué contiene | Ejercicios |
|---|---|---|
| `ud5/01-esquema.sql` | El guion que crea la base `parques` | AE1 a AE6 |
| `ud5/02-pruebas.sql` | El guion de pruebas | AE7 |
| `ud5/03-vistas-usuarios.sql` | Vistas, usuarios y privilegios | AE8 y AE9 |
| `ud5/evidencias/diagrama-parques.png` | El diagrama de la base, obtenido por ingeniería inversa | AE10 |
| `DECISIONES.md` | Decisiones técnicas y uso de herramientas de IA | Obligatorio |

Cada guion lleva la cabecera del [estándar de estilo SQL](../recursos/estandar-estilo-sql.md) con tu alias, y cada ejercicio va precedido de su número en un comentario. Las justificaciones que se piden van en comentarios, junto a lo que justifican. **Se corrige ejecutando**, en un servidor limpio y en este orden: `01-esquema.sql` dos veces seguidas, `03-vistas-usuarios.sql` dos veces seguidas y `02-pruebas.sql`. Haz tú esa misma prueba antes de entregar.

**Tiempo estimado:** 3 horas, repartidas a lo largo de la unidad. **Defensa** oral obligatoria, de 4 a 5 minutos: sin defensa no puntúa.

**Calificación:** 10 ejercicios, **1 punto cada uno**. Cada uno indica el criterio de evaluación oficial que evalúa (RA2 del módulo 0484, redacción del RD 405/2023).

- **AE1.** *(RA2.a)* Empieza `01-esquema.sql` de modo que cree la base `parques` y pueda ejecutarse dos veces seguidas sin errores. Al final del guion, escribe una consulta al catálogo que enseñe el motor y la colación de tus tablas y, en un comentario, una consecuencia práctica de esa colación para una columna concreta de tu base.
- **AE2.** *(RA2.b)* Crea todas las tablas de tu esquema, en un orden que funcione. En un comentario al principio, escribe ese orden y por qué es válido. Si dos de tus tablas se apuntan entre sí, di cómo lo has resuelto.
- **AE3.** *(RA2.c)* Elige el tipo de cada columna. Justifica en un comentario, junto a su columna, el de cinco columnas delicadas: una cantidad o un importe, una fecha o una fecha con hora, el valor de una lectura de sensor, un código y un estado.
- **AE4.** *(RA2.d)* Declara la clave primaria de cada tabla, incluidas las compuestas, y las claves alternativas. Señala en un comentario la clave primaria más discutible de tu base y defiéndela.
- **AE5.** *(RA2.b, RA2.e)* Declara todas las claves ajenas, con nombre y con su política de borrado y de actualización escritas. Tienen que coincidir con la tabla de políticas de tu AE5 de la UD3; donde cambies una, dilo y por qué en un comentario. Añade al final del guion la consulta al catálogo que las enseña todas.
- **AE6.** *(RA2.e)* Lleva a `NOT NULL`, `DEFAULT` y `CHECK` con nombre todo lo que tu lista de restricciones semánticas de la UD3 permita. Para dos restricciones de esa lista que **no** caben en un `CHECK`, explica en un comentario por qué.
- **AE7.** *(RA2.e)* Escribe `02-pruebas.sql`. Empieza con un bloque de preparación: las filas válidas que tus pruebas necesitan. Después, al menos **ocho** pruebas de rechazo que ataquen reglas distintas, cada una con un comentario que diga qué regla ataca y qué número de error esperas. Termina con una demostración de una política de propagación: un borrado y la consulta que enseña lo que se ha llevado.
- **AE8.** *(RA2.f)* En `03-vistas-usuarios.sql`, crea dos vistas: una que le ahorre trabajo a quien dirige el mantenimiento, enlazando al menos tres tablas, y otra que enseñe a los técnicos sin sus datos personales. Añade una consulta de ejemplo sobre cada una.
- **AE9.** *(RA2.g)* En el mismo guion, crea dos usuarios para dos tareas distintas, con el mínimo privilegio para cada una; al menos uno de ellos, solo con permiso sobre una vista. Escribe en un comentario la tabla de usuario, tarea y privilegios, y añade el `SHOW GRANTS` de cada uno. El guion tiene que poder ejecutarse dos veces.
- **AE10.** *(RA2.h)* Con la base `parques` creada por tus guiones, obtén su diagrama por **ingeniería inversa** (apartado 8.1) y expórtalo a PNG (apartado 8.3) como `ud5/evidencias/diagrama-parques.png`. Compáralo con el **diagrama lógico que entregaste en la UD3** y explica en `DECISIONES.md` **tres** coincidencias o diferencias, nombrando en cada una la tabla o la columna de tu base donde se ve. Si trabajas con el esquema de partida, la comparación es con ese esquema. El diagrama se obtiene de la base: no se dibuja a mano.

---

<div style="page-break-before: always;"></div>

## Apartado 14. Para ampliar

- [Manual de referencia de MySQL — la sentencia *CREATE TABLE*](https://dev.mysql.com/doc/refman/8.4/en/create-table.html), con todas sus opciones, y dentro de ella las [claves ajenas](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html) y las [restricciones *CHECK*](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html).
- [Manual de referencia de MySQL — *Data Types*](https://dev.mysql.com/doc/refman/8.4/en/data-types.html): todos los tipos, con sus rangos.
- Manual de referencia de MySQL — [*CREATE VIEW*](https://dev.mysql.com/doc/refman/8.4/en/create-view.html) y [*GRANT*](https://dev.mysql.com/doc/refman/8.4/en/grant.html), con la lista completa de privilegios.
- [Estándar de estilo SQL del módulo](../recursos/estandar-estilo-sql.md) — las convenciones con las que se escribe y se corrige todo el SQL del curso.
