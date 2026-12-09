# Bases de Datos — UD4: Consultas de datos con SQL (SELECT)

**Ciclo:** CFGS Desarrollo de Aplicaciones Web (DAW) — 1.º curso
**Módulo:** Bases de Datos (0484)
**Unidad didáctica:** 4 — Realización de consultas
**Curso:** 2026-2027

## Vinculación con RA y CE

**RA3.** *Consulta la información almacenada en una base de datos empleando asistentes, herramientas gráficas y el lenguaje de manipulación de datos* (RD 686/2010, en la redacción dada por el RD 405/2023, anexo I).

| CE | Criterio de evaluación (redacción vigente) | Apartado |
|----|--------------------------------------------|----------|
| RA3.a | Se han identificado las herramientas y sentencias para realizar consultas | Apartados 0 y 1 |
| RA3.b | Se han realizado consultas simples sobre una tabla | Apartados 1 a 4 |
| RA3.c | Se han realizado consultas sobre el contenido de varias tablas mediante composiciones internas | Apartados 7.1 y 7.4 |
| RA3.d | Se han realizado consultas sobre el contenido de varias tablas mediante composiciones externas | Apartado 7.2 |
| RA3.e | Se han realizado consultas resumen | Apartados 5 y 6 |
| RA3.f | Se han realizado consultas con subconsultas | Apartado 8 |
| RA3.g | Se han realizado consultas que implican múltiples selecciones | Apartado 9 |
| RA3.h | Se han aplicado criterios de optimización de consultas | Apartado 10 (avance en el apartado 4) |

Tres expresiones de la tabla que quizá no reconozcas todavía: una **composición** es lo que en SQL se escribe con `JOIN` (apartado 7), una **consulta resumen** es la que cuenta, suma o promedia filas (apartado 5) y una consulta con **múltiples selecciones** es la que une los resultados de varias (apartado 9).

## Al terminar esta unidad sabrás...

- Recuperar exactamente los datos que necesitas de una tabla, ni uno más ni uno menos.
- Filtrar, ordenar y limitar resultados con criterio, incluyendo el manejo correcto de valores nulos.
- Transformar valores con funciones de cadena, numéricas y de fecha.
- Calcular totales, medias y recuentos agrupando filas, y filtrar sobre esos cálculos.
- Combinar datos de varias tablas con JOIN, entendiendo qué pasa con las filas que "no casan".
- Escribir subconsultas y decidir cuándo son mejores (o peores) que un JOIN.
- Combinar los resultados de varias consultas en uno solo con UNION, sabiendo qué pasa con los duplicados.
- Leer el plan de ejecución de una consulta con EXPLAIN, proponer un índice y justificar por qué una consulta es lenta — y cómo dejarla rápida.
- Leer una consulta ajena y explicar qué devuelve — que es lo que defenderás oralmente.

---

<div style="page-break-before: always;"></div>

## Apartado 0. Nuestro dominio de trabajo: TiendaDAW

Toda la unidad usa la misma base de datos: **TiendaDAW**, una tienda online de ejemplo. Es un dominio pequeño, elegido para que el esquema no te distraiga de las consultas. En esta unidad no basta con leer: cada consulta hay que ejecutarla, romperla y arreglarla.

**Antes de empezar** necesitas MySQL Server y MySQL Workbench instalados y una conexión que funcione: la [guía de instalación de MySQL Server y MySQL Workbench](../recursos/instalacion-mysql-workbench.md) lo explica paso a paso y termina con una comprobación. Después, abre una pestaña de consulta en Workbench, pega este guion **entero** y ejecútalo completo, sin seleccionar nada: con el primer botón del rayo de la barra de la pestaña, como explica el apartado 5 de la guía. Su primera línea le dice al servidor que el guion está escrito en UTF-8, para que las tildes y las eñes de los datos se guarden bien sea cual sea el programa desde el que lo cargues. Las dos siguientes crean la base de datos `tiendadaw` y la eligen como base de trabajo; son sentencias de definición de datos, que estudiaremos en la UD5 y que aquí usamos como herramienta. Puedes ejecutar el guion tantas veces como quieras: cada vez deja la base de datos como al principio, con sus cuatro tablas (borra también la tabla `pedidos_hist`, que crearás en el apartado 10).

```sql
SET NAMES utf8mb4;

CREATE DATABASE IF NOT EXISTS tiendadaw;
USE tiendadaw;

DROP TABLE IF EXISTS lineas_pedido, pedidos, productos, clientes, pedidos_hist;

CREATE TABLE clientes (
    id        INT PRIMARY KEY AUTO_INCREMENT,
    nombre    VARCHAR(100) NOT NULL,
    email     VARCHAR(150) NOT NULL UNIQUE,
    provincia VARCHAR(50),
    alta      DATE NOT NULL
);

CREATE TABLE productos (
    id        INT PRIMARY KEY AUTO_INCREMENT,
    nombre    VARCHAR(120) NOT NULL,
    categoria VARCHAR(50)  NOT NULL,
    precio    DECIMAL(8,2) NOT NULL,
    stock     INT NOT NULL DEFAULT 0
);

CREATE TABLE pedidos (
    id         INT PRIMARY KEY AUTO_INCREMENT,
    cliente_id INT NOT NULL,
    fecha      DATE NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES clientes(id)
);

CREATE TABLE lineas_pedido (
    pedido_id   INT NOT NULL,
    producto_id INT NOT NULL,
    cantidad    INT NOT NULL,
    PRIMARY KEY (pedido_id, producto_id),
    FOREIGN KEY (pedido_id)   REFERENCES pedidos(id),
    FOREIGN KEY (producto_id) REFERENCES productos(id)
);

INSERT INTO clientes (nombre, email, provincia, alta) VALUES
('Lucía Aranda',  'lucia@example.org',  'Zaragoza', '2025-03-10'),
('Marc Ferrer',   'marc@example.org',   'Huesca',   '2025-06-22'),
('Sara Osuna',    'sara@example.org',   NULL,       '2026-01-15'),
('Raúl Domingo',  'raul@example.org',   'Zaragoza', '2026-02-01'),
('Ana Peralta',   'ana@example.org',    'Teruel',   '2026-05-30');

INSERT INTO productos (nombre, categoria, precio, stock) VALUES
('Teclado mecánico 60%',   'Periféricos', 79.90, 12),
('Ratón inalámbrico',      'Periféricos', 24.50, 40),
('Monitor 27" QHD',        'Monitores',  249.00,  5),
('Hub USB-C 7 puertos',    'Accesorios',  35.00,  0),
('Alfombrilla XL',         'Accesorios',   9.99, 60),
('Webcam 1080p',           'Periféricos', 45.00,  8);

INSERT INTO pedidos (cliente_id, fecha) VALUES
(1, '2026-04-02'),
(1, '2026-06-15'),
(2, '2026-05-20'),
(4, '2026-06-28');

INSERT INTO lineas_pedido (pedido_id, producto_id, cantidad) VALUES
(1, 1, 1), (1, 5, 2),
(2, 3, 1),
(3, 2, 1), (3, 5, 1), (3, 6, 1),
(4, 2, 2);
```

**Qué hace el guion, por partes.** No tienes que saber escribirlo (eso es la UD5), pero sí leerlo:

- El guion es una lista de **sentencias**: órdenes completas, cada una terminada en punto y coma. Una **consulta** es la sentencia que pregunta por datos, la que empieza por `SELECT`.
- `DROP TABLE IF EXISTS …` borra las tablas si ya existían. Por eso puedes ejecutarlo las veces que quieras.
- Cada `CREATE TABLE` crea una tabla. Dentro del paréntesis hay una línea por columna, con su nombre y su tipo: `INT` es un número entero; `VARCHAR(100)`, un texto de hasta 100 caracteres; `DECIMAL(8,2)`, un número con dos decimales; `DATE`, una fecha.
- `NOT NULL` es la regla de la UD3 «esta columna no admite NULL». `provincia` es la única columna de `clientes` que no la lleva: por eso Sara puede no tener provincia.
- `PRIMARY KEY` y `FOREIGN KEY … REFERENCES …` son la clave primaria y las claves ajenas: las flechas del esquema que tienes más abajo.
- `AUTO_INCREMENT` hace que MySQL ponga el `id` él solo: 1 a la primera fila, 2 a la segunda… Por eso los `INSERT` no dan el `id`, y por eso `pedidos` puede decir que un pedido es del cliente 1, del 2 o del 4.
- Cada `INSERT INTO … VALUES …` añade filas: una por cada paréntesis.

Relación entre tablas:

```
clientes 1───∞ pedidos 1───∞ lineas_pedido ∞───1 productos
```

Se lee por parejas: un cliente tiene muchos pedidos (el `∞` es «muchos»), un pedido tiene muchas líneas, y cada línea es de un solo producto.

El mismo esquema, en la notación de la UD3 (clave primaria en negrita, cada clave ajena con su flecha a la tabla de destino):

- `clientes(`**id**`, nombre, email, provincia, alta)`
- `productos(`**id**`, nombre, categoria, precio, stock)`
- `pedidos(`**id**`, cliente_id → clientes, fecha)`
- `lineas_pedido(`**pedido_id** `→ pedidos,` **producto_id** `→ productos, cantidad)`

Las tres flechas son el mapa de la unidad: en el apartado 7, cada `JOIN` recorrerá una de ellas.

Observa dos detalles del juego de datos que usaremos constantemente: **Sara no tiene provincia** (NULL) y **Sara y Ana no tienen ningún pedido**. Están puestos a propósito: son los casos límite donde las consultas mal escritas fallan en silencio.

### Comprueba que se ha cargado

Tres sentencias para mirar lo que tienes. La primera lista las tablas de la base de datos; la segunda describe las columnas de una tabla; la tercera enseña su contenido (el asterisco significa «todas las columnas»: sirve para echar un vistazo, y en el apartado 1 verás por qué no se usa en lo que se entrega).

```sql
SHOW TABLES;
```

Resultado:

```
+---------------------+
| Tables_in_tiendadaw |
+---------------------+
| clientes            |
| lineas_pedido       |
| pedidos             |
| productos           |
+---------------------+
```

```sql
DESCRIBE clientes;
```

Resultado:

```
+-----------+--------------+------+-----+---------+----------------+
| Field     | Type         | Null | Key | Default | Extra          |
+-----------+--------------+------+-----+---------+----------------+
| id        | int          | NO   | PRI | NULL    | auto_increment |
| nombre    | varchar(100) | NO   |     | NULL    |                |
| email     | varchar(150) | NO   | UNI | NULL    |                |
| provincia | varchar(50)  | YES  |     | NULL    |                |
| alta      | date         | NO   |     | NULL    |                |
+-----------+--------------+------+-----+---------+----------------+
```

Cada fila describe una columna de la tabla. `Field` es su nombre y `Type`, su tipo. `Null` dice si admite NULL: solo `provincia` dice `YES`. `Key` marca las claves: `PRI` es la clave primaria y `UNI`, una columna que no admite valores repetidos; en otras tablas verás `MUL`, que es como aparecen las claves ajenas. `Default` es el valor que se pone si no das ninguno y `Extra` lleva anotaciones como el `auto_increment`.

```sql
SELECT * FROM clientes;
```

Resultado:

```
+----+--------------+-------------------+-----------+------------+
| id | nombre       | email             | provincia | alta       |
+----+--------------+-------------------+-----------+------------+
|  1 | Lucía Aranda | lucia@example.org | Zaragoza  | 2025-03-10 |
|  2 | Marc Ferrer  | marc@example.org  | Huesca    | 2025-06-22 |
|  3 | Sara Osuna   | sara@example.org  | NULL      | 2026-01-15 |
|  4 | Raúl Domingo | raul@example.org  | Zaragoza  | 2026-02-01 |
|  5 | Ana Peralta  | ana@example.org   | Teruel    | 2026-05-30 |
+----+--------------+-------------------+-----------+------------+
```

Y las otras tres tablas, para tenerlas a la vista: en esta unidad se te pedirá muchas veces predecir un resultado antes de ejecutar, y se predice mirando los datos.

```sql
SELECT * FROM productos;
```

Resultado:

```
+----+----------------------+-------------+--------+-------+
| id | nombre               | categoria   | precio | stock |
+----+----------------------+-------------+--------+-------+
|  1 | Teclado mecánico 60% | Periféricos |  79.90 |    12 |
|  2 | Ratón inalámbrico    | Periféricos |  24.50 |    40 |
|  3 | Monitor 27" QHD      | Monitores   | 249.00 |     5 |
|  4 | Hub USB-C 7 puertos  | Accesorios  |  35.00 |     0 |
|  5 | Alfombrilla XL       | Accesorios  |   9.99 |    60 |
|  6 | Webcam 1080p         | Periféricos |  45.00 |     8 |
+----+----------------------+-------------+--------+-------+
```

```sql
SELECT * FROM pedidos;
```

Resultado:

```
+----+------------+------------+
| id | cliente_id | fecha      |
+----+------------+------------+
|  1 |          1 | 2026-04-02 |
|  2 |          1 | 2026-06-15 |
|  3 |          2 | 2026-05-20 |
|  4 |          4 | 2026-06-28 |
+----+------------+------------+
```

```sql
SELECT * FROM lineas_pedido;
```

Resultado:

```
+-----------+-------------+----------+
| pedido_id | producto_id | cantidad |
+-----------+-------------+----------+
|         1 |           1 |        1 |
|         1 |           5 |        2 |
|         2 |           3 |        1 |
|         3 |           2 |        1 |
|         3 |           5 |        1 |
|         3 |           6 |        1 |
|         4 |           2 |        2 |
+-----------+-------------+----------+
```

Si en lugar de eso recibes `ERROR 1046: No database selected`, es que en esta sesión no has elegido la base de datos. Cada vez que abras Workbench, lo primero es ejecutar `USE tiendadaw;`.

**Cómo leer los resultados de estos apuntes.** Debajo de cada consulta de la unidad está su resultado, tal como lo devuelve MySQL con estos datos. En Workbench lo verás en una rejilla en vez de en texto, pero con las mismas filas y las mismas columnas. Si a ti te sale otra cosa, para y averigua por qué antes de seguir: esa comparación es la manera de comprobar tu trabajo en toda la unidad.

### ¿Y dónde ejecuto esto? Herramientas para consultar

Hay tres familias de herramientas para consultar, y conviene saber distinguirlas:

1. **El cliente de línea de comandos** (`mysql`). Es el mínimo común. Escribes la sentencia, terminas en `;` y ves el resultado en texto.
2. **Clientes gráficos**: MySQL Workbench —el que usamos en el aula—, DBeaver o phpMyAdmin. Añaden editor con coloreado, autocompletado de nombres de tablas, resultados en rejilla navegable y exportación. Para explorar una base de datos que no conoces son muy superiores a la consola.
3. **Asistentes de consultas**: herramientas en las que no escribes la consulta. La construyes marcando tablas y columnas con el ratón, y el programa genera el SQL por ti. Algunos programas traen uno. En este módulo no se usan: las consultas se escriben a mano.

DBeaver es un cliente gráfico que sirve para muchos gestores distintos, no solo para MySQL. phpMyAdmin es otro, que se usa desde el navegador. No los vamos a usar: basta con que te suenen cuando los veas nombrados.

Postura del módulo: usa el cliente gráfico todo lo que quieras **para explorar**; lo que se entrega, se corrige y se defiende es siempre **el texto SQL**, escrito a mano, porque es lo único que viaja a tu aplicación web, a un script o a un repositorio.

---

<div style="page-break-before: always;"></div>

## Apartado 1. La consulta mínima: SELECT ... FROM

Una consulta SELECT no "busca": **describe el resultado que quieres** y el SGBD decide cómo obtenerlo. Esa es la idea clave del SQL como lenguaje declarativo, y la diferencia fundamental con los lenguajes imperativos que conoces (en Java o Python dices *cómo*; en SQL dices *qué*).

```sql
SELECT nombre, precio
FROM productos;
```

Resultado:

```
+----------------------+--------+
| nombre               | precio |
+----------------------+--------+
| Teclado mecánico 60% |  79.90 |
| Ratón inalámbrico    |  24.50 |
| Monitor 27" QHD      | 249.00 |
| Hub USB-C 7 puertos  |  35.00 |
| Alfombrilla XL       |   9.99 |
| Webcam 1080p         |  45.00 |
+----------------------+--------+
```

Devuelve dos columnas de todas las filas de `productos`. El resultado de un SELECT es siempre, a su vez, una tabla — este detalle parece menor ahora, pero es lo que hará posible las subconsultas del apartado 8.

**Cómo se lee.** Detrás de `SELECT` van las columnas que quieres, separadas por comas. Detrás de `FROM`, la tabla de la que salen. El punto y coma cierra la consulta. Los saltos de línea y los espacios de más no cuentan: podrías escribirlo todo en una línea y daría lo mismo. Estos apuntes ponen cada parte en su línea porque así se lee mejor.

Reglas de estilo del módulo desde hoy:

1. **Nunca `SELECT *` en código que se entrega.** El asterisco devuelve todas las columnas de la tabla: es cómodo para echar un vistazo, como hiciste en el apartado 0, y nada más. En lo que entregas, pide las columnas que necesitas. `*` rompe cuando la tabla cambia, arrastra datos que no usas y, en la aplicación web que haréis en 2.º, significa enviar por la red columnas que nadie pidió.
2. Palabras clave en mayúsculas, identificadores en minúsculas. No es obligatorio para el SGBD; es obligatorio para que tu código se lea.
3. **Comentarios con `-- ` (dos guiones y un espacio).** Lo que va detrás, hasta el final de la línea, MySQL lo ignora. El espacio es obligatorio: `--AE1`, todo junto, da `ERROR 1064`. Todo lo que entregues llevará cada consulta numerada y comentada así.

Las **palabras clave** son las palabras del propio lenguaje: `SELECT`, `FROM`, `AS`… Los **identificadores** son los nombres que puso quien creó la base de datos: los de las tablas y los de las columnas.

### Columnas calculadas y alias

Puedes derivar columnas nuevas con expresiones y renombrarlas con `AS`:

```sql
SELECT nombre,
       precio,
       ROUND(precio * 1.21, 2) AS precio_con_iva
FROM productos;
```

Resultado:

```
+----------------------+--------+----------------+
| nombre               | precio | precio_con_iva |
+----------------------+--------+----------------+
| Teclado mecánico 60% |  79.90 |          96.68 |
| Ratón inalámbrico    |  24.50 |          29.65 |
| Monitor 27" QHD      | 249.00 |         301.29 |
| Hub USB-C 7 puertos  |  35.00 |          42.35 |
| Alfombrilla XL       |   9.99 |          12.09 |
| Webcam 1080p         |  45.00 |          54.45 |
+----------------------+--------+----------------+
```

`ROUND(valor, 2)` redondea un número a dos decimales. Es una **función**: en el apartado 4 verás la familia completa. Aquí basta con saber que la usamos para que el precio con IVA no salga con una ristra de decimales.

**Operadores aritméticos.** Una columna calculada es una expresión, y las expresiones numéricas se escriben con estos operadores:

| Operador | Qué hace | Ejemplo | Resultado |
|---|---|---|---|
| `+` | Suma | `precio + 5` (teclado, 79.90) | 84.90 |
| `-` | Resta | `precio - 5` (teclado) | 74.90 |
| `*` | Multiplica | `precio * 1.21` (teclado) | 96.6790 |
| `/` | Divide, siempre con decimales | `7 / 2` | 3.5000 |
| `DIV` | Divide y se queda con la parte entera | `7 DIV 2` | 3 |
| `%` o `MOD` | El resto de la división entera | `7 % 2` o `7 MOD 2` | 1 |

Los valores con los que trabaja un operador se llaman **operandos**. Los decimales del resultado los decide MySQL según la operación. En una multiplicación suma los de los dos operandos: 79.90 y 1.21 tienen dos cada uno, y sale `96.6790`, con cuatro. En una división añade cuatro a los que hubiera: por eso `7 / 2` es `3.5000`. Cuando quieras decidirlos tú, usa `ROUND`.

Los operandos pueden ser columnas, números escritos a mano o ambas cosas. Por ejemplo: la tienda recibe los productos en cajas de 12 unidades y quiere saber cuántas cajas completas tiene de cada uno y cuántas unidades sueltas le quedan:

```sql
SELECT nombre,
       stock,
       stock DIV 12 AS cajas,
       stock % 12   AS sueltas
FROM productos;
```

Resultado:

```
+----------------------+-------+-------+---------+
| nombre               | stock | cajas | sueltas |
+----------------------+-------+-------+---------+
| Teclado mecánico 60% |    12 |     1 |       0 |
| Ratón inalámbrico    |    40 |     3 |       4 |
| Monitor 27" QHD      |     5 |     0 |       5 |
| Hub USB-C 7 puertos  |     0 |     0 |       0 |
| Alfombrilla XL       |    60 |     5 |       0 |
| Webcam 1080p         |     8 |     0 |       8 |
+----------------------+-------+-------+---------+
```

Compruébalo en una fila: el ratón tiene 40 unidades; 40 entre 12 da 3 cajas (36 unidades) y sobran 4.

**El orden de las operaciones.** Como en matemáticas, `*`, `/`, `DIV` y `%` se hacen antes que `+` y `-`. Si quieres otro orden, usa paréntesis. Puedes probarlo sin tabla: en MySQL, un `SELECT` sin `FROM` calcula la expresión y devuelve una fila.

```sql
SELECT 10 + 2 * 3   AS sin_parentesis,
       (10 + 2) * 3 AS con_parentesis;
```

Resultado:

```
+----------------+----------------+
| sin_parentesis | con_parentesis |
+----------------+----------------+
|             16 |             36 |
+----------------+----------------+
```

Ante la duda, pon paréntesis: no cambian nada si sobran y dejan clara tu intención.

**Dos sorpresas que conviene conocer.** Dividir entre cero no da error en MySQL: da `NULL`. Y cualquier operación en la que uno de los valores sea `NULL` (un dato que falta) también da `NULL`:

```sql
SELECT 10 / 0    AS entre_cero,
       10 + NULL AS con_null;
```

Resultado:

```
+------------+----------+
| entre_cero | con_null |
+------------+----------+
|       NULL |     NULL |
+------------+----------+
```

La consulta se ejecuta, pero Workbench deja en el panel de salida (*Output*) un aviso (*warning*) con el código 1365, *Division by 0*. Si una columna calculada te sale `NULL` donde esperabas un número, busca un cero en un divisor o un dato vacío. El caso `NULL` se trata a fondo en el apartado 2.

El alias solo existe en el resultado: no modifica la tabla ni se guarda en ningún sitio. Si el alias lleva espacios, necesita comillas invertidas en MySQL (`` AS `precio con IVA` ``), pero evítalo: los alias con espacios dan problemas al consumirlos desde código.

Cuidado con las comas. Como `AS` es opcional, MySQL toma por alias cualquier palabra que siga a una columna sin una coma por medio. Si te dejas la coma entre `nombre` y `precio`:

```sql
SELECT nombre precio
FROM productos;
```

Resultado:

```
+----------------------+
| precio               |
+----------------------+
| Teclado mecánico 60% |
| Ratón inalámbrico    |
| Monitor 27" QHD      |
| Hub USB-C 7 puertos  |
| Alfombrilla XL       |
| Webcam 1080p         |
+----------------------+
```

No hay ningún error: sale una sola columna, la de los nombres, titulada `precio`. Cuando una columna «desaparezca» de un resultado, busca la coma que falta.

Y si lo que sale es un mensaje de error, míralo en el apartado 11, que los explica uno a uno. Al principio verás sobre todo dos: el 9, cuando algo está mal escrito, y el 10, cuando nombras una columna que no existe.

### Eliminar duplicados: DISTINCT

```sql
SELECT DISTINCT provincia
FROM clientes;
```

Resultado:

```
+-----------+
| provincia |
+-----------+
| Zaragoza  |
| Huesca    |
| NULL      |
| Teruel    |
+-----------+
```

Devuelve cada provincia una sola vez (incluido el NULL de Sara, que cuenta como un valor más a efectos de DISTINCT). Importante: `DISTINCT` actúa sobre **la combinación completa de columnas seleccionadas**, no sobre la primera. `SELECT DISTINCT provincia, nombre` no eliminará casi nada, porque cada pareja provincia-nombre es distinta.

### Ejercicios del apartado

- **E1.** Muestra el nombre y la categoría de todos los productos.
- **E2.** Muestra el nombre de cada producto junto a una columna calculada `valor_almacen` con el valor total de su stock (precio × unidades), redondeado a 2 decimales.
- **E3.** Obtén la lista de categorías distintas que vende la tienda.
- **E4.** Ejecuta `SELECT DISTINCT categoria, precio FROM productos;` y explica por escrito, en dos líneas, por qué devuelve más filas que E3.

---

<div style="page-break-before: always;"></div>

## Apartado 2. Filtrar filas: WHERE

`WHERE` decide **qué filas** entran en el resultado. Se evalúa fila a fila: para cada fila, la condición da verdadero, falso o desconocido, y solo pasan las filas con verdadero.

```sql
-- Productos con stock, de menos de 50 €
SELECT nombre, precio, stock
FROM productos
WHERE stock > 0
  AND precio < 50;
```

Resultado:

```
+-------------------+--------+-------+
| nombre            | precio | stock |
+-------------------+--------+-------+
| Ratón inalámbrico |  24.50 |    40 |
| Alfombrilla XL    |   9.99 |    60 |
| Webcam 1080p      |  45.00 |     8 |
+-------------------+--------+-------+
```

**Cómo se lee.** La condición tiene dos partes unidas con `AND`, y `AND` exige que se cumplan las dos. De los seis productos pasan tres. Uno se queda fuera por el stock, que es 0. Otros dos, por el precio: 79,90 y 249,00 no son menores que 50.

«Desconocido» es lo que da una comparación cuando falta el dato, cuando hay un NULL. Lo verás al final del apartado.

Los operadores de comparación son seis:

| Operador | Se lee | Ejemplo |
|---|---|---|
| `=` | igual a | `stock = 0` |
| `<>` o `!=` | distinto de | `stock <> 0` |
| `>` | mayor que | `precio > 50` |
| `<` | menor que | `precio < 50` |
| `>=` | mayor o igual que | `precio >= 50` |
| `<=` | menor o igual que | `precio <= 50` |

Los números se escriben tal cual. Los textos y las fechas van entre comillas simples: `'Monitores'`, `'2026-01-01'`.

Operadores que debes dominar, cada uno con una consulta que puedes ejecutar.

**Igualdad y desigualdad.** Un solo `=` para «igual»; `<>` para «distinto» (también vale `!=`):

```sql
SELECT nombre, precio
FROM productos
WHERE precio <> 24.50;
```

Resultado:

```
+----------------------+--------+
| nombre               | precio |
+----------------------+--------+
| Teclado mecánico 60% |  79.90 |
| Monitor 27" QHD      | 249.00 |
| Hub USB-C 7 puertos  |  35.00 |
| Alfombrilla XL       |   9.99 |
| Webcam 1080p         |  45.00 |
+----------------------+--------+
```

**Rango con `BETWEEN`**, con los dos extremos **incluidos**. Vale igual para números que para fechas:

```sql
SELECT nombre, precio
FROM productos
WHERE precio BETWEEN 10 AND 50;
```

Resultado:

```
+---------------------+--------+
| nombre              | precio |
+---------------------+--------+
| Ratón inalámbrico   |  24.50 |
| Hub USB-C 7 puertos |  35.00 |
| Webcam 1080p        |  45.00 |
+---------------------+--------+
```

Ningún producto cuesta exactamente 10 ni 50, así que aquí no se ve que los extremos entran. Con otros dos números, sí:

```sql
SELECT nombre, precio
FROM productos
WHERE precio BETWEEN 24.50 AND 45;
```

Resultado:

```
+---------------------+--------+
| nombre              | precio |
+---------------------+--------+
| Ratón inalámbrico   |  24.50 |
| Hub USB-C 7 puertos |  35.00 |
| Webcam 1080p        |  45.00 |
+---------------------+--------+
```

Son las mismas tres filas, y ahora el ratón (24,50) y la webcam (45,00) están justo en los extremos: entran los dos. `precio BETWEEN 24.50 AND 45` es lo mismo que `precio >= 24.50 AND precio <= 45`.

**Fechas.** Se escriben entre comillas simples, en formato `'AAAA-MM-DD'`, y se comparan como los números:

```sql
SELECT nombre, alta
FROM clientes
WHERE alta >= '2026-01-01';
```

Resultado:

```
+--------------+------------+
| nombre       | alta       |
+--------------+------------+
| Sara Osuna   | 2026-01-15 |
| Raúl Domingo | 2026-02-01 |
| Ana Peralta  | 2026-05-30 |
+--------------+------------+
```

**Lista de valores con `IN`:**

```sql
SELECT nombre, categoria
FROM productos
WHERE categoria IN ('Monitores', 'Accesorios');
```

Resultado:

```
+---------------------+------------+
| nombre              | categoria  |
+---------------------+------------+
| Monitor 27" QHD     | Monitores  |
| Hub USB-C 7 puertos | Accesorios |
| Alfombrilla XL      | Accesorios |
+---------------------+------------+
```

`IN` se cumple cuando el valor coincide con **alguno** de los de la lista. Es una forma corta de escribir `categoria = 'Monitores' OR categoria = 'Accesorios'`.

**Patrones de texto con `LIKE`.** El signo `%` vale por cualquier secuencia de caracteres (también ninguna) y `_` por un carácter exacto. `'Tecla%'` es «empieza por Tecla»; `'%cam%'` es «contiene cam»; `'_a%'` es «su segunda letra es una a»:

```sql
SELECT nombre
FROM productos
WHERE nombre LIKE '%cam%';
```

Resultado:

```
+--------------+
| nombre       |
+--------------+
| Webcam 1080p |
+--------------+
```

```sql
SELECT nombre
FROM productos
WHERE nombre LIKE '_a%';
```

Resultado:

```
+-------------------+
| nombre            |
+-------------------+
| Ratón inalámbrico |
+-------------------+
```

No confundas este `%` con el del apartado 1. Dentro de las comillas de un `LIKE` es un comodín. Fuera, entre dos números, es el resto de una división.

**Mayúsculas y tildes.** Con la configuración con la que se instala MySQL, las comparaciones de texto no distinguen mayúsculas de minúsculas, ni letras con tilde de letras sin ella:

```sql
SELECT nombre
FROM productos
WHERE nombre LIKE 'raton%';
```

Resultado:

```
+-------------------+
| nombre            |
+-------------------+
| Ratón inalámbrico |
+-------------------+
```

No pasa en todos los gestores ni con todas las configuraciones: si un filtro de texto te devuelve filas de más o de menos, es lo primero que hay que mirar.

**Valor desconocido con `IS NULL`.** NULL nunca se compara con `=` (lo verás un poco más abajo):

```sql
SELECT nombre
FROM clientes
WHERE provincia IS NULL;
```

Resultado:

```
+------------+
| nombre     |
+------------+
| Sara Osuna |
+------------+
```

**La negación, `NOT`.** Todos los anteriores tienen su contrario: `NOT IN`, `NOT BETWEEN`, `NOT LIKE` e `IS NOT NULL`:

```sql
SELECT nombre, categoria
FROM productos
WHERE categoria NOT IN ('Periféricos', 'Monitores');
```

Resultado:

```
+---------------------+------------+
| nombre              | categoria  |
+---------------------+------------+
| Hub USB-C 7 puertos | Accesorios |
| Alfombrilla XL      | Accesorios |
+---------------------+------------+
```

### Combinar condiciones: AND, OR, NOT y los paréntesis

Antes de combinarlos, qué hace cada uno:

- `AND` se cumple solo si se cumplen **las dos** condiciones que une.
- `OR` se cumple si se cumple **alguna** de las dos, o las dos.
- `NOT` le da la vuelta a la condición que tiene detrás: `NOT (precio > 50)` se cumple cuando `precio > 50` no se cumple.

MySQL representa «verdadero» con un 1 y «falso» con un 0, y se puede ver:

```sql
SELECT 1 = 1                 AS verdadero,
       1 = 2                 AS falso,
       (1 = 1) AND (1 = 2)   AS con_and,
       (1 = 1) OR  (1 = 2)   AS con_or,
       NOT (1 = 1)           AS con_not;
```

Resultado:

```
+-----------+-------+---------+--------+---------+
| verdadero | falso | con_and | con_or | con_not |
+-----------+-------+---------+--------+---------+
|         1 |     0 |       0 |      1 |       0 |
+-----------+-------+---------+--------+---------+
```

`1 = 1` es verdadero y `1 = 2` es falso. Unidos con `AND` dan falso, porque falla uno. Unidos con `OR` dan verdadero, porque basta con uno. Y `NOT` convierte el verdadero en falso.

`AND` tiene más prioridad que `OR`, y esto produce errores lógicos clásicos. Compara:

```sql
-- ¿Qué quiere decir esto?
SELECT nombre, categoria, precio
FROM productos
WHERE categoria = 'Periféricos' OR categoria = 'Accesorios' AND precio < 20;
```

Resultado:

```
+----------------------+-------------+--------+
| nombre               | categoria   | precio |
+----------------------+-------------+--------+
| Teclado mecánico 60% | Periféricos |  79.90 |
| Ratón inalámbrico    | Periféricos |  24.50 |
| Alfombrilla XL       | Accesorios  |   9.99 |
| Webcam 1080p         | Periféricos |  45.00 |
+----------------------+-------------+--------+
```

Sin paréntesis, se interpreta como `Periféricos OR (Accesorios AND precio < 20)`: devuelve TODOS los periféricos sin importar el precio. Si lo que querías era "productos de esas dos categorías que cuesten menos de 20 €":

```sql
SELECT nombre, categoria, precio
FROM productos
WHERE (categoria = 'Periféricos' OR categoria = 'Accesorios')
  AND precio < 20;
```

Resultado:

```
+----------------+------------+--------+
| nombre         | categoria  | precio |
+----------------+------------+--------+
| Alfombrilla XL | Accesorios |   9.99 |
+----------------+------------+--------+
```

O mejor, sin `OR`: `WHERE categoria IN ('Periféricos', 'Accesorios') AND precio < 20`, que devuelve lo mismo y no deja lugar a dudas.

Regla del módulo: en cuanto mezclas AND y OR, paréntesis obligatorios, aunque "no hagan falta".

### El caso NULL: lógica de tres valores

`NULL` no es cero ni cadena vacía: es "valor desconocido". Cualquier comparación con `NULL` da `NULL` (ni verdadero ni falso). Consecuencias prácticas:

- `WHERE provincia = NULL` no devuelve *nada nunca*, aunque Sara exista. La forma correcta es `IS NULL`.
- Más traicionero: `WHERE provincia <> 'Zaragoza'` **tampoco devuelve a Sara**, porque `NULL <> 'Zaragoza'` es desconocido, no verdadero. Si quieres "los que no son de Zaragoza, incluidos los de provincia desconocida", necesitas `WHERE provincia <> 'Zaragoza' OR provincia IS NULL`.

Compruébalo. Primero la comparación suelta (un `SELECT` sin `FROM` calcula sobre los valores que le des, sin leer ninguna tabla):

```sql
SELECT NULL = NULL          AS nulo_igual_a_nulo,
       NULL <> 'Zaragoza'   AS nulo_distinto_de_texto;
```

Resultado:

```
+-------------------+------------------------+
| nulo_igual_a_nulo | nulo_distinto_de_texto |
+-------------------+------------------------+
| NULL              | NULL                   |
+-------------------+------------------------+
```

Ni verdadero (1) ni falso (0): desconocido. Y ahora las dos consultas:

```sql
SELECT nombre, provincia
FROM clientes
WHERE provincia <> 'Zaragoza';
```

Resultado:

```
+-------------+-----------+
| nombre      | provincia |
+-------------+-----------+
| Marc Ferrer | Huesca    |
| Ana Peralta | Teruel    |
+-------------+-----------+
```

```sql
SELECT nombre, provincia
FROM clientes
WHERE provincia <> 'Zaragoza'
   OR provincia IS NULL;
```

Resultado:

```
+-------------+-----------+
| nombre      | provincia |
+-------------+-----------+
| Marc Ferrer | Huesca    |
| Sara Osuna  | NULL      |
| Ana Peralta | Teruel    |
+-------------+-----------+
```

Este es el error silencioso más caro de la unidad: no da mensaje de error, simplemente devuelve menos filas de las que esperas. En la tienda real, esto es un cliente que no recibe el email de campaña y nadie sabe por qué.

Falta ver qué hacen `AND` y `OR` cuando uno de sus lados es desconocido:

```sql
SELECT NULL AND 1 AS and_con_verdadero,
       NULL AND 0 AS and_con_falso,
       NULL OR 1  AS or_con_verdadero,
       NULL OR 0  AS or_con_falso;
```

Resultado:

```
+-------------------+---------------+------------------+--------------+
| and_con_verdadero | and_con_falso | or_con_verdadero | or_con_falso |
+-------------------+---------------+------------------+--------------+
|              NULL |             0 |                1 |         NULL |
+-------------------+---------------+------------------+--------------+
```

- Con `AND`, un desconocido no llega nunca a verdadero. Si el otro lado es falso, el resultado es falso, porque ya falla uno. Si es verdadero, se queda en desconocido.
- Con `OR`, si el otro lado es verdadero, el resultado es verdadero: basta con uno. Si es falso, se queda en desconocido.

Por eso funciona `provincia <> 'Zaragoza' OR provincia IS NULL`. Para Sara, el primer lado es desconocido y el segundo es verdadero: el `OR` da verdadero, y Sara pasa.

### Ejercicios del apartado

- **E5.** Clientes dados de alta en 2026 (usa `BETWEEN` con fechas literales en formato `'AAAA-MM-DD'`).
- **E6.** Productos de la categoría Periféricos que cuesten entre 20 y 80 euros.
- **E7.** Clientes cuyo email NO termina en `@example.org`. Con estos datos no sale ninguna fila: Workbench enseña la rejilla vacía. Comprueba que tu consulta da ese resultado y explica en una línea por qué es el correcto.
- **E8.** Predice cuántas filas devuelve `SELECT nombre FROM clientes WHERE provincia <> 'Huesca';` con nuestros datos. Ejecútala, comprueba tu predicción y explica el resultado.
- **E9.** Escribe la consulta que devuelve los clientes que no son de Huesca, contando también a los de provincia desconocida.

---

<div style="page-break-before: always;"></div>

## Apartado 3. Ordenar y limitar: ORDER BY y LIMIT

Sin `ORDER BY`, el orden de las filas **no está garantizado** — que hoy salgan ordenadas por id es casualidad de implementación, no un contrato. Si el orden importa, se declara.

Si no pides un orden, MySQL devuelve las filas en el que le resulta más cómodo. En el apartado 4 verás un resultado que sale en otro orden sin que nadie lo haya pedido.

```sql
-- Los 3 productos más caros
SELECT nombre, precio
FROM productos
ORDER BY precio DESC
LIMIT 3;
```

Resultado:

```
+----------------------+--------+
| nombre               | precio |
+----------------------+--------+
| Monitor 27" QHD      | 249.00 |
| Teclado mecánico 60% |  79.90 |
| Webcam 1080p         |  45.00 |
+----------------------+--------+
```

**Lo nuevo de la consulta.**

- `ORDER BY precio` ordena las filas por el valor de la columna `precio`.
- `DESC` es «descendente»: de mayor a menor. Su contrario es `ASC`, «ascendente», que es lo que se aplica si no escribes ninguno: `ORDER BY precio` y `ORDER BY precio ASC` son lo mismo.
- `LIMIT 3` se queda con las tres primeras filas **del resultado ya ordenado**.

«De menor a mayor» depende del tipo: en los números, del más pequeño al más grande; en las fechas, de la más antigua a la más reciente; en los textos, por orden alfabético, sin distinguir mayúsculas ni tildes (apartado 2).

`ORDER BY` admite varias claves, cada una con su sentido:

```sql
SELECT nombre, provincia, alta
FROM clientes
ORDER BY provincia ASC, alta DESC;
```

Resultado:

```
+--------------+-----------+------------+
| nombre       | provincia | alta       |
+--------------+-----------+------------+
| Sara Osuna   | NULL      | 2026-01-15 |
| Marc Ferrer  | Huesca    | 2025-06-22 |
| Ana Peralta  | Teruel    | 2026-05-30 |
| Raúl Domingo | Zaragoza  | 2026-02-01 |
| Lucía Aranda | Zaragoza  | 2025-03-10 |
+--------------+-----------+------------+
```

Ordena por provincia y, dentro de cada provincia, del cliente más reciente al más antiguo. Los NULL de ordenación van, en MySQL, antes que cualquier valor en ASC (Sara saldrá la primera).

En `DESC` pasa lo contrario: los NULL van los últimos.

```sql
SELECT nombre, provincia
FROM clientes
ORDER BY provincia DESC, nombre;
```

Resultado:

```
+--------------+-----------+
| nombre       | provincia |
+--------------+-----------+
| Lucía Aranda | Zaragoza  |
| Raúl Domingo | Zaragoza  |
| Ana Peralta  | Teruel    |
| Marc Ferrer  | Huesca    |
| Sara Osuna   | NULL      |
+--------------+-----------+
```

Las provincias salen en orden alfabético al revés y Sara, sin provincia, cierra la lista. La segunda clave, `nombre`, no lleva `DESC`: dentro de Zaragoza, Lucía va antes que Raúl.

También se puede ordenar por una columna calculada, nombrándola por su alias:

```sql
SELECT nombre,
       ROUND(precio * 1.21, 2) AS con_iva
FROM productos
ORDER BY con_iva DESC;
```

Resultado:

```
+----------------------+---------+
| nombre               | con_iva |
+----------------------+---------+
| Monitor 27" QHD      |  301.29 |
| Teclado mecánico 60% |   96.68 |
| Webcam 1080p         |   54.45 |
| Hub USB-C 7 puertos  |   42.35 |
| Ratón inalámbrico    |   29.65 |
| Alfombrilla XL       |   12.09 |
+----------------------+---------+
```

El alias vale en el `ORDER BY`, pero no en el `WHERE`: `WHERE con_iva > 50` responde `ERROR 1054: Unknown column 'con_iva' in 'where clause'`, y hay que repetir la expresión (`WHERE precio * 1.21 > 50`). El porqué lo verás en el apartado 6, con el orden en que se evalúa una consulta.

`LIMIT n` corta el resultado a n filas; `LIMIT n OFFSET m` salta las m primeras y devuelve las n siguientes. Este segundo formato es la base de la **paginación** que implementaréis en la web ("mostrando resultados 21–40"):

```sql
-- Página 2 del catálogo, a 2 productos por página, ordenado por nombre
SELECT nombre, precio
FROM productos
ORDER BY nombre
LIMIT 2 OFFSET 2;
```

Resultado:

```
+-------------------+--------+
| nombre            | precio |
+-------------------+--------+
| Monitor 27" QHD   | 249.00 |
| Ratón inalámbrico |  24.50 |
+-------------------+--------+
```

La cuenta es siempre la misma: para la página *p*, con *t* filas por página, `LIMIT t OFFSET (p − 1) × t`. Y para que las páginas no bailen de una ejecución a otra: si dos filas empatan en la clave de ordenación, el orden entre ellas no está garantizado; añade una segunda clave que desempate, como `ORDER BY precio, id`.

Aplícala al ejemplo: página 2 con 2 productos por página, (2 − 1) × 2 = 2, así que `OFFSET 2`. Por orden alfabético los productos son Alfombrilla XL, Hub USB-C 7 puertos, Monitor 27" QHD, Ratón inalámbrico, Teclado mecánico 60% y Webcam 1080p: se saltan los dos primeros y salen los dos siguientes.

Aviso importante: `LIMIT` sin `ORDER BY` es una lotería — "dame 3 productos cualesquiera". Casi siempre que escribas LIMIT, debe haber un ORDER BY delante.

**El orden en que se escriben las cláusulas.** Cada parte de una consulta que empieza por una palabra clave se llama **cláusula**. Hasta aquí conoces cinco, y se escriben siempre en este orden:

```
SELECT → FROM → WHERE → ORDER BY → LIMIT
```

Las dos primeras hacen falta siempre que lees de una tabla; las otras tres, solo cuando las necesitas, y sin cambiarlas de sitio:

```sql
-- Clientes con provincia conocida: los tres primeros por orden alfabético
SELECT nombre, provincia
FROM clientes
WHERE provincia IS NOT NULL
ORDER BY nombre
LIMIT 3;
```

Resultado:

```
+--------------+-----------+
| nombre       | provincia |
+--------------+-----------+
| Ana Peralta  | Teruel    |
| Lucía Aranda | Zaragoza  |
| Marc Ferrer  | Huesca    |
+--------------+-----------+
```

El `WHERE` deja fuera a Sara: quedan cuatro clientes. El `ORDER BY` los pone por orden alfabético: Ana, Lucía, Marc y Raúl. El `LIMIT` se queda con los tres primeros.

Si cambias el orden (un `ORDER BY` antes del `WHERE`, por ejemplo), MySQL responde con un error de sintaxis, el `ERROR 1064`. En el apartado 6 llegarán dos cláusulas más, que van entre el `WHERE` y el `ORDER BY`.

### Ejercicios del apartado

- **E10.** Los 2 clientes más antiguos de la tienda (nombre y fecha de alta).
- **E11.** Catálogo completo ordenado por categoría alfabéticamente y, dentro de cada categoría, del más barato al más caro.
- **E12.** La "página 3" de un listado de productos ordenado por precio ascendente, con páginas de 2 productos. ¿Qué productos salen con nuestros datos?
- **E13.** ¿Por qué `SELECT nombre FROM productos LIMIT 1` no es una forma fiable de obtener "el primer producto"? Responde en 2-3 líneas.

---

<div style="page-break-before: always;"></div>

## Apartado 4. Funciones sobre filas: cadenas, números y fechas

Además de operadores, SQL trae funciones que transforman el valor de cada fila. No colapsan filas (eso son los agregados del apartado 5): entran n filas, salen n filas transformadas.

Una **función** es una operación ya hecha, con nombre. Se escribe el nombre y, entre paréntesis, los valores que necesita, separados por comas: sus **argumentos**. La función calcula y **devuelve** un resultado. Ya has usado una: en `ROUND(precio * 1.21, 2)`, los argumentos son `precio * 1.21` y `2`, y lo que devuelve es el número redondeado.

Las funciones de este apartado se calculan **una vez por cada fila**. Eso quiere decir «no colapsan»: no juntan varias filas en una.

### Cadenas

```sql
SELECT UPPER(nombre)                    AS mayusculas,
       LENGTH(email)                    AS longitud_email,
       CONCAT(nombre, ' <', email, '>') AS destinatario,
       SUBSTRING(email, 1, 4)           AS inicio_email
FROM clientes;
```

Resultado:

```
+--------------+----------------+----------------------------------+--------------+
| mayusculas   | longitud_email | destinatario                     | inicio_email |
+--------------+----------------+----------------------------------+--------------+
| LUCÍA ARANDA |             17 | Lucía Aranda <lucia@example.org> | luci         |
| MARC FERRER  |             16 | Marc Ferrer <marc@example.org>   | marc         |
| SARA OSUNA   |             16 | Sara Osuna <sara@example.org>    | sara         |
| RAÚL DOMINGO |             16 | Raúl Domingo <raul@example.org>  | raul         |
| ANA PERALTA  |             15 | Ana Peralta <ana@example.org>    | ana@         |
+--------------+----------------+----------------------------------+--------------+
```

Qué hace cada una, leída en la primera fila:

| Función | Qué hace | En la fila de Lucía |
|---|---|---|
| `UPPER(texto)` | Devuelve el texto en mayúsculas (`LOWER` lo pasa a minúsculas) | `LUCÍA ARANDA` |
| `LENGTH(texto)` | Devuelve la longitud del texto (con una sorpresa que verás justo debajo) | `17` |
| `CONCAT(a, b, …)` | Une en un solo texto todos los valores que le pases, en orden. Los trozos fijos van entre comillas simples | `Lucía Aranda <lucia@example.org>` |
| `SUBSTRING(texto, desde, cuántos)` | Devuelve un trozo del texto: empieza en la posición `desde` (la primera letra es la **1**, no la 0) y toma `cuántos` caracteres. Sin el tercer valor, llega hasta el final | `luci` |

Una sorpresa de `LENGTH`: cuenta **bytes**, no letras, y las vocales con tilde y la ñ ocupan dos. Para contar caracteres está `CHAR_LENGTH`:

```sql
SELECT nombre,
       LENGTH(nombre)      AS bytes,
       CHAR_LENGTH(nombre) AS caracteres
FROM clientes;
```

Resultado:

```
+--------------+-------+------------+
| nombre       | bytes | caracteres |
+--------------+-------+------------+
| Lucía Aranda |    13 |         12 |
| Marc Ferrer  |    11 |         11 |
| Sara Osuna   |    10 |         10 |
| Raúl Domingo |    13 |         12 |
| Ana Peralta  |    11 |         11 |
+--------------+-------+------------+
```

`CONCAT` merece atención por su comportamiento con NULL: si cualquier argumento es NULL, el resultado entero es NULL. `CONCAT('Provincia: ', provincia)` devuelve NULL para Sara, no "Provincia: ". Para dar un valor por defecto existe `COALESCE`, que devuelve el primer argumento no nulo:

```sql
SELECT nombre,
       COALESCE(provincia, 'Sin provincia') AS provincia_mostrable
FROM clientes;
```

Resultado:

```
+--------------+---------------------+
| nombre       | provincia_mostrable |
+--------------+---------------------+
| Lucía Aranda | Zaragoza            |
| Marc Ferrer  | Huesca              |
| Sara Osuna   | Sin provincia       |
| Raúl Domingo | Zaragoza            |
| Ana Peralta  | Teruel              |
+--------------+---------------------+
```

`COALESCE` es de las funciones más usadas en aplicaciones reales: es la traducción de "si no hay dato, muestra esto".

Un detalle más de `CONCAT`: admite números además de textos. `CONCAT('Quedan ', 12)` devuelve `Quedan 12`.

Dos funciones más, para trocear un texto por un separador. `LOCATE(busca, texto)` devuelve la posición en la que aparece lo buscado (0 si no está), y `SUBSTRING_INDEX(texto, separador, n)` devuelve lo que hay antes del separador número *n*; con *n* negativo cuenta desde el final y devuelve lo que hay después:

```sql
SELECT email,
       LOCATE('@', email)              AS posicion_arroba,
       SUBSTRING_INDEX(email, '@', -1) AS dominio
FROM clientes;
```

Resultado:

```
+-------------------+-----------------+-------------+
| email             | posicion_arroba | dominio     |
+-------------------+-----------------+-------------+
| ana@example.org   |               4 | example.org |
| lucia@example.org |               6 | example.org |
| marc@example.org  |               5 | example.org |
| raul@example.org  |               5 | example.org |
| sara@example.org  |               5 | example.org |
+-------------------+-----------------+-------------+
```

**Cómo se lee.** En `lucia@example.org` la arroba es el sexto carácter, y eso devuelve `LOCATE`: 6. En el correo de Ana devuelve 4. En `SUBSTRING_INDEX(email, '@', -1)` el número es negativo: cuenta desde el final y se queda con lo que hay después de la última arroba.

**Fíjate en el orden de las filas.** Ana sale la primera, y en las consultas sin `ORDER BY` de antes salía la última. Nadie lo ha pedido. Es lo que avisaba el apartado 3: aquí a MySQL le ha resultado más cómodo recorrer los correos por orden alfabético (el porqué tiene que ver con los índices del apartado 10). Las cinco filas están, así que el resultado es correcto; con lo que no puedes contar es con un orden que no has pedido.

Con un número **positivo**, `SUBSTRING_INDEX` cuenta desde el principio y devuelve lo que hay **antes** del separador. En los nombres de los clientes, el separador es el espacio:

```sql
SELECT nombre,
       SUBSTRING_INDEX(nombre, ' ', 1)               AS nombre_de_pila,
       SUBSTRING_INDEX(nombre, ' ', -1)              AS apellido,
       CHAR_LENGTH(SUBSTRING_INDEX(nombre, ' ', 1))  AS letras_del_nombre
FROM clientes;
```

Resultado:

```
+--------------+----------------+----------+-------------------+
| nombre       | nombre_de_pila | apellido | letras_del_nombre |
+--------------+----------------+----------+-------------------+
| Lucía Aranda | Lucía          | Aranda   |                 5 |
| Marc Ferrer  | Marc           | Ferrer   |                 4 |
| Sara Osuna   | Sara           | Osuna    |                 4 |
| Raúl Domingo | Raúl           | Domingo  |                 4 |
| Ana Peralta  | Ana            | Peralta  |                 3 |
+--------------+----------------+----------+-------------------+
```

- Con `1`, lo que hay antes del primer espacio: el nombre de pila. Con `-1`, lo que hay después del último: el apellido.
- La última columna tiene **una función dentro de otra**. Primero se calcula la de dentro, que devuelve `Lucía`; ese resultado es el argumento de la de fuera, `CHAR_LENGTH`, que cuenta sus letras: 5.

### Números

```sql
SELECT nombre,
       ROUND(precio * 1.21, 2) AS con_iva,     -- redondea
       FLOOR(precio)           AS truncado,    -- hacia abajo
       CEIL(precio)            AS techo        -- hacia arriba
FROM productos;
```

Resultado:

```
+----------------------+---------+----------+-------+
| nombre               | con_iva | truncado | techo |
+----------------------+---------+----------+-------+
| Teclado mecánico 60% |   96.68 |       79 |    80 |
| Ratón inalámbrico    |   29.65 |       24 |    25 |
| Monitor 27" QHD      |  301.29 |      249 |   249 |
| Hub USB-C 7 puertos  |   42.35 |       35 |    35 |
| Alfombrilla XL       |   12.09 |        9 |    10 |
| Webcam 1080p         |   54.45 |       45 |    45 |
+----------------------+---------+----------+-------+
```

Las tres funciones quitan decimales, cada una a su manera:

- `ROUND(valor, 2)` redondea a dos decimales, como en el apartado 1.
- `FLOOR(valor)` devuelve el entero que queda **por debajo**; por eso su columna se llama `truncado`.
- `CEIL(valor)` devuelve el entero que queda **por encima**.

El teclado cuesta 79,90: por debajo está el 79 y por encima, el 80. El monitor, 249,00, ya es entero: las dos devuelven 249.

El segundo argumento de `ROUND` es el número de decimales. Si no lo escribes, redondea al entero más cercano:

```sql
SELECT nombre,
       precio,
       ROUND(precio)    AS sin_decimales,
       ROUND(precio, 1) AS un_decimal
FROM productos;
```

Resultado:

```
+----------------------+--------+---------------+------------+
| nombre               | precio | sin_decimales | un_decimal |
+----------------------+--------+---------------+------------+
| Teclado mecánico 60% |  79.90 |            80 |       79.9 |
| Ratón inalámbrico    |  24.50 |            25 |       24.5 |
| Monitor 27" QHD      | 249.00 |           249 |      249.0 |
| Hub USB-C 7 puertos  |  35.00 |            35 |       35.0 |
| Alfombrilla XL       |   9.99 |            10 |       10.0 |
| Webcam 1080p         |  45.00 |            45 |       45.0 |
+----------------------+--------+---------------+------------+
```

El ratón, 24,50, está justo entre 24 y 25: `ROUND` sube al 25. La alfombrilla, 9,99, pasa a 10; con un decimal sale `10.0`, que es el mismo valor con el decimal que has pedido.

### Fechas

```sql
SELECT nombre,
       alta,
       YEAR(alta)                      AS anio_alta,
       DATEDIFF(CURDATE(), alta)       AS dias_como_cliente,
       DATE_ADD(alta, INTERVAL 1 YEAR) AS primer_aniversario
FROM clientes;
```

Resultado el 20/11/2026 (lo que se calcula con `CURDATE()` cambia cada día):

```
+--------------+------------+-----------+-------------------+--------------------+
| nombre       | alta       | anio_alta | dias_como_cliente | primer_aniversario |
+--------------+------------+-----------+-------------------+--------------------+
| Lucía Aranda | 2025-03-10 |      2025 |               620 | 2026-03-10         |
| Marc Ferrer  | 2025-06-22 |      2025 |               516 | 2026-06-22         |
| Sara Osuna   | 2026-01-15 |      2026 |               309 | 2027-01-15         |
| Raúl Domingo | 2026-02-01 |      2026 |               292 | 2027-02-01         |
| Ana Peralta  | 2026-05-30 |      2026 |               174 | 2027-05-30         |
+--------------+------------+-----------+-------------------+--------------------+
```

**Lo nuevo de la consulta.**

- `YEAR(alta)` devuelve el año de una fecha, como número.
- `CURDATE()` devuelve la fecha de hoy. No lleva argumentos, pero los paréntesis se escriben igual.
- `DATEDIFF(fecha1, fecha2)` devuelve los días que van de la segunda fecha a la primera. **La más reciente va primero.**
- `DATE_ADD(fecha, INTERVAL 1 YEAR)` le suma un año a la fecha. Detrás de `INTERVAL` van una cantidad y una unidad: `DAY`, `MONTH` o `YEAR`.

En la fila de Lucía: alta el 10/03/2025, año 2025, 620 días hasta el 20/11/2026, y un año después del alta es el 10/03/2026.

Si escribes las fechas de `DATEDIFF` en el otro orden no da error: da el mismo número en negativo.

```sql
SELECT DATEDIFF('2026-11-20', '2025-03-10') AS reciente_primero,
       DATEDIFF('2025-03-10', '2026-11-20') AS al_reves;
```

Resultado:

```
+------------------+----------+
| reciente_primero | al_reves |
+------------------+----------+
|              620 |     -620 |
+------------------+----------+
```

Y `DATE_ADD` con otras unidades, sobre las fechas de los pedidos:

```sql
SELECT fecha,
       DATE_ADD(fecha, INTERVAL 15 DAY)  AS mas_15_dias,
       DATE_ADD(fecha, INTERVAL 1 MONTH) AS mas_un_mes
FROM pedidos;
```

Resultado:

```
+------------+-------------+------------+
| fecha      | mas_15_dias | mas_un_mes |
+------------+-------------+------------+
| 2026-04-02 | 2026-04-17  | 2026-05-02 |
| 2026-06-15 | 2026-06-30  | 2026-07-15 |
| 2026-05-20 | 2026-06-04  | 2026-06-20 |
| 2026-06-28 | 2026-07-13  | 2026-07-28 |
+------------+-------------+------------+
```

Quince días después del 02/04 es el 17/04. Un mes después es el 02/05: `MONTH` no suma 30 días, cambia el mes y deja el día.

`MONTH(fecha)` y `DAY(fecha)` hacen con el mes y el día lo que `YEAR` hace con el año. `DATEDIFF` da días. Para contar **unidades completas** entre dos fechas —meses cumplidos, años cumplidos— está `TIMESTAMPDIFF(unidad, desde, hasta)`. Aquí, los meses completos que habrá cumplido cada pedido el último día de 2026, junto a los días, para comparar:

```sql
SELECT id,
       fecha,
       TIMESTAMPDIFF(MONTH, fecha, '2026-12-31') AS meses_completos,
       DATEDIFF('2026-12-31', fecha)             AS dias
FROM pedidos;
```

Resultado:

```
+----+------------+-----------------+------+
| id | fecha      | meses_completos | dias |
+----+------------+-----------------+------+
|  1 | 2026-04-02 |               8 |  273 |
|  2 | 2026-06-15 |               6 |  199 |
|  3 | 2026-05-20 |               7 |  225 |
|  4 | 2026-06-28 |               6 |  186 |
+----+------------+-----------------+------+
```

Lee la primera fila. El pedido es del 02/04/2026: el 02/12 cumple ocho meses y el noveno no llega hasta el 02/01/2027. El 31/12 lleva ocho completos.

**Cuidado con el orden de las fechas.** Las dos líneas de la consulta llevan las mismas fechas, colocadas al revés. `TIMESTAMPDIFF(unidad, desde, hasta)` quiere primero la más antigua; `DATEDIFF(hasta, desde)`, la más reciente. Son dos funciones con costumbres distintas: compruébalo siempre con una fecha conocida.

La tentación es calcular los años dividiendo los días entre 365, o restando los años de las dos fechas. Ninguna de las dos cuenta años **cumplidos**. Pruébalo con el día anterior a un primer aniversario:

```sql
SELECT TIMESTAMPDIFF(YEAR, '2025-03-10', '2026-03-09') AS anios_completos,
       DATEDIFF('2026-03-09', '2025-03-10') / 365      AS dias_entre_365,
       YEAR('2026-03-09') - YEAR('2025-03-10')         AS resta_de_anios;
```

Resultado:

```
+-----------------+----------------+----------------+
| anios_completos | dias_entre_365 | resta_de_anios |
+-----------------+----------------+----------------+
|               0 |         0.9973 |              1 |
+-----------------+----------------+----------------+
```

Todavía no ha pasado un año, y solo `TIMESTAMPDIFF` lo dice: la división da casi 1 y la resta da 1.

Las funciones de fecha varían entre SGBD más que ninguna otra parte del SQL. Concepto estable, sintaxis a consultar en el manual del SGBD que toque.

**Funciones en el `WHERE` y en el `ORDER BY`.** Una función puede ir en cualquier sitio donde iría un valor, también en una condición:

```sql
-- Clientes cuyo nombre tiene más de 10 letras, del más largo al más corto
SELECT nombre,
       CHAR_LENGTH(nombre) AS letras
FROM clientes
WHERE CHAR_LENGTH(nombre) > 10
ORDER BY letras DESC, nombre;
```

Resultado:

```
+--------------+--------+
| nombre       | letras |
+--------------+--------+
| Lucía Aranda |     12 |
| Raúl Domingo |     12 |
| Ana Peralta  |     11 |
| Marc Ferrer  |     11 |
+--------------+--------+
```

El `WHERE` calcula `CHAR_LENGTH(nombre)` en cada fila y deja pasar las que dan más de 10: Sara Osuna, con 10 letras, se queda fuera. La función está escrita dos veces porque el alias `letras` no vale en el `WHERE`; en el `ORDER BY`, sí (apartado 3).

Un matiz de rendimiento: aplicar funciones a una columna **dentro del WHERE** (`WHERE YEAR(alta) = 2026`) impide al SGBD usar índices sobre esa columna. La versión eficiente es el rango: `WHERE alta BETWEEN '2026-01-01' AND '2026-12-31'`. De momento, quédate con la idea; la desarrollaremos en el apartado 10 de esta misma unidad, con una tabla lo bastante grande como para *medir* la diferencia.

Por si no lo recuerdas de la UD1: un **índice** es una estructura ordenada que el gestor guarda aparte de la tabla para encontrar filas sin leerlas todas.

### Ejercicios del apartado

- **E14.** Genera para cada cliente una columna `usuario` con la parte de su email anterior a la arroba, en mayúsculas (pista: `SUBSTRING_INDEX` o `SUBSTRING` + `LOCATE`).
- **E15.** Listado de clientes con su provincia, mostrando el texto `'(desconocida)'` cuando sea NULL.
- **E16.** Para cada pedido, su fecha y cuántos días han pasado desde entonces hasta hoy.
- **E17.** Reescribe `WHERE YEAR(alta) = 2025` como un rango con BETWEEN y explica en dos líneas por qué la segunda forma es preferible.

---

<div style="page-break-before: always;"></div>

## Apartado 5. Funciones de agregado: resumir muchas filas en una

Las funciones de agregado colapsan un conjunto de filas en un único valor:

```sql
SELECT COUNT(*)      AS total_productos,
       AVG(precio)   AS precio_medio,
       MIN(precio)   AS mas_barato,
       MAX(precio)   AS mas_caro,
       SUM(stock)    AS unidades_en_almacen
FROM productos;
```

Resultado:

```
+-----------------+--------------+------------+----------+---------------------+
| total_productos | precio_medio | mas_barato | mas_caro | unidades_en_almacen |
+-----------------+--------------+------------+----------+---------------------+
|               6 |    73.898333 |       9.99 |   249.00 |                 125 |
+-----------------+--------------+------------+----------+---------------------+
```

**Cómo se lee.** Cada función recorre las seis filas de `productos` y devuelve un solo valor:

- `COUNT(*)` cuenta las filas: 6.
- `AVG(precio)` calcula la media: suma los seis precios, 443,39, y divide entre 6.
- `MIN(precio)` y `MAX(precio)` devuelven el menor y el mayor: 9,99 y 249,00.
- `SUM(stock)` suma: 12 + 40 + 5 + 0 + 60 + 8 = 125.

La media sale con seis decimales porque es una división, y MySQL da las divisiones con cuatro decimales más que el dato (lo viste en el apartado 1 con `7 / 2`). Para dejarla en dos se redondea; lo harás un poco más abajo.

A una consulta que usa estas funciones se la llama **consulta resumen**: no devuelve las filas, devuelve un resumen de ellas.

Cuatro matices:

1. **`COUNT(*)` cuenta filas; `COUNT(columna)` cuenta filas donde esa columna no es NULL.** Con nuestros datos, `COUNT(*)` sobre clientes da 5 y `COUNT(provincia)` da 4. Son preguntas distintas: "¿cuántos clientes hay?" vs. "¿de cuántos clientes conocemos la provincia?".
2. **Los agregados ignoran los NULL** (salvo `COUNT(*)`). Si en una columna hay tres filas con los valores 4, NULL y 5, `AVG` da 4,5 (9 entre 2) y no 3 (9 entre 3): promedia solo los valores que existen — que puede ser lo que quieres o no, pero tienes que saberlo.
3. **`COUNT(DISTINCT columna)`** cuenta valores distintos: `COUNT(DISTINCT provincia)` da 3 (los NULL no cuentan aquí).
4. **Sin filas no hay cero.** Cuando ninguna fila pasa el filtro, `COUNT` devuelve 0, pero `SUM`, `AVG`, `MIN` y `MAX` devuelven NULL: no hay nada que sumar. La tienda no vende cables:

```sql
SELECT COUNT(*)    AS cuantos,
       SUM(stock)  AS unidades,
       MAX(precio) AS mas_caro
FROM productos
WHERE categoria = 'Cables';
```

Resultado:

```
+---------+----------+----------+
| cuantos | unidades | mas_caro |
+---------+----------+----------+
|       0 | NULL     | NULL     |
+---------+----------+----------+
```

Si lo que necesitas es un 0, se lo pides tú con la función del apartado 4: `COALESCE(SUM(stock), 0)`.

**El filtro va antes que el resumen.** Si la consulta lleva `WHERE`, primero se eligen las filas y después se resumen solo esas. En la consulta de arriba no pasaba ninguna. En esta pasan tres:

```sql
SELECT COUNT(*)    AS cuantos,
       SUM(stock)  AS unidades,
       MAX(precio) AS mas_caro
FROM productos
WHERE categoria = 'Periféricos';
```

Resultado:

```
+---------+----------+----------+
| cuantos | unidades | mas_caro |
+---------+----------+----------+
|       3 |       60 |    79.90 |
+---------+----------+----------+
```

Los tres periféricos tienen 12, 40 y 8 unidades: 60. El más caro de los tres es el teclado.

`MIN` y `MAX` no son solo para números. Con textos devuelven el primero y el último por orden alfabético; con fechas, la más antigua y la más reciente:

```sql
SELECT MIN(provincia) AS primera_provincia,
       MAX(provincia) AS ultima_provincia,
       MIN(alta)      AS primera_alta,
       MAX(alta)      AS ultima_alta
FROM clientes;
```

Resultado:

```
+-------------------+------------------+--------------+-------------+
| primera_provincia | ultima_provincia | primera_alta | ultima_alta |
+-------------------+------------------+--------------+-------------+
| Huesca            | Zaragoza         | 2025-03-10   | 2026-05-30  |
+-------------------+------------------+--------------+-------------+
```

Fíjate en la primera columna. Sara no tiene provincia y, al ordenar, su NULL salía el primero (apartado 3). Aquí no cuenta: `MIN` ignora los NULL, como dice el matiz 2, y devuelve Huesca.

Dentro del paréntesis de un agregado puede ir una cuenta, no solo una columna. Y el agregado entero puede ir dentro de otra función, como `ROUND`:

```sql
SELECT AVG(precio * 1.21)           AS sin_redondear,
       ROUND(AVG(precio * 1.21), 2) AS precio_medio_con_iva
FROM productos;
```

Resultado:

```
+---------------+----------------------+
| sin_redondear | precio_medio_con_iva |
+---------------+----------------------+
|   89.41698333 |                89.42 |
+---------------+----------------------+
```

`AVG(precio * 1.21)` calcula primero el precio con IVA de cada producto y después hace la media de los seis. `ROUND(…, 2)` recibe esa media y la deja en dos decimales: una función dentro de otra, como en el apartado 4.

Y una regla sintáctica sin excepciones: **no se puede usar un agregado en el WHERE** (`WHERE COUNT(*) > 3` es error siempre). El WHERE se evalúa fila a fila, antes de que exista ningún recuento. Para filtrar sobre agregados está el HAVING del apartado siguiente.

Y una tentación: pedir, junto al agregado, una columna normal. `SELECT nombre, MAX(precio) FROM productos;` parece que pregunta por el nombre del producto más caro, y lo que responde MySQL es `ERROR 1140`: el agregado ha reducido las seis filas a una, y «el nombre» de seis productos no es ninguno. Cómo se pregunta de verdad por el más caro lo verás en el apartado 8.

### Ejercicios del apartado

- **E18.** ¿Cuánto dinero vale todo el stock de la tienda? (una sola cifra)
- **E19.** ¿Cuántos clientes tienen provincia registrada y cuántas provincias distintas hay? (una consulta, dos columnas)
- **E20.** Precio medio de los productos de la categoría Periféricos.
- **E21.** Sin ejecutarla: ¿qué error da `SELECT nombre FROM productos WHERE precio > AVG(precio);` y por qué? ¿Cómo se resuelve lo que intenta hacer? (adelanto del apartado 8 — inténtalo)

---

<div style="page-break-before: always;"></div>

## Apartado 6. Agrupar: GROUP BY y HAVING

`GROUP BY` parte la tabla en grupos y aplica los agregados **a cada grupo**:

```sql
-- ¿Cuántos productos y qué precio medio tiene cada categoría?
SELECT categoria,
       COUNT(*)              AS num_productos,
       ROUND(AVG(precio), 2) AS precio_medio
FROM productos
GROUP BY categoria;
```

Resultado:

```
+-------------+---------------+--------------+
| categoria   | num_productos | precio_medio |
+-------------+---------------+--------------+
| Periféricos |             3 |        49.80 |
| Monitores   |             1 |       249.00 |
| Accesorios  |             2 |        22.50 |
+-------------+---------------+--------------+
```

Visualiza lo que ocurre: el SGBD reparte las 6 filas en 3 montones (Periféricos, Monitores, Accesorios) y ejecuta los agregados dentro de cada montón. El resultado tiene una fila por grupo.

Haz la cuenta de un montón. En «Periféricos» hay tres productos, de 79,90, 24,50 y 45,00: suman 149,40, y entre 3 da 49,80. En «Accesorios» hay dos, de 35,00 y 9,99: la media es 22,495, y `ROUND` la deja en 22,50.

`GROUP BY` se escribe detrás del `FROM` (y detrás del `WHERE`, si lo hay). La columna por la que agrupas se pone también en el `SELECT`, para saber de qué grupo es cada fila del resultado.

Se puede agrupar por más de una columna: cada **combinación** distinta de valores forma un grupo.

```sql
-- ¿Cuántos clientes de cada provincia se dieron de alta cada año?
SELECT provincia,
       YEAR(alta) AS anio_alta,
       COUNT(*)   AS num_clientes
FROM clientes
GROUP BY provincia, YEAR(alta);
```

Resultado:

```
+-----------+-----------+--------------+
| provincia | anio_alta | num_clientes |
+-----------+-----------+--------------+
| Zaragoza  |      2025 |            1 |
| Huesca    |      2025 |            1 |
| NULL      |      2026 |            1 |
| Zaragoza  |      2026 |            1 |
| Teruel    |      2026 |            1 |
+-----------+-----------+--------------+
```

Zaragoza, que agrupando solo por provincia sería un montón de dos clientes, se parte en dos montones de uno. Y fíjate en Sara: al agrupar, los NULL **sí** se juntan entre sí y forman su propio grupo, al revés de lo que pasaba en las comparaciones del apartado 2.

`YEAR(alta)` está escrito dos veces, en el `SELECT` y en el `GROUP BY`: se puede agrupar por lo que devuelve una función, y entonces forman grupo las filas que dan el mismo resultado.

**Regla de oro:** en un SELECT con `GROUP BY`, cada columna que aparezca fuera de una función de agregado debe estar en el `GROUP BY`. Si escribes `SELECT categoria, nombre, COUNT(*) ... GROUP BY categoria`, la pregunta "¿qué nombre?" no tiene respuesta: en el montón "Periféricos" hay tres nombres. MySQL, con el modo `only_full_group_by` activado (así viene instalado, y es el de nuestras máquinas), te dará error; sin ese modo devuelve un nombre arbitrario, que es peor porque parece funcionar.

Un **modo** es un ajuste del servidor que cambia cómo responde MySQL ante ciertas consultas.

### Filtrar grupos: HAVING

```sql
-- Categorías con al menos 2 productos
SELECT categoria, COUNT(*) AS num_productos
FROM productos
GROUP BY categoria
HAVING COUNT(*) >= 2;
```

Resultado:

```
+-------------+---------------+
| categoria   | num_productos |
+-------------+---------------+
| Periféricos |             3 |
| Accesorios  |             2 |
+-------------+---------------+
```

«Monitores» tiene un solo producto y no pasa la condición. `HAVING` se escribe detrás del `GROUP BY`, y su condición lleva un agregado: se comprueba una vez por cada grupo, no por cada fila.

La distinción que tienes que tener clara: **`WHERE` filtra filas antes de agrupar; `HAVING` filtra grupos después de agrupar.** Pueden convivir, y el orden conceptual de evaluación es:

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

Este orden explica lo que viste en el apartado 3: el alias de una columna nace en el SELECT, así que el WHERE, que va antes, todavía no lo conoce, y el ORDER BY, que va después, sí.

No confundas este orden con el orden en que se **escribe** la consulta, que es otro y no cambia nunca. Completa la lista del apartado 3:

```
SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT
```

Se escribe empezando por el `SELECT`; se evalúa empezando por el `FROM`.

Una excepción que verás si lo pruebas: MySQL sí admite el alias en el `HAVING` y en el `GROUP BY`, aunque vayan antes que el `SELECT`. Es una comodidad de MySQL. No todos los gestores la tienen, y por eso estos apuntes repiten la expresión.

Ejemplo con los dos filtros, léelo siguiendo ese orden:

```sql
-- De los productos con stock, categorías cuyo precio medio supera 30 €
SELECT categoria, ROUND(AVG(precio), 2) AS precio_medio
FROM productos
WHERE stock > 0                  -- 1º: fuera los productos agotados (filas)
GROUP BY categoria               -- 2º: agrupo lo que queda
HAVING AVG(precio) > 30          -- 3º: fuera los grupos baratos
ORDER BY precio_medio DESC;      -- 4º: ordeno el resultado
```

Resultado:

```
+-------------+--------------+
| categoria   | precio_medio |
+-------------+--------------+
| Monitores   |       249.00 |
| Periféricos |        49.80 |
+-------------+--------------+
```

Para ver qué ha quitado cada filtro, ejecuta la misma consulta sin el `HAVING` y con un recuento:

```sql
SELECT categoria,
       COUNT(*)              AS con_stock,
       ROUND(AVG(precio), 2) AS precio_medio
FROM productos
WHERE stock > 0
GROUP BY categoria;
```

Resultado:

```
+-------------+-----------+--------------+
| categoria   | con_stock | precio_medio |
+-------------+-----------+--------------+
| Periféricos |         3 |        49.80 |
| Monitores   |         1 |       249.00 |
| Accesorios  |         1 |         9.99 |
+-------------+-----------+--------------+
```

El `WHERE` ha dejado fuera un accesorio, el que no tiene stock. Por eso en «Accesorios» queda un solo producto, la alfombrilla, y su media es 9,99. Esa media no llega a 30, y el `HAVING` quita el grupo entero. «Periféricos» (49,80) y «Monitores» (249,00) pasan.

Criterio de estilo: si un filtro no usa agregados, va en WHERE aunque HAVING "funcione". Es más eficiente (descarta filas antes de agrupar) y más claro.

### Ejercicios del apartado

- **E22.** Número de clientes por provincia, mostrando también el grupo de provincia desconocida.
- **E23.** Para cada pedido, cuántas líneas tiene y cuántas unidades totales suma (tabla `lineas_pedido`).
- **E24.** Categorías cuyo stock total supere las 20 unidades.
- **E25.** De los productos que cuestan menos de 100 €, precio máximo por categoría, pero solo de las categorías con más de un producto en ese rango. (Piensa qué va en WHERE y qué en HAVING antes de escribir.)
- **E26.** ¿Por qué `SELECT categoria, nombre, COUNT(*) FROM productos GROUP BY categoria;` es conceptualmente erróneo aunque algún SGBD lo ejecute? Explícalo en 3 líneas con el ejemplo del "montón".

---

<div style="page-break-before: always;"></div>

## Apartado 7. Consultas sobre varias tablas: JOIN

Aquí está el salto de nivel de la unidad. Los datos están repartidos entre tablas — eso lo decidisteis al normalizar en la UD3 — y `JOIN` los vuelve a reunir. **El JOIN es la clave ajena en acción**: si tu diagrama está bien hecho, los JOIN se escriben solos siguiendo las flechas.

### Apartado 7.1. INNER JOIN: solo lo que casa

```sql
-- Cada pedido con el nombre de su cliente
SELECT p.id, p.fecha, c.nombre
FROM pedidos p
INNER JOIN clientes c ON p.cliente_id = c.id;
```

Resultado:

```
+----+------------+--------------+
| id | fecha      | nombre       |
+----+------------+--------------+
|  1 | 2026-04-02 | Lucía Aranda |
|  2 | 2026-06-15 | Lucía Aranda |
|  3 | 2026-05-20 | Marc Ferrer  |
|  4 | 2026-06-28 | Raúl Domingo |
+----+------------+--------------+
```

Fíjate en los **alias de tabla** (`p`, `c`): obligatorios en este módulo en cuanto hay más de una tabla, porque `id` existe en ambas y sin prefijo la consulta es ambigua. El alias de tabla se escribe sin `AS` (lo admite, pero la costumbre es omitirlo). Y `JOIN` a secas significa lo mismo que `INNER JOIN`: lo encontrarás escrito de las dos maneras.

El mecanismo: para cada fila de `pedidos`, el SGBD busca las filas de `clientes` cuyo `id` coincide con su `cliente_id`, y produce una fila combinada por cada pareja. Las filas sin pareja **desaparecen**: Sara y Ana no salen porque no tienen pedidos. Con nuestros datos: 4 pedidos → 4 filas.

**Cómo se lee, pieza a pieza.**

- `FROM pedidos p` abre la tabla `pedidos` y le pone el alias `p`.
- `INNER JOIN clientes c` le junta la tabla `clientes`, con el alias `c`.
- `ON p.cliente_id = c.id` dice **cómo** se juntan: cada pedido, con el cliente cuyo `id` es igual a su `cliente_id`. Es la flecha `pedidos(cliente_id → clientes)` del apartado 0, escrita como condición.
- `p.id`, `c.nombre`: alias, punto, columna. Se lee «la columna `id` de `p`».

Para verlo, pide también las dos columnas que se comparan:

```sql
SELECT p.id,
       p.cliente_id,
       c.id AS id_del_cliente,
       c.nombre
FROM pedidos p
INNER JOIN clientes c ON p.cliente_id = c.id
ORDER BY p.id;
```

Resultado:

```
+----+------------+----------------+--------------+
| id | cliente_id | id_del_cliente | nombre       |
+----+------------+----------------+--------------+
|  1 |          1 |              1 | Lucía Aranda |
|  2 |          1 |              1 | Lucía Aranda |
|  3 |          2 |              2 | Marc Ferrer  |
|  4 |          4 |              4 | Raúl Domingo |
+----+------------+----------------+--------------+
```

En cada fila, `cliente_id` e `id_del_cliente` valen lo mismo: eso es casar. El pedido 3 tiene `cliente_id` 2, y el cliente 2 es Marc. Lucía sale dos veces porque dos pedidos apuntan a ella.

En un `INNER JOIN` da igual qué tabla escribas primero: `FROM clientes c INNER JOIN pedidos p ON p.cliente_id = c.id` devuelve las mismas cuatro filas. A esta unión, en la que solo entra lo que tiene pareja, los criterios de evaluación la llaman **composición interna**.

### Apartado 7.2. LEFT JOIN: conservar la tabla izquierda

```sql
-- TODOS los clientes, con sus pedidos si los tienen
SELECT c.nombre, p.id AS pedido, p.fecha
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id;
```

Resultado:

```
+--------------+--------+------------+
| nombre       | pedido | fecha      |
+--------------+--------+------------+
| Lucía Aranda |      2 | 2026-06-15 |
| Lucía Aranda |      1 | 2026-04-02 |
| Marc Ferrer  |      3 | 2026-05-20 |
| Sara Osuna   |   NULL | NULL       |
| Raúl Domingo |      4 | 2026-06-28 |
| Ana Peralta  |   NULL | NULL       |
+--------------+--------+------------+
```

Ahora salen 6 filas: los 4 pedidos con su cliente, más Sara y Ana con `pedido` y `fecha` a **NULL**. El LEFT JOIN promete: "todas las filas de la tabla izquierda saldrán, casen o no". (RIGHT JOIN es lo mismo conservando la derecha; en la práctica casi todo el mundo escribe LEFT y ordena las tablas para ello.)

La **tabla izquierda** es la que escribes antes de `LEFT JOIN`, aquí `clientes`. Con `LEFT` el orden sí importa: si empezaras por `pedidos`, la tabla que se conserva entera sería esa, y Sara y Ana no saldrían.

Los NULL de Sara y de Ana no están guardados en ninguna tabla. Los pone el `LEFT JOIN` para rellenar las columnas de `pedidos`, porque no hay pedido que poner. A esas filas las llamaremos **filas de relleno**.

La consulta no lleva `ORDER BY`, así que el orden de las filas no está garantizado: Lucía sale con el pedido 2 antes que con el 1, y es igual de correcto.

A esta unión, que conserva filas sin pareja, los criterios de evaluación la llaman **composición externa**. `LEFT JOIN` también se puede escribir `LEFT OUTER JOIN`: es lo mismo.

De esa promesa sale el patrón más útil del comercio real:

```sql
-- Clientes que NUNCA han comprado (para la campaña de reactivación)
SELECT c.nombre, c.email
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
WHERE p.id IS NULL;
```

Resultado:

```
+-------------+------------------+
| nombre      | email            |
+-------------+------------------+
| Sara Osuna  | sara@example.org |
| Ana Peralta | ana@example.org  |
+-------------+------------------+
```

Léelo despacio: traigo a todos los clientes, engancho sus pedidos, y me quedo con las filas donde el enganche falló. Este patrón (**LEFT JOIN + IS NULL**) hay que saber explicarlo con tus palabras en la defensa.

¿Por qué se pregunta por `p.id` y no por otra columna? Porque `p.id` es la clave primaria de `pedidos`: en un pedido de verdad nunca está vacía. Si sale NULL, solo puede ser una fila de relleno.

Un matiz avanzado: en un LEFT JOIN, **no es lo mismo poner una condición en el ON que en el WHERE**. `LEFT JOIN pedidos p ON p.cliente_id = c.id AND p.fecha >= '2026-06-01'` conserva a todos los clientes y solo engancha sus pedidos de junio; la misma condición en el WHERE (`WHERE p.fecha >= '2026-06-01'`) elimina las filas con fecha NULL... y de paso convierte tu LEFT JOIN en un INNER encubierto. Compara. Con la condición en el `ON`:

```sql
SELECT c.nombre, p.id AS pedido, p.fecha
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
                   AND p.fecha >= '2026-06-01';
```

Resultado:

```
+--------------+--------+------------+
| nombre       | pedido | fecha      |
+--------------+--------+------------+
| Lucía Aranda |      2 | 2026-06-15 |
| Marc Ferrer  |   NULL | NULL       |
| Sara Osuna   |   NULL | NULL       |
| Raúl Domingo |      4 | 2026-06-28 |
| Ana Peralta  |   NULL | NULL       |
+--------------+--------+------------+
```

Los cinco clientes siguen ahí; Marc, que solo compró en mayo, se queda sin pareja. Con la misma condición en el `WHERE`:

```sql
SELECT c.nombre, p.id AS pedido, p.fecha
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
WHERE p.fecha >= '2026-06-01';
```

Resultado:

```
+--------------+--------+------------+
| nombre       | pedido | fecha      |
+--------------+--------+------------+
| Lucía Aranda |      2 | 2026-06-15 |
| Raúl Domingo |      4 | 2026-06-28 |
+--------------+--------+------------+
```

Solo dos filas. Tras el `LEFT JOIN`, Sara y Ana tienen la fecha a NULL, y la comparación `NULL >= '2026-06-01'` da desconocido (apartado 2): el `WHERE` las quita. A Marc lo quita porque su pedido es de mayo. El resultado es el mismo que daría un `INNER JOIN`.

### Apartado 7.3. CROSS JOIN y el producto cartesiano

`CROSS JOIN` (o `FROM a, b` sin condición de enlace) combina cada fila de una tabla con **todas** las de la otra: 5 clientes × 6 productos = 30 filas. Casi nunca es lo que quieres; casi siempre es el síntoma de un ON olvidado. Lo estudiamos para reconocerlo, no para usarlo.

Míralo con pocas filas. Cada cliente de Zaragoza con cada periférico:

```sql
SELECT c.nombre  AS cliente,
       pr.nombre AS producto
FROM clientes c
CROSS JOIN productos pr
WHERE c.provincia = 'Zaragoza'
  AND pr.categoria = 'Periféricos'
ORDER BY c.nombre, pr.nombre;
```

Resultado:

```
+--------------+----------------------+
| cliente      | producto             |
+--------------+----------------------+
| Lucía Aranda | Ratón inalámbrico    |
| Lucía Aranda | Teclado mecánico 60% |
| Lucía Aranda | Webcam 1080p         |
| Raúl Domingo | Ratón inalámbrico    |
| Raúl Domingo | Teclado mecánico 60% |
| Raúl Domingo | Webcam 1080p         |
+--------------+----------------------+
```

Dos clientes por tres periféricos: 2 × 3 = 6 filas. No hay `ON`, porque no se pide que nada case: salen todas las combinaciones. El `WHERE` solo recorta cada tabla para que el resultado quepa; sin él serían las 30.

El síntoma del `ON` olvidado es ese: muchas más filas de las que esperabas, y un número que sale de multiplicar. `FROM pedidos p, clientes c`, sin más, devuelve 4 × 5 = 20 filas en vez de 4.

El producto cartesiano tiene también usos buscados, pocos: cuando de verdad quieres todas las combinaciones. El guion del apartado 10 lo usa para fabricar muchas filas a partir de pocas.

### Apartado 7.4. Encadenar JOINs: la consulta de negocio completa

```sql
-- Detalle facturable: quién compró qué, cuándo y por cuánto
SELECT c.nombre                 AS cliente,
       p.fecha,
       pr.nombre                AS producto,
       lp.cantidad,
       lp.cantidad * pr.precio  AS importe_linea
FROM clientes c
INNER JOIN pedidos p        ON p.cliente_id  = c.id
INNER JOIN lineas_pedido lp ON lp.pedido_id  = p.id
INNER JOIN productos pr     ON pr.id         = lp.producto_id
ORDER BY p.fecha DESC;
```

Resultado:

```
+--------------+------------+----------------------+----------+---------------+
| cliente      | fecha      | producto             | cantidad | importe_linea |
+--------------+------------+----------------------+----------+---------------+
| Raúl Domingo | 2026-06-28 | Ratón inalámbrico    |        2 |         49.00 |
| Lucía Aranda | 2026-06-15 | Monitor 27" QHD      |        1 |        249.00 |
| Marc Ferrer  | 2026-05-20 | Ratón inalámbrico    |        1 |         24.50 |
| Marc Ferrer  | 2026-05-20 | Alfombrilla XL       |        1 |          9.99 |
| Marc Ferrer  | 2026-05-20 | Webcam 1080p         |        1 |         45.00 |
| Lucía Aranda | 2026-04-02 | Teclado mecánico 60% |        1 |         79.90 |
| Lucía Aranda | 2026-04-02 | Alfombrilla XL       |        2 |         19.98 |
+--------------+------------+----------------------+----------+---------------+
```

**Por qué salen 7 filas.** La consulta se construye de arriba abajo, un `JOIN` cada vez:

- `clientes` con `pedidos`: 4 filas, una por pedido. Sara y Ana ya no están.
- Más `lineas_pedido`: 7 filas, una por línea. El pedido de Marc tiene tres líneas, y por eso Marc sale tres veces.
- Más `productos`: siguen siendo 7. Cada línea tiene un solo producto, así que este `JOIN` no añade filas: añade columnas, el nombre y el precio.

El alias de `productos` es `pr` porque `p` ya está cogido por `pedidos`. Y `importe_linea` es una cuenta con columnas de dos tablas: en la última fila, 2 alfombrillas a 9,99 son 19,98.

Cuatro tablas, y cada `ON` sigue el camino de claves ajenas del esquema. Y los JOIN combinan con todo lo anterior — agregando sobre la consulta combinada obtienes los informes de verdad:

```sql
-- Facturación total por cliente (solo clientes con compras)
SELECT c.nombre,
       SUM(lp.cantidad * pr.precio) AS total_facturado
FROM clientes c
INNER JOIN pedidos p        ON p.cliente_id = c.id
INNER JOIN lineas_pedido lp ON lp.pedido_id = p.id
INNER JOIN productos pr     ON pr.id        = lp.producto_id
GROUP BY c.id, c.nombre
ORDER BY total_facturado DESC;
```

Resultado:

```
+--------------+-----------------+
| nombre       | total_facturado |
+--------------+-----------------+
| Lucía Aranda |          348.88 |
| Marc Ferrer  |           79.49 |
| Raúl Domingo |           49.00 |
+--------------+-----------------+
```

(Agrupamos por `c.id` además de por nombre: dos clientes podrían llamarse igual, y la clave primaria es lo que de verdad identifica al cliente.)

Haz la cuenta de Lucía con el listado anterior: 79,90 + 19,98 + 249,00 = 348,88. El `GROUP BY` ha juntado sus tres líneas en una fila.

Si el informe tiene que incluir a quien no tiene nada —los clientes sin pedidos, con un 0—, el JOIN pasa a ser LEFT, y entonces importa **qué** se cuenta:

```sql
-- Número de pedidos de cada cliente, también de los que no tienen ninguno
SELECT c.nombre,
       COUNT(*)    AS con_asterisco,
       COUNT(p.id) AS con_columna
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
GROUP BY c.id, c.nombre;
```

Resultado:

```
+--------------+---------------+-------------+
| nombre       | con_asterisco | con_columna |
+--------------+---------------+-------------+
| Lucía Aranda |             2 |           2 |
| Marc Ferrer  |             1 |           1 |
| Sara Osuna   |             1 |           0 |
| Raúl Domingo |             1 |           1 |
| Ana Peralta  |             1 |           0 |
+--------------+---------------+-------------+
```

`COUNT(*)` cuenta filas, y el LEFT JOIN ha fabricado una fila para Sara y otra para Ana, con los datos del pedido a NULL: les sale 1, que es falso. `COUNT(p.id)` cuenta solo las filas en las que hay pedido, y da 0. Regla: después de un LEFT JOIN se cuenta una columna de la tabla derecha, nunca el asterisco. Se comprueba mirando a quien sabes que no tiene nada: si a Sara le sale un 1, estás contando la fila de relleno.

**Un `LEFT JOIN` en mitad de una cadena.** Las filas de relleno llevan NULL en las columnas de la tabla derecha, y un NULL no casa con nada. Si detrás de un `LEFT JOIN` pones un `INNER JOIN` que se apoya en esas columnas, las filas de relleno no encuentran pareja y desaparecen: el `LEFT` no ha servido de nada. Para conservar hasta el final a quien no tiene pareja, los `JOIN` que van detrás tienen que ser `LEFT` también. Lo comprobarás en el E31.

**La misma tabla, dos veces.** Una tabla puede aparecer dos veces en la misma consulta, con un alias distinto cada vez. Para la consulta son dos tablas. Hace falta cuando comparas filas de una tabla con otras filas de la misma, o cuando dos claves ajenas apuntan a la misma tabla. Por ejemplo, las parejas de clientes de la misma provincia:

```sql
SELECT a.nombre AS cliente,
       b.nombre AS vecino,
       a.provincia
FROM clientes a
INNER JOIN clientes b ON b.provincia = a.provincia
                     AND a.id < b.id;
```

Resultado:

```
+--------------+--------------+-----------+
| cliente      | vecino       | provincia |
+--------------+--------------+-----------+
| Lucía Aranda | Raúl Domingo | Zaragoza  |
+--------------+--------------+-----------+
```

- `clientes a` y `clientes b` son la misma tabla, leída dos veces. `a` hace de «cliente» y `b`, de «vecino».
- El `ON` lleva dos condiciones unidas con `AND`. La primera pide la misma provincia. La segunda, `a.id < b.id`, evita que cada cliente salga emparejado consigo mismo y que cada pareja salga dos veces. Sin ella saldrían 6 filas.
- Sara no aparece: su provincia es NULL, y NULL no es igual a nada, ni siquiera a otro NULL.

### Ejercicios del apartado

- **E27.** Listado de líneas de pedido "legible": fecha del pedido, nombre del producto y cantidad, ordenado por fecha.
- **E28.** Productos que no se han vendido nunca (nombre y stock). Usa el patrón del apartado 7.2.
- **E29.** Para cada producto, en cuántos pedidos aparece, **incluyendo con 0 a los que no se han vendido nunca**. Antes de ejecutar, di qué producto debe salir con 0, y úsalo para comprobar que no estás contando la fila de relleno.
- **E30.** Facturación total por categoría de producto.
- **E31.** Ejecuta la consulta 7.4 cambiando el primer INNER por LEFT (y razona si los siguientes también deben cambiar). ¿Qué filas nuevas aparecen y con qué valores? Escribe la respuesta antes de ejecutar y comprueba.

---

<div style="page-break-before: always;"></div>

## Apartado 8. Subconsultas

Una subconsulta es un SELECT dentro de otro — recuerda el apartado 1: el resultado de un SELECT es una tabla, así que puede usarse donde se espera un valor, una lista o una tabla. Tres formas que debes reconocer:

```sql
-- (a) Subconsulta escalar: devuelve UN valor
SELECT nombre, precio
FROM productos
WHERE precio > (SELECT AVG(precio) FROM productos);
```

Resultado:

```
+----------------------+--------+
| nombre               | precio |
+----------------------+--------+
| Teclado mecánico 60% |  79.90 |
| Monitor 27" QHD      | 249.00 |
+----------------------+--------+
```

Esta es, por fin, la respuesta correcta al E21: como los agregados no pueden ir en el WHERE, se calcula la media en una subconsulta y se compara contra su resultado.

**Cómo se lee.** La subconsulta va siempre entre paréntesis y se resuelve antes que la consulta de fuera. Ejecútala sola, sin los paréntesis: devuelve una fila con un número, 73.898333. La consulta de fuera queda entonces como `WHERE precio > 73.898333`, y solo el teclado y el monitor cuestan más. «Escalar» quiere decir eso: un solo valor, una fila y una columna. Si la subconsulta devolviera varias filas, la comparación con `>` no sabría con cuál quedarse y MySQL respondería con el `ERROR 1242` (apartado 11).

Con la misma forma se contesta la pregunta que quedó pendiente en el apartado 5, la del nombre del producto más caro:

```sql
SELECT nombre, precio
FROM productos
WHERE precio = (SELECT MAX(precio) FROM productos);
```

Resultado:

```
+-----------------+--------+
| nombre          | precio |
+-----------------+--------+
| Monitor 27" QHD | 249.00 |
+-----------------+--------+
```

La subconsulta devuelve el precio más alto, 249.00. La consulta de fuera busca el producto que tiene ese precio. Aquí sí se puede pedir el nombre: el agregado está en la subconsulta, y la consulta de fuera es una consulta normal, fila a fila.

```sql
-- (b) Subconsulta de lista: con IN
SELECT nombre
FROM clientes
WHERE id IN (SELECT DISTINCT cliente_id
             FROM pedidos
             WHERE fecha >= '2026-06-01');
```

Resultado:

```
+--------------+
| nombre       |
+--------------+
| Lucía Aranda |
| Raúl Domingo |
+--------------+
```

Ejecuta sola la subconsulta: devuelve dos valores de `cliente_id`, el 1 y el 4, que son los clientes con algún pedido desde junio. La consulta de fuera queda como `WHERE id IN (1, 4)`: es el `IN` del apartado 2, con la lista fabricada por otra consulta en vez de escrita a mano. El `DISTINCT` evita que un cliente con dos pedidos esté dos veces en la lista; aquí no cambia el resultado, porque `IN` solo mira si el valor está.

```sql
-- (c) Subconsulta correlada: con EXISTS
SELECT c.nombre
FROM clientes c
WHERE EXISTS (SELECT 1
              FROM pedidos p
              WHERE p.cliente_id = c.id);
```

Resultado:

```
+--------------+
| nombre       |
+--------------+
| Lucía Aranda |
| Marc Ferrer  |
| Raúl Domingo |
+--------------+
```

La (c) se llama **correlada** porque la subconsulta menciona una columna de la consulta externa (`c.id`): conceptualmente se evalúa una vez por cada cliente, preguntando "¿existe algún pedido suyo?". `EXISTS` no mira qué devuelve la subconsulta, solo si devuelve algo — por eso se escribe `SELECT 1`.

Síguela con dos clientes. Para Lucía, `c.id` vale 1: la subconsulta busca pedidos con `cliente_id = 1`, encuentra dos, y `EXISTS` da verdadero. Para Sara, `c.id` vale 3: no hay ningún pedido suyo, la subconsulta no devuelve nada, y `EXISTS` da falso. Por eso esta subconsulta no se puede ejecutar sola: le falta saber de qué cliente se habla.

Una cuarta forma, subconsulta en el FROM, trata el resultado de una consulta como una tabla temporal sobre la que seguir consultando:

```sql
-- ¿Cuál es la facturación media por pedido?
SELECT ROUND(AVG(t.importe), 2) AS ticket_medio
FROM (SELECT lp.pedido_id,
             SUM(lp.cantidad * pr.precio) AS importe
      FROM lineas_pedido lp
      INNER JOIN productos pr ON pr.id = lp.producto_id
      GROUP BY lp.pedido_id) AS t;
```

Resultado:

```
+--------------+
| ticket_medio |
+--------------+
|       119.34 |
+--------------+
```

Dos niveles de agregación (primero sumar por pedido, luego promediar los pedidos) no caben en un solo SELECT: la subconsulta en FROM es la herramienta para encadenarlos. El alias `AS t` es obligatorio.

Ejecuta sola la subconsulta, que aquí sí se puede: devuelve cuatro filas, una por pedido, con importes de 99.88, 249.00, 79.49 y 49.00. Suman 477,37; entre 4 pedidos, 119,34. Eso es `t`: una tabla de cuatro filas que solo existe mientras dura la consulta.

### ¿Subconsulta o JOIN?

Muchas consultas admiten ambas escrituras. Criterio práctico del módulo: si necesitas **columnas** de la otra tabla en el resultado, JOIN; si solo la usas para **filtrar**, la subconsulta suele leerse mejor. En la defensa se te puede pedir reescribir una en la otra forma, así que practica la traducción en los dos sentidos.

Una traducción, para ver qué cambia. La consulta (c), «clientes con algún pedido», escrita con `JOIN`:

```sql
-- La consulta (c), escrita con JOIN
SELECT c.nombre
FROM clientes c
INNER JOIN pedidos p ON p.cliente_id = c.id
ORDER BY c.nombre;
```

Resultado:

```
+--------------+
| nombre       |
+--------------+
| Lucía Aranda |
| Lucía Aranda |
| Marc Ferrer  |
| Raúl Domingo |
+--------------+
```

Lucía sale dos veces, porque tiene dos pedidos: el `JOIN` devuelve una fila por cada pareja, y la pregunta era por clientes, no por parejas. Se arregla con `SELECT DISTINCT c.nombre`, que deja las tres filas de la versión con `EXISTS`. Pero fíjate en lo que ha pasado: el `JOIN` ha fabricado filas de más y el `DISTINCT` las ha tenido que quitar. La subconsulta no las fabrica. Cuando la otra tabla solo sirve para filtrar, un `DISTINCT` detrás de un `JOIN` suele ser la señal de que la pregunta pedía una subconsulta.

Cuidado con la trampa clásica de `NOT IN`: si la subconsulta puede devolver algún NULL, `NOT IN` no devuelve ninguna fila (otra vez la lógica de tres valores del apartado 2). Para "los que no están", el patrón LEFT JOIN + IS NULL o `NOT EXISTS` son las formas seguras.

Míralo fallar. Queremos los clientes cuya provincia no sea ninguna de las provincias de quienes se dieron de alta en 2026. Esas provincias son tres valores:

```sql
SELECT provincia
FROM clientes
WHERE alta >= '2026-01-01';
```

Resultado:

```
+-----------+
| provincia |
+-----------+
| NULL      |
| Zaragoza  |
| Teruel    |
+-----------+
```

Marc es de Huesca, que no está en esa lista, así que esperamos verlo:

```sql
SELECT nombre
FROM clientes
WHERE provincia NOT IN (SELECT provincia
                        FROM clientes
                        WHERE alta >= '2026-01-01');
```

Resultado:

```
(ninguna fila)
```

Ni una fila, y sin ningún error. Para Marc, la condición equivale a `'Huesca' <> NULL AND 'Huesca' <> 'Zaragoza' AND 'Huesca' <> 'Teruel'`. La primera comparación es desconocida, y un `AND` con un desconocido nunca llega a verdadero: el NULL de Sara ha vaciado el resultado entero. Quita los NULL de la subconsulta y Marc aparece:

```sql
SELECT nombre
FROM clientes
WHERE provincia NOT IN (SELECT provincia
                        FROM clientes
                        WHERE alta >= '2026-01-01'
                          AND provincia IS NOT NULL);
```

Resultado:

```
+-------------+
| nombre      |
+-------------+
| Marc Ferrer |
+-------------+
```

Cómo se comprueba: antes de fiarte de un `NOT IN`, ejecuta sola la subconsulta y mira si puede devolver algún NULL.

Por si no lo recuerdas del apartado 2: un `AND` solo es verdadero cuando lo son todas sus partes. Si una es desconocida, el `AND` entero se queda, como mucho, en desconocido, y el `WHERE` solo deja pasar lo verdadero.

**La forma segura, escrita.** `NOT EXISTS` es `EXISTS` con un `NOT` delante: se queda con las filas para las que la subconsulta **no** devuelve nada. La misma pregunta de las provincias:

```sql
SELECT c.nombre
FROM clientes c
WHERE NOT EXISTS (SELECT 1
                  FROM clientes n
                  WHERE n.alta >= '2026-01-01'
                    AND n.provincia = c.provincia)
ORDER BY c.nombre;
```

Resultado:

```
+-------------+
| nombre      |
+-------------+
| Marc Ferrer |
| Sara Osuna  |
+-------------+
```

- La tabla `clientes` aparece dos veces, con dos alias: `c` es el cliente que se examina y `n`, los que se dieron de alta en 2026.
- Para Marc, la subconsulta busca a alguien de 2026 que sea de Huesca. No hay nadie, y Marc pasa.
- Sara pasa también, y con `NOT IN` no pasaba. Su provincia es NULL, la comparación `n.provincia = c.provincia` no llega a verdadera con ninguna fila, la subconsulta no devuelve nada y `NOT EXISTS` da verdadero. De Sara no se puede decir que su provincia esté en la lista. Si no la quieres en el resultado, se pide fuera, con `AND c.provincia IS NOT NULL`.

`NOT EXISTS` no se vacía por culpa de un NULL: contesta fila a fila. Por eso es la forma segura.

### Ejercicios del apartado

- **E32.** Productos más baratos que el precio medio de los productos **que tienen stock** (adapta la consulta (a): piensa en cuál de los dos SELECT va el filtro del stock).
- **E33.** Con subconsulta e IN: clientes que han comprado algún producto de la categoría Periféricos.
- **E34.** Reescribe E33 con JOIN. ¿Necesitas `DISTINCT`? ¿Por qué?
- **E35.** Con NOT EXISTS: productos que no aparecen en ninguna línea de pedido. Compara mentalmente con tu solución de E28.
- **E36.** ¿Qué pedido tiene el importe más alto? Devuelve su id y su importe (necesitarás una subconsulta en FROM o comparar contra un MAX calculado en subconsulta).

---

<div style="page-break-before: always;"></div>

## Apartado 9. Combinar resultados: UNION y las operaciones de conjuntos

Todo lo anterior produce **una** consulta con **un** resultado. Pero hay preguntas que se responden mejor con dos o tres consultas distintas cuyas filas quieres ver **juntas, apiladas en una sola tabla**. Eso es una consulta de múltiples selecciones, y el operador es `UNION`:

```sql
-- Contactos para la campaña de primavera: clientes de Zaragoza
-- MÁS clientes que hayan comprado desde junio
SELECT nombre, email
FROM clientes
WHERE provincia = 'Zaragoza'
UNION
SELECT c.nombre, c.email
FROM clientes c
INNER JOIN pedidos p ON p.cliente_id = c.id
WHERE p.fecha >= '2026-06-01';
```

Resultado:

```
+--------------+-------------------+
| nombre       | email             |
+--------------+-------------------+
| Lucía Aranda | lucia@example.org |
| Raúl Domingo | raul@example.org  |
+--------------+-------------------+
```

Fíjate en que las dos mitades son consultas completas e independientes — cada una podría ejecutarse sola — y `UNION` apila sus resultados. Ejecútala: devuelve **2 filas** (Lucía y Raúl), aunque la primera rama devuelve 2 y la segunda otras 2. `UNION` elimina las filas duplicadas del resultado combinado, y tanto Lucía como Raúl cumplían las dos condiciones.

### UNION ALL: sin eliminar duplicados

```sql
SELECT nombre, email FROM clientes WHERE provincia = 'Zaragoza'
UNION ALL
SELECT c.nombre, c.email
FROM clientes c
INNER JOIN pedidos p ON p.cliente_id = c.id
WHERE p.fecha >= '2026-06-01';
```

Resultado:

```
+--------------+-------------------+
| nombre       | email             |
+--------------+-------------------+
| Lucía Aranda | lucia@example.org |
| Raúl Domingo | raul@example.org  |
| Lucía Aranda | lucia@example.org |
| Raúl Domingo | raul@example.org  |
+--------------+-------------------+
```

Ahora salen 4 filas: Raúl dos veces (y Lucía dos veces — también compró en junio). `UNION ALL` apila sin comparar nada, y por eso es **más rápido**: `UNION` tiene que ordenar o indexar internamente el resultado completo para detectar duplicados. Criterio del módulo: usa `UNION ALL` por defecto y cambia a `UNION` solo cuando la eliminación de duplicados sea parte de la pregunta. Escribir `UNION` "por si acaso" es pagar un coste por un trabajo que no has pedido conscientemente — y en el apartado 10 veremos que los costes se miden.

### Las reglas de compatibilidad

Para que dos SELECT se puedan apilar:

1. **Mismo número de columnas** en todas las ramas. Si no, MySQL corta con `ERROR 1222: The used SELECT statements have a different number of columns`.
2. **Tipos compatibles** columna a columna (la 1.ª con la 1.ª, la 2.ª con la 2.ª...). El SGBD intenta convertir, y a veces lo consigue con resultados absurdos: apilar `precio` sobre `nombre` no da error, da basura. La compatibilidad correcta es responsabilidad tuya.
3. **Los nombres de columna del resultado los pone la primera rama.** Los alias de las demás ramas se ignoran.

La regla 2, vista: si apilas `SELECT precio FROM productos` debajo de `SELECT nombre FROM productos`, MySQL no protesta. Convierte los precios en texto y devuelve `79.90` debajo de los nombres, en una columna que se llama `nombre`.

Un **literal** es un valor escrito a mano en la consulta, como `'SIN PROVINCIA'` o `0`, en vez de leído de una columna.

Cuando las ramas no tienen la misma forma natural, se rellena con literales — incluida una columna etiqueta, que es el uso más habitual en informes reales:

```sql
-- Avisos de la ficha de clientes: dos problemas distintos, una sola lista
SELECT 'SIN PROVINCIA' AS aviso, nombre, email
FROM clientes
WHERE provincia IS NULL
UNION ALL
SELECT 'SIN PEDIDOS' AS aviso, c.nombre, c.email
FROM clientes c
LEFT JOIN pedidos p ON p.cliente_id = c.id
WHERE p.id IS NULL
ORDER BY aviso, nombre;
```

Resultado:

```
+---------------+-------------+------------------+
| aviso         | nombre      | email            |
+---------------+-------------+------------------+
| SIN PEDIDOS   | Ana Peralta | ana@example.org  |
| SIN PEDIDOS   | Sara Osuna  | sara@example.org |
| SIN PROVINCIA | Sara Osuna  | sara@example.org |
+---------------+-------------+------------------+
```

Sara Osuna aparece **dos veces** — no tiene provincia *y* nunca ha comprado — y eso es correcto: son dos avisos distintos. Observa que ni siquiera `UNION` las fusionaría, porque la columna `aviso` hace las filas diferentes: la eliminación de duplicados compara la **fila completa**, igual que el DISTINCT del apartado 1.

### ORDER BY y LIMIT en una consulta con UNION

El `ORDER BY` final (como el del ejemplo anterior) ordena **el resultado combinado**, no cada rama. Si necesitas limitar u ordenar una rama por separado ("los 2 productos más caros más los 2 más baratos"), en MySQL cada rama va entre paréntesis:

```sql
(SELECT nombre, precio FROM productos ORDER BY precio DESC LIMIT 2)
UNION ALL
(SELECT nombre, precio FROM productos ORDER BY precio ASC  LIMIT 2)
ORDER BY precio DESC;
```

Resultado:

```
+----------------------+--------+
| nombre               | precio |
+----------------------+--------+
| Monitor 27" QHD      | 249.00 |
| Teclado mecánico 60% |  79.90 |
| Ratón inalámbrico    |  24.50 |
| Alfombrilla XL       |   9.99 |
+----------------------+--------+
```

Cada rama, entre sus paréntesis, hace su propio `ORDER BY` y su propio `LIMIT`: los dos más caros y los dos más baratos. El `ORDER BY` de la última línea ordena las cuatro filas juntas. Sin los paréntesis, MySQL no sabe a quién pertenece cada `ORDER BY` y responde con un error de sintaxis, el `ERROR 1064`.

### INTERSECT y EXCEPT: el resto de la familia

`UNION` es la suma de conjuntos; sus hermanas son `INTERSECT` (filas que están en **ambos** resultados) y `EXCEPT` (filas del primero que **no** están en el segundo). MySQL las incorpora desde la versión **8.0.31**:

```sql
-- Productos del catálogo que nunca aparecen en una línea de pedido
SELECT id, nombre FROM productos
EXCEPT
SELECT pr.id, pr.nombre
FROM productos pr
INNER JOIN lineas_pedido lp ON lp.producto_id = pr.id;
```

Resultado:

```
+----+---------------------+
| id | nombre              |
+----+---------------------+
|  4 | Hub USB-C 7 puertos |
+----+---------------------+
```

La primera rama devuelve los seis productos. La segunda, los cinco que aparecen en alguna línea de pedido. `EXCEPT` quita de la primera lo que está en la segunda, y queda uno. En `EXCEPT` el orden de las ramas importa: al revés, la pregunta sería otra. En `UNION` y en `INTERSECT`, no.

Sí: es la **tercera** manera de resolver "productos nunca vendidos", junto al LEFT JOIN + IS NULL del apartado 7 y al NOT EXISTS del apartado 8. En versiones sin INTERSECT/EXCEPT, los patrones de los apartados 7 y 8 son el sustituto. En la defensa se te puede pedir traducir entre las tres formas.

`INTERSECT` se escribe igual y se queda con lo que está en los dos resultados:

```sql
-- Clientes de Zaragoza que además han comprado alguna vez
SELECT nombre FROM clientes WHERE provincia = 'Zaragoza'
INTERSECT
SELECT c.nombre
FROM clientes c
INNER JOIN pedidos p ON p.cliente_id = c.id;
```

Resultado:

```
+--------------+
| nombre       |
+--------------+
| Lucía Aranda |
| Raúl Domingo |
+--------------+
```

Lucía tiene dos pedidos y aun así sale una vez: como `UNION`, `INTERSECT` y `EXCEPT` eliminan duplicados.

### Ejercicios del apartado

- **E37.** Directorio unificado: una sola consulta que devuelva dos columnas (`tipo`, `nombre`) con todos los clientes etiquetados como `'CLIENTE'` y todos los productos etiquetados como `'PRODUCTO'`, ordenado por tipo y nombre.
- **E38.** Ejecuta la consulta de la campaña de primavera con `UNION` y con `UNION ALL`, anota cuántas filas devuelve cada una y explica, nombre a nombre, de dónde sale la diferencia.
- **E39.** Ejecuta `SELECT nombre, precio FROM productos UNION SELECT nombre FROM clientes;`, copia el error exacto que devuelve y arréglalo para obtener un directorio de nombres donde los clientes muestren `NULL` como precio.
- **E40.** Resuelve "productos que se han vendido alguna vez **y** siguen teniendo stock" con `INTERSECT`. Indica qué versión mínima de MySQL necesitas y escribe la alternativa con `IN` para versiones anteriores.
- **E41.** Razonamiento (3-4 líneas): un compañero calcula "clientes totales de dos campañas" con `UNION` y le sale un número menor que la suma de ambas listas. ¿Qué está pasando, es un error, y cuándo debería usar `UNION ALL`?

---

<div style="page-break-before: always;"></div>

## Apartado 10. Optimización de consultas: criterios y medida

Hasta aquí hemos juzgado las consultas por una sola cosa: si devuelven el resultado correcto. Pero el SQL correcto que tarda 30 segundos en responder **rompe la aplicación web** igual que el incorrecto. Este apartado te da lo que falta: criterios para escribir consultas eficientes y, más importante, la herramienta para **medir** en lugar de opinar.

### Apartado 10.1. Un juego de datos donde el plan importe

Con las 4 filas de `pedidos` todo es instantáneo. Con 100.000 tampoco vas a notar la espera a simple vista —un equipo actual las lee en centésimas de segundo—, pero el plan de ejecución ya cambia, y el plan es lo que crece con los datos: lo que aquí son cien mil filas leídas de más, en la tabla de una tienda real son cien millones. Carga este script, que crea un histórico sintético de **100.000 pedidos** — y fíjate: solo usa piezas de esta unidad (`CROSS JOIN` del apartado 7.3 para multiplicar filas y `UNION ALL` del apartado 9 para fabricar los dígitos 0-9); la sentencia `INSERT ... SELECT` que lo envuelve la estudiaremos a fondo en la UD6, hoy basta con ejecutarla:

```sql
DROP TABLE IF EXISTS pedidos_hist;

CREATE TABLE pedidos_hist (
    id         INT PRIMARY KEY AUTO_INCREMENT,
    cliente_id INT  NOT NULL,
    fecha      DATE NOT NULL
);

INSERT INTO pedidos_hist (cliente_id, fecha)
SELECT 1 + (seq MOD 5),
       DATE_ADD('2024-01-01', INTERVAL (seq MOD 1000) DAY)
FROM (
    SELECT a.n + 10*b.n + 100*c.n + 1000*d.n + 10000*e.n AS seq
    FROM (SELECT 0 AS n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4
          UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) a
    CROSS JOIN (SELECT 0 AS n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4
          UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) b
    CROSS JOIN (SELECT 0 AS n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4
          UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) c
    CROSS JOIN (SELECT 0 AS n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4
          UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) d
    CROSS JOIN (SELECT 0 AS n UNION ALL SELECT 1 UNION ALL SELECT 2 UNION ALL SELECT 3 UNION ALL SELECT 4
          UNION ALL SELECT 5 UNION ALL SELECT 6 UNION ALL SELECT 7 UNION ALL SELECT 8 UNION ALL SELECT 9) e
) t;

SELECT COUNT(*) FROM pedidos_hist;   -- debe devolver 100000
```

Resultado:

```
+----------+
| COUNT(*) |
+----------+
|   100000 |
+----------+
```

**Qué hay dentro.** Antes de medir nada, mira qué forma tienen los datos:

```sql
SELECT COUNT(*)              AS pedidos,
       COUNT(DISTINCT fecha) AS dias,
       MIN(fecha)            AS primer_dia,
       MAX(fecha)            AS ultimo_dia
FROM pedidos_hist;
```

Resultado:

```
+---------+------+------------+------------+
| pedidos | dias | primer_dia | ultimo_dia |
+---------+------+------------+------------+
|  100000 | 1000 | 2024-01-01 | 2026-09-26 |
+---------+------+------------+------------+
```

Son 100.000 pedidos repartidos en 1.000 días seguidos, del 01/01/2024 al 26/09/2026: **100 pedidos cada día**. Guarda esa cifra, porque explica los números de los planes.

**Cómo los fabrica el guion.** Cada `SELECT 0 AS n UNION ALL SELECT 1 … SELECT 9` es una tabla de diez filas, con los dígitos del 0 al 9. El `CROSS JOIN` de cinco de esas tablas da todas las combinaciones: 10 × 10 × 10 × 10 × 10 = 100.000. La cuenta `a.n + 10*b.n + 100*c.n + …` convierte cada combinación en un número distinto, `seq`, del 0 al 99.999. Y con `seq` se calcula cada pedido: `1 + (seq MOD 5)` da un cliente del 1 al 5, y la fecha es el 01/01/2024 más `seq MOD 1000` días.

### Apartado 10.2. EXPLAIN: preguntarle al SGBD qué piensa hacer

Anteponer `EXPLAIN` a un SELECT no lo ejecuta: devuelve el **plan de ejecución**, la estrategia que el optimizador ha elegido. Recuerda el apartado 1: en SQL describes *qué* quieres y el SGBD decide *cómo* — EXPLAIN es la ventana a ese *cómo*.

El **optimizador** es la parte del gestor que elige ese cómo. Lo conociste en la UD1, dentro del procesador de consultas: mira la consulta, mira qué índices hay y escoge el camino que le parece más barato.

```sql
-- ¿Cuántos pedidos hubo en marzo de 2025?
EXPLAIN SELECT COUNT(*) FROM pedidos_hist
WHERE YEAR(fecha) = 2025 AND MONTH(fecha) = 3;
```

Plan (columnas `table`, `type`, `possible_keys`, `key`, `rows` y `Extra`):

```
+--------------+------+---------------+------+--------+-------------+
| table        | type | possible_keys | key  | rows   | Extra       |
+--------------+------+---------------+------+--------+-------------+
| pedidos_hist | ALL  | NULL          | NULL | 100000 | Using where |
+--------------+------+---------------+------+--------+-------------+
```

El plan es una fila con una docena de columnas (aquí se muestran las que importan). Este curso nos quedamos con tres:

| Columna | Qué te dice | Qué quieres ver |
|---------|-------------|-----------------|
| `type` | Estrategia de acceso a la tabla | `ALL` = recorrido completo de la tabla (malo en tablas grandes); `index` = recorrido completo **de un índice**: lee todas sus entradas, así que es casi igual de caro; `range` = usa un índice para leer solo un rango; `ref`/`eq_ref` = acceso por índice a filas concretas |
| `key` | Índice que va a usar | `NULL` = ninguno |
| `rows` | Estimación de filas que examinará | Cuanto más cerca del tamaño real del resultado, mejor |

Hay una cuarta columna, `Extra`, con anotaciones. Te bastan tres: `Using index` (le ha bastado el índice, sin ir a la tabla), `Using filesort` (ha tenido que ordenar el resultado por su cuenta: caro en tablas grandes) y `Backward index scan` (recorre un índice de atrás adelante, y así se ahorra ordenar).

En los planes de este apartado verás además `Using where`. Quiere decir que MySQL comprueba la condición del `WHERE` en cada fila que lee. No es ni bueno ni malo: lo que importa es **cuántas** filas lee, y eso lo dicen `type` y `rows`. En algún ejercicio te saldrá también `Using index condition`: MySQL usa el índice para comprobar la condición y después va a la tabla a por el resto de las columnas.

El plan es una fila muy ancha. En Workbench se lee bien en la rejilla; si la prefieres en vertical, el menú **Query** tiene *Execute Current Statement (Vertical Text Output)*.

`rows` es una **estimación** del optimizador, no un recuento: sirve para comparar tamaños (cien mil frente a tres mil), no para cuadrar cifras, y puede variar un poco de un equipo a otro.

En la consulta de arriba verás `type: ALL`, `key: NULL` y `rows` ≈ 100.000: para responder va a leer **la tabla entera** y aplicar `YEAR()` y `MONTH()` a cada fila. Eso se llama *full table scan*, y es el enemigo a batir.

### Apartado 10.3. Índices: el orden que compra velocidad

Un **índice** es una estructura ordenada auxiliar (en MySQL, un árbol B) que el SGBD mantiene sobre una o varias columnas. La analogía exacta es el índice alfabético de un libro: para encontrar "JOIN" no lees las 600 páginas, vas al índice, que está ordenado, y saltas a la página. Sin índice, toda búsqueda es leer el libro entero.

```sql
CREATE INDEX idx_pedidos_hist_fecha ON pedidos_hist (fecha);
```

(`CREATE INDEX` es formalmente DDL y lo situaremos en la UD5 con el resto de la definición de datos; aquí lo usamos como herramienta.) Las claves primarias y las UNIQUE ya llevan índice automático — por eso `WHERE id = 7` siempre ha sido instantáneo. En MySQL lo llevan también las claves ajenas: `SHOW INDEX FROM pedidos;` te enseña uno sobre `cliente_id` que nadie ha creado a mano.

En `CREATE INDEX idx_pedidos_hist_fecha ON pedidos_hist (fecha)` hay tres piezas: el nombre del índice, que eliges tú; la tabla, detrás de `ON`; y, entre paréntesis, la columna que se ordena. El «árbol B» es solo la forma en que MySQL guarda ese orden por dentro: te basta con reconocer la palabra `BTREE` cuando la veas.

Con un índice automático y una columna sin índice se ven las otras dos anotaciones de `Extra`. Pide los cinco pedidos con el `cliente_id` más bajo:

```sql
EXPLAIN SELECT id, cliente_id FROM pedidos_hist
ORDER BY cliente_id
LIMIT 5;
```

Plan (columnas `table`, `type`, `possible_keys`, `key`, `rows` y `Extra`):

```
+--------------+------+---------------+------+--------+----------------+
| table        | type | possible_keys | key  | rows   | Extra          |
+--------------+------+---------------+------+--------+----------------+
| pedidos_hist | ALL  | NULL          | NULL | 100000 | Using filesort |
+--------------+------+---------------+------+--------+----------------+
```

No hay ningún índice sobre `cliente_id`. MySQL lee las 100.000 filas (`type: ALL`) y las ordena por su cuenta: `Using filesort`. Ahora pide los cinco pedidos con el `id` más alto:

```sql
EXPLAIN SELECT id, fecha FROM pedidos_hist
ORDER BY id DESC
LIMIT 5;
```

Plan (columnas `table`, `type`, `possible_keys`, `key`, `rows` y `Extra`):

```
+--------------+-------+---------------+---------+------+---------------------+
| table        | type  | possible_keys | key     | rows | Extra               |
+--------------+-------+---------------+---------+------+---------------------+
| pedidos_hist | index | NULL          | PRIMARY |    5 | Backward index scan |
+--------------+-------+---------------+---------+------+---------------------+
```

La clave primaria tiene su índice, que se llama `PRIMARY` y ya está ordenado por `id`. MySQL lo recorre empezando por el final (`Backward index scan`), lee cinco entradas y termina: `rows` vale 5. El orden ya estaba hecho.

¿Recuerdas el resultado del apartado 4 que salía ordenado por correo sin que nadie lo pidiera? Ya puedes explicarlo: `email` es `UNIQUE`, tiene su índice, y a MySQL le bastó recorrerlo para contestar.

Dos herramientas más, para no perderte: `SHOW INDEX FROM pedidos_hist;` lista los índices que tiene una tabla, y `DROP INDEX idx_pedidos_hist_fecha ON pedidos_hist;` borra el que acabas de crear, por si quieres volver al «antes» y repetir el experimento. Si ejecutas dos veces el `CREATE INDEX` sin borrarlo entre medias, MySQL responde `ERROR 1061: Duplicate key name 'idx_pedidos_hist_fecha'`: no se ha roto nada, el índice ya estaba.

`SHOW INDEX` devuelve una fila por índice, con muchas columnas. Mira tres: `Key_name` es el nombre del índice, `Column_name` la columna que ordena e `Index_type` la forma en que está guardado. En `pedidos_hist` verás ahora dos filas: `PRIMARY` y el índice que acabas de crear.

Ahora, la lección central del apartado. Con el índice creado, compara los planes de las dos maneras de preguntar lo mismo:

```sql
EXPLAIN SELECT COUNT(*) FROM pedidos_hist
WHERE YEAR(fecha) = 2025 AND MONTH(fecha) = 3;
```

Plan (columnas `table`, `type`, `possible_keys`, `key`, `rows` y `Extra`):

```
+--------------+-------+---------------+------------------------+--------+--------------------------+
| table        | type  | possible_keys | key                    | rows   | Extra                    |
+--------------+-------+---------------+------------------------+--------+--------------------------+
| pedidos_hist | index | NULL          | idx_pedidos_hist_fecha | 100000 | Using where; Using index |
+--------------+-------+---------------+------------------------+--------+--------------------------+
```

```sql
EXPLAIN SELECT COUNT(*) FROM pedidos_hist
WHERE fecha BETWEEN '2025-03-01' AND '2025-03-31';
```

Plan (columnas `table`, `type`, `possible_keys`, `key`, `rows` y `Extra`):

```
+--------------+-------+------------------------+------------------------+------+--------------------------+
| table        | type  | possible_keys          | key                    | rows | Extra                    |
+--------------+-------+------------------------+------------------------+------+--------------------------+
| pedidos_hist | range | idx_pedidos_hist_fecha | idx_pedidos_hist_fecha | 3100 | Using where; Using index |
+--------------+-------+------------------------+------------------------+------+--------------------------+
```

La primera **sigue leyéndolo todo** aunque el índice existe. Mírala bien, porque engaña: `key` nombra el índice, pero `type` es `index` y `rows` sigue en ≈ 100.000. MySQL ha preferido recorrer el índice, que ocupa menos que la tabla, pero lo recorre **entero**: al envolver la columna en `YEAR(...)` y `MONTH(...)` ya no busca valores de `fecha` (que es lo que está ordenado en el índice) sino resultados de una función, y para calcularla tiene que pasar por cada entrada. La segunda pasa a `type: range` con `rows` = 3.100: salta al principio de marzo de 2025 y lee solo ese tramo. Misma pregunta y mismo resultado (quita el `EXPLAIN` y ejecuta las dos: ambas devuelven 3100), treinta veces menos trabajo — es la promesa que te hice en el apartado 4.

Las dos cuentas: marzo tiene 31 días y hay 100 pedidos cada día, 31 × 100 = 3.100. Y 100.000 entre 3.100 da algo más de 32: de ahí lo de «treinta veces».

De aquí sale la regla para leer un plan: que `key` nombre un índice no basta; cuánto trabajo hay lo dicen `type` y `rows`, juntos.

Verás también una columna `possible_keys`: son los índices que el optimizador *podría* usar, mientras que `key` es el que ha elegido. Pueden no coincidir. Si un rango abarca buena parte de la tabla —un año entero de nuestro histórico, por ejemplo— y la consulta pide todas las columnas, al optimizador puede salirle más barato leer la tabla entera que ir y volver del índice: verás el índice en `possible_keys` y `key: NULL`. No es un fallo, es una decisión de coste; por eso los planes se miran, no se suponen.

Una condición que permite usar el índice se llama **sargable** (*Search ARGument able*). Las reglas prácticas:

- **Sargable**: `columna = valor`, `columna BETWEEN a AND b`, `columna > valor`, `columna IN (...)`, `columna LIKE 'texto%'` (el prefijo fijo permite acotar en el árbol ordenado).
- **No sargable**: `FUNCION(columna) = valor` (cualquier función: `YEAR`, `UPPER`, cálculos como `precio * 1.21 > 50`), y `columna LIKE '%texto'` — con el comodín delante no hay prefijo por el que acotar, igual que no puedes usar el índice de un libro para encontrar "las palabras que terminan en -ción".

La transformación mental es siempre la misma: **mueve el cálculo al lado del valor, deja la columna desnuda.** `YEAR(fecha) = 2025` → rango de fechas; `precio * 1.21 > 50` → `precio > 50 / 1.21`.

En el segundo ejemplo la división se hace una sola vez, 50 / 1.21 = 41,32, y no una por fila. La columna `precio` queda sola a un lado, que es lo que el índice necesita.

### Apartado 10.4. Todo tiene un precio: por qué no indexar todo

Si los índices aceleran, ¿por qué no crear uno por columna? Porque un índice se paga en cada escritura: cada `INSERT`, `UPDATE` o `DELETE` sobre la tabla debe actualizar además **todos** sus índices, y cada uno ocupa espacio comparable a la columna que indexa. Una tabla con diez índices lee rápido y escribe lento — y `pedidos` en una tienda real es una tabla que **escribe** constantemente. Criterio: se indexan las columnas por las que se **busca, filtra, ordena o enlaza** con frecuencia (las columnas de los `ON` de tus JOIN son las primeras candidatas; como en MySQL las claves ajenas ya traen su índice, antes de crear uno mira con `SHOW INDEX` si existe), y se comprueba con EXPLAIN que el índice se usa de verdad. Un índice que ningún plan utiliza es coste puro.

### Apartado 10.5. La checklist de optimización del módulo

Ante una consulta lenta, en este orden:

1. **¿Pides solo lo que necesitas?** Columnas concretas en el SELECT (la regla anti-`*` del apartado 1 era también una regla de rendimiento) y `LIMIT` si no necesitas todo el resultado.
2. **¿Tus condiciones son sargables?** Columna desnuda a un lado, cálculo al otro (ver apartado 10.3).
3. **¿Hay índice en las columnas de búsqueda y de enlace?** Las columnas del WHERE, del ORDER BY y de los ON de tus JOIN.
4. **¿Lo confirma EXPLAIN?** Antes y después de cada cambio: si `type` y `rows` no mejoran, tu "optimización" es superstición. Se mide, no se opina.
5. **¿La consulta pide trabajo que no usas?** `UNION` donde bastaba `UNION ALL` (ver apartado 9), `DISTINCT` que tapa un JOIN duplicador (ver apartado 8), ordenaciones que nadie lee.

### Ejercicios del apartado

- **E42.** Carga el script del apartado 10.1 (si ya habías creado el índice sobre `fecha`, bórralo antes con `DROP INDEX`). Ejecuta `EXPLAIN SELECT * FROM pedidos_hist WHERE YEAR(fecha) = 2024 AND MONTH(fecha) = 6;` y anota `type`, `key` y `rows`. Explica en una línea qué va a hacer el SGBD.
- **E43.** Crea el índice sobre `fecha`, reescribe la consulta de E42 en forma sargable y vuelve a ejecutar EXPLAIN. Documenta en un comentario la comparación antes/después de las tres columnas. Después amplía el rango a todo 2024, mira qué pasa con `key` y explícalo con el último párrafo del apartado 10.3.
- **E44.** "Los 10 pedidos más recientes del histórico": escribe la consulta y comprueba con EXPLAIN si aprovecha `idx_pedidos_hist_fecha`. ¿Qué relación hay entre el ORDER BY y el índice?
- **E45.** Convierte en sargables, sin ejecutar: (a) `WHERE MONTH(fecha) = 1 AND YEAR(fecha) = 2025`; (b) `WHERE precio * 1.21 > 100`; (c) `WHERE UPPER(provincia) = 'ZARAGOZA'`. Indica cuál de las tres tiene truco y por qué.
- **E46.** Razonamiento (4-5 líneas): un compañero propone "creamos un índice por cada columna de cada tabla y así todo va rápido". Rebátelo con los dos costes del apartado 10.4 y di qué criterio usarías en la tabla `lineas_pedido` de TiendaDAW.

---

<div style="page-break-before: always;"></div>

## Apartado 11. Errores frecuentes y cómo depurarlos

**1. `ERROR 1052: Column 'id' in field list is ambiguous`**
Hay más de una tabla con esa columna y no has puesto prefijo. Solución: alias de tabla y prefijar *todas* las columnas en consultas multitabla.

**2. La consulta devuelve muchísimas más filas de las esperadas (producto cartesiano).**
Se te ha olvidado la condición `ON`, o has escrito `FROM a, b` sin WHERE de enlace. Diagnóstico: si el número de filas es `filas_a × filas_b`, es esto (ver apartado 7.3).

**3. `ERROR 1055: ... nonaggregated column ... incompatible with sql_mode=only_full_group_by`**
Has puesto en el SELECT una columna que ni está agregada ni está en el GROUP BY. Repasa la regla de oro del apartado 6.

**4. `WHERE x = NULL` (o `<> NULL`) devuelve 0 filas sin error.**
Lógica de tres valores: `IS NULL` / `IS NOT NULL`. Este no avisa; solo lo cazas revisando el resultado con espíritu crítico y con casos de prueba que incluyan nulos — por eso Sara está en el juego de datos.

**5. `ERROR 1111: Invalid use of group function`**
Has puesto un agregado en el WHERE (`WHERE COUNT(*) > 3`). Los agregados van en HAVING o en una subconsulta (ver apartados 5 y 8).

**6. `HAVING` usado como `WHERE`** (`HAVING precio > 10` sin agrupar).
MySQL lo tolera solo a veces: si `precio` está en el `SELECT`, la consulta se ejecuta; si no está, responde `ERROR 1054: Unknown column 'precio' in 'having clause'`. En los dos casos es conceptualmente erróneo: los filtros de fila van en WHERE.

**7. Comillas dobles vs. simples.**
En SQL estándar las cadenas van con comillas **simples** (`'Zaragoza'`). MySQL es permisivo con las dobles; otros gestores, como PostgreSQL, las reservan para identificadores y te darán `column "Zaragoza" does not exist`.

**8. `ERROR 1222: The used SELECT statements have a different number of columns`**
Las ramas de un UNION no tienen el mismo número de columnas (ver apartado 9). Solución: alinear las listas de columnas rama a rama, rellenando con `NULL` o literales donde una rama no tenga el dato. Y revisa de paso que los *tipos* casen posición a posición: eso MySQL no siempre lo avisa — lo convierte en silencio.

**9. `ERROR 1064: You have an error in your SQL syntax; ... near '...' at line N`**
Error de escritura: una palabra clave con una errata, una coma de más o de menos, un comentario `--` sin su espacio. El mensaje no dice qué está mal, pero sí **dónde**: el texto que sigue a `near` es el punto en el que MySQL dejó de entender, y el fallo está ahí o justo antes. `SELECT nombre, FROM productos;` responde `near 'FROM productos'`: lo que sobra es la coma anterior.

**10. `ERROR 1054: Unknown column '...' in '...'`**
Has nombrado una columna que no existe en las tablas de la consulta. Suele ser una errata, o un alias de columna usado en el `WHERE`: el alias nace en el SELECT, que se evalúa después (repasa el orden del apartado 6).

**11. `ERROR 1046: No database selected` y `ERROR 1146: Table '...' doesn't exist`**
El primero: en esta sesión no has ejecutado `USE tiendadaw;`. El segundo: el nombre de la tabla está mal escrito, o estás en otra base de datos; `SHOW TABLES;` te dice qué hay en la que tienes elegida.

**12. `ERROR 1242: Subquery returns more than 1 row`**
Has comparado con `=`, `<` o `>` contra una subconsulta que devuelve varias filas, y esos operadores esperan un solo valor (la forma (a) del apartado 8). O la subconsulta debía devolver uno solo —le falta un agregado o un filtro— o lo que querías era `IN`.

**13. `ERROR 1064` cerca de un `SELECT` que está bien escrito**
Suele faltar el `;` de la consulta anterior. Sin él, MySQL lee las dos consultas como una sola y deja de entender donde empieza la segunda: por eso el texto que sigue a `near` es el principio de una consulta correcta.

**14. `ERROR 1248: Every derived table must have its own alias`**
Una subconsulta en el `FROM` no lleva alias. Se le pone uno detrás del paréntesis de cierre, `) AS t`, como en el apartado 8.

---

<div style="page-break-before: always;"></div>

## Apartado 12. La IA en esta unidad

Un asistente de IA escribe consultas SELECT correctas para casos sencillos con total soltura, y lo sabéis. Uso razonable en esta unidad: pedirle consultas alternativas a la tuya para comparar enfoques, o que te explique una consulta que no entiendes. Lo que es responsabilidad tuya, la use quien la use: (1) **verificar el resultado contra los datos** — ejecuta la consulta sobre el juego de datos del apartado 0 y comprueba con casos que conozcas que devuelve lo que debe, especialmente con los NULL de Sara y con las filas sin pareja en los JOIN, que es donde más falla el código generado; (2) **poder explicar cada cláusula**. En la defensa de la práctica se te pedirá justificar por qué un JOIN es LEFT y no INNER, reescribir una subconsulta como JOIN, elegir entre UNION y UNION ALL, o interpretar el EXPLAIN de una de tus consultas, con el guion cerrado. "Me lo dio la IA" no es una explicación; "lo verifiqué así" sí lo es.

---

<div style="page-break-before: always;"></div>

## Apartado 13. Actividad evaluativa final

**Contexto:** la dirección de TiendaDAW te pide un pequeño cuadro de mando de ventas y una revisión de rendimiento. Trabajas sobre el esquema y los datos del apartado 0 (para AE10 necesitas además el histórico del apartado 10.1). **Tiempo estimado:** 2 horas 30 minutos. **Entrega:** un único script `.sql` con las consultas numeradas y comentadas, por el canal vigente de la evaluación según el escalonado publicado en la programación — consulta el [kit de arranque de la UD0](ud0-presentacion.md) y el manual del alumnado; en caso de duda, manda lo anunciado en el Classroom del módulo. Cada consulta debe ejecutar sin errores y devolver exactamente lo pedido — se corrige ejecutando.

**Calificación:** 10 ejercicios, **1 punto cada uno** (nota sobre 10). Cada ejercicio indica el criterio de evaluación oficial que evalúa (RA3 del módulo 0484, redacción del RD 405/2023). La dificultad es creciente: los primeros consolidan, los últimos distinguen. El CE **RA3.a** (herramientas y sentencias) se evalúa en la defensa de esta práctica y en la prueba escrita, no en el script.

- **AE1.** *(RA3.b)* "Buscador del catálogo": productos disponibles (con stock) cuyo nombre contenga una palabra dada (usa `'usb'` para la entrega), mostrando nombre, categoría y precio con IVA (21%, redondeado a 2 decimales), ordenados del más barato al más caro.
- **AE2.** *(RA3.b)* Ficha de clientes para atención al cliente: nombre, email, provincia (mostrando `'(desconocida)'` si no consta) y años completos como cliente.
- **AE3.** *(RA3.e)* Resumen por pedido: id, número de líneas y unidades totales, pero solo de los pedidos con 2 o más líneas.
- **AE4.** *(RA3.c, RA3.e)* Ticket medio por cliente: para cada cliente con compras, número de pedidos y gasto medio por pedido (dos decimales). Cuidado: el gasto medio por pedido no es el gasto total entre líneas, sino entre pedidos.
- **AE5.** *(RA3.d, RA3.e)* Informe de ventas por categoría: para cada categoría, unidades vendidas e importe facturado, ordenado por importe descendente. Las categorías sin ventas deben aparecer con 0 en ambas columnas — decide y justifica en un comentario el tipo de JOIN.
- **AE6.** *(RA3.d)* "Clientes dormidos": clientes cuyo último pedido es anterior al 1 de junio de 2026 **o** que no han comprado nunca, con nombre, email y fecha del último pedido (NULL si no existe). Una sola consulta.
- **AE7.** *(RA3.g)* Panel de incidencias del catálogo: una sola consulta con múltiples selecciones que devuelva las columnas (`incidencia`, `nombre`, `stock`), apilando los productos agotados con la etiqueta `'AGOTADO'` y los productos que nunca se han vendido con la etiqueta `'SIN VENTAS'`, ordenado por incidencia y nombre. Justifica en un comentario tu elección entre `UNION` y `UNION ALL` y si aquí cambiaría algo el resultado.
- **AE8.** *(RA3.f, RA3.e)* El producto estrella: nombre del producto con más unidades vendidas, resuelto **dos veces**: una con `ORDER BY ... LIMIT` y otra con subconsulta (sin LIMIT). Comenta en el script qué pasaría en cada versión si hubiera empate, y comprueba si lo hay en estos datos.
- **AE9.** *(RA3.f)* Pregunta de razonamiento (respuesta en comentario, 5-8 líneas): un compañero propone `SELECT c.nombre FROM clientes c WHERE c.id NOT IN (SELECT p.cliente_id FROM pedidos p WHERE p.fecha >= '2026-06-01');` para obtener los clientes sin compras desde junio. Explica en qué situación de datos esta consulta dejaría de funcionar correctamente, por qué, y escribe la versión segura.
- **AE10.** *(RA3.h)* Auditoría de rendimiento sobre `pedidos_hist` (script del apartado 10.1): te pasan la consulta lenta `SELECT COUNT(*) FROM pedidos_hist WHERE YEAR(fecha) = 2026;`. Entrega, en este orden y con los EXPLAIN documentados en comentarios: (1) el plan de la consulta original anotando `type`, `key` y `rows`; (2) el índice adecuado; (3) la reescritura sargable; (4) el plan de la versión final con la comparación antes/después. Se corrige ejecutando el bloque completo.

---

<div style="page-break-before: always;"></div>

## Apartado 14. Para ampliar

- [Manual de referencia de MySQL 8 — capítulo *SELECT Statement*](https://dev.mysql.com/doc/refman/8.4/en/select.html).
- Manual de referencia de MySQL 8 — [*Set Operations* (UNION, INTERSECT, EXCEPT)](https://dev.mysql.com/doc/refman/8.4/en/set-operations.html) y [*EXPLAIN Output Format*](https://dev.mysql.com/doc/refman/8.4/en/explain-output.html).
- [Documentación de PostgreSQL — *Queries*](https://www.postgresql.org/docs/current/queries.html), útil para contrastar: es otro gestor muy extendido y más estricto con el estándar.
- [Estándar de estilo SQL del módulo](../recursos/estandar-estilo-sql.md) — las convenciones con las que se escribe y se corrige todo el SQL del curso.
