# UD6. Acceso a datos desde el servidor (conexiones, capa de persistencia/ORM como herramienta)

**Módulo 0613 — Desarrollo Web en Entorno Servidor · 2.º DAW · 22 horas · 2.ª evaluación**

**Vinculación con el resultado de aprendizaje.** Esta unidad trabaja completo el **RA6** (RD 686/2010 en la redacción dada por el RD 405/2023): *"Desarrolla aplicaciones web de acceso a almacenes de datos, aplicando medidas para mantener la seguridad y la integridad de la información"*. El verbo es **desarrolla**, y lleva dos condiciones. La **seguridad** es que nadie pueda leer ni cambiar lo que no le toca: el usuario con los permisos justos, las contraseñas fuera del repositorio y las consultas preparadas. La **integridad** es que los datos sigan siendo verdad cuando algo falla o cuando dos personas escriben a la vez: las restricciones de las tablas y las transacciones. El acceso a datos lo escribes tú, con PDO, sobre una base de datos MySQL. Las herramientas que lo escriben por ti, los ORM, las **analizas** en el apartado 9.

| CE | Qué exige (resumen) | Apartado donde se trabaja |
|---|---|---|
| RA6.a | Analizar las tecnologías que permiten el acceso mediante programación a la información disponible en almacenes de datos | Apartados 1 y 9 |
| RA6.b | Crear aplicaciones que establezcan conexiones con bases de datos | Apartado 3 (y el «Entorno de trabajo») |
| RA6.c | Recuperar información almacenada en bases de datos | Apartado 4 |
| RA6.d | Publicar en aplicaciones web la información recuperada | Apartado 6 |
| RA6.e | Utilizar conjuntos de datos para almacenar la información | Apartado 5 |
| RA6.f | Crear aplicaciones web que permitan la actualización y la eliminación de información disponible en una base de datos | Apartados 7 y 8 |
| RA6.g | Probar y documentar las aplicaciones web | Apartado 10 |

**Al terminar esta unidad sabrás:** explicar qué le falta a un fichero para guardar los datos de una aplicación con varios usuarios, y elegir con criterios entre las tecnologías de acceso a datos; leer el esquema de una base de datos como un conjunto de reglas que el gestor hace cumplir; dar a tu aplicación un usuario con los permisos justos y una **conexión** creada en un solo sitio; preguntar con **consultas preparadas**, sin que un dato de fuera pueda cambiar la pregunta; leer lo que vuelve como filas, como datos sueltos o como objetos de tu modelo; publicar esos datos en las páginas de siempre; **guardar, cambiar y borrar** con sus comprobaciones; agrupar en una **transacción** los cambios que tienen que ocurrir juntos; probar una aplicación con base de datos sin estropear sus datos, y documentarla para que otra persona la ponga en marcha.

## Entorno de trabajo de la unidad

**Qué sigue igual.** Visual Studio Code con PHP Server en el **puerto 3000**, Chrome con sus herramientas (`F12`), el terminal, que en Windows es Git Bash, y la raíz de tu repositorio abierta en VS Code. `php -l` antes de ejecutar, siempre. Los bloques de los ejemplos se leen como en la UD5: `view-source:`, «Red ›», «Formulario enviado a…» y «Buscar en archivos».

**Qué cambia.** Por primera vez en el módulo **instalas un programa**: MySQL, el gestor de bases de datos que usaste en primero, y Workbench, su ventana. Y activas en PHP la pieza que sabe hablar con él. Son ocho pasos. Se hacen una vez, en la primera sesión de la unidad, y cada uno termina con una comprobación. No pases al siguiente hasta que salga.

**Tres palabras antes de empezar.**

- El **servidor de MySQL** es el programa que guarda los datos y contesta a las preguntas. No tiene ventana. Arranca con el equipo y se queda **escuchando** en el puerto 3306, igual que PHP Server escucha en el 3000.
- Un **cliente** es cualquier programa que le hace preguntas a ese servidor. Workbench es un cliente. Desde esta unidad, tu aplicación PHP también.
- El **controlador** (*driver*) es la pieza de PHP que sabe hablar con un gestor concreto. PHP habla con las bases de datos a través de PDO, la clase que usaste en el apartado 9 de la UD3, y PDO necesita un controlador por cada gestor. El de MySQL se llama `pdo_mysql`. Viene con PHP, pero apagado: es una **extensión**, una de las piezas opcionales que nombró el «Entorno de trabajo» de la UD5.

**Desde dónde se escriben las órdenes.** Las de este entorno, desde **la raíz del repositorio**, que es donde se abre el terminal de VS Code.

### Paso 1. Instala MySQL Server y MySQL Workbench

Sigue la guía [Instalación de MySQL Server y MySQL Workbench](../recursos/instalacion-mysql-workbench.md), que es la de primero: sus apartados 1, 2 (el 2.1 y el 2.2), 4, 5 y 6, en ese orden. Tres cosas que tienes que saber antes de abrirla:

- **La versión.** MySQL Server, serie **8.4 LTS**. La página de descargas propone otra más nueva: cámbiala en «Select Version», como dice el paso 1 del apartado 2.1 de la guía.
- **La contraseña de `root`.** `root` es el administrador del servidor: puede hacerlo todo. En la pantalla «Accounts and Roles» del instalador eliges su contraseña, y es tuya: invéntala. Guárdala en un gestor de contraseñas o en un fichero de texto que esté **fuera de la carpeta del repositorio**, como hiciste con tu clave de Groq. No la escribas en ningún fichero del repositorio, ni siquiera en uno que no se suba: tu aplicación no la va a usar nunca.
- **El permiso de administrador.** Los instaladores piden la contraseña de administrador del equipo, que no es la de `root`. En el aula te la da el docente.

**Tiene que salir** la comprobación del apartado 6 de la guía. En Workbench, con la conexión de `root`, `SELECT VERSION(), @@sql_mode;` devuelve una fila: una versión que empieza por `8.4` y una lista en la que está `ONLY_FULL_GROUP_BY`.

**Si no sale**, mira el apartado 7 de la guía, «Si algo no funciona». Si el instalador te enseña una pantalla que la guía no nombra, deja lo que venga marcado y apúntala: te la pide el E1.

### Paso 2. Comprueba que el servidor está en marcha

En Windows, el servidor de MySQL es un **servicio**: un programa que arranca con el equipo y trabaja sin ventana. Pulsa `Win+R`, escribe `services.msc` y pulsa Intro. En la lista, busca el que empieza por «MySQL» (el instalador propone el nombre `MySQL84`).

**Tiene que salir** «En ejecución» en la columna **Estado** y «Automático» en **Tipo de inicio**.

**Si no sale**, botón derecho sobre el servicio y **Iniciar**. Si esa opción está apagada, cierra la ventana y ábrela con permiso de administrador: busca «Servicios» en el menú Inicio, botón derecho, **Ejecutar como administrador**. Si el servicio no está en la lista, MySQL Configurator no terminó su trabajo: ábrelo desde el menú Inicio y llega hasta el final de «Apply Configuration», como dice la guía.

No hay que mirarlo cada día. Pero cuando tu aplicación diga que no puede conectar, este es el primer sitio donde se mira.

### Paso 3. Activa el controlador en PHP

Pregúntale a PHP qué controladores tiene PDO. `php -r` ejecuta el código que va entre las comillas, sin necesidad de un fichero:

```
$ php -r 'echo "controladores: [", implode(",", PDO::getAvailableDrivers()), "]\n";'
controladores: []
```

Los corchetes vacíos dicen que PDO no sabe hablar todavía con ningún gestor. Si en los tuyos ya pone `mysql`, este paso está hecho: pasa al 4.

PHP lee su configuración de un fichero de texto, el `php.ini`, cada vez que arranca. Para saber cuál lee, escribe `php --ini` y busca la línea que empieza por `Loaded Configuration File:`. Lo que hay a su derecha es la ruta del fichero. En los equipos del aula es `C:\Program Files\php\php.ini`.

Ese fichero está en `Program Files`, y Windows solo deja escribir ahí a un administrador. Se edita así:

1. **Haz una copia.** En el Explorador de archivos, ve a la carpeta del fichero, cópialo y pégalo allí mismo. Windows pide el permiso de administrador y deja la copia junto al original. Si algo sale mal, esa copia es el fichero de antes.
2. **Abre el Bloc de notas como administrador.** Búscalo en el menú Inicio, botón derecho, **Ejecutar como administrador**.
3. **Abre el fichero** desde el Bloc de notas: **Archivo → Abrir**, y pega la ruta entera en «Nombre de archivo».
4. **Busca**, con **Edición → Buscar**, el texto `extension=pdo_mysql`. Si lo encuentras con un punto y coma delante, esa línea está apagada: en un `php.ini`, lo que sigue a un punto y coma es un comentario. Si lo encuentras sin punto y coma, ya está activo: no lo repitas.
5. **Añade al final** del fichero estas tres líneas, o las que falten, y guarda:

```ini
; UD6: PDO con MySQL
extension=pdo_mysql
extension=openssl
```

La primera es un comentario, para que quien abra el fichero sepa de dónde salen las otras dos. `extension=pdo_mysql` carga el controlador. `extension=openssl` carga las funciones de cifrado de PHP, que se usan al identificarse ante el servidor.

**Tiene que salir**, al repetir la orden del principio:

```
$ php -r 'echo "controladores: [", implode(",", PDO::getAvailableDrivers()), "]\n";'
controladores: [mysql]
```

No hace falta cerrar el terminal: cada `php` que lanzas vuelve a leer el `php.ini`. PHP Server sí hay que reiniciarlo, con `PHP Server: Reload server`, porque su PHP ya estaba arrancado.

**Si no sale:**

| Qué ves | Qué es | Qué hacer |
|---|---|---|
| Los corchetes siguen vacíos | Has editado otro fichero, o no se guardó | Repite `php --ini` y compara la ruta. Abre el fichero y mira si las líneas están al final |
| Un aviso con `Unable to load dynamic library` | PHP no encuentra la extensión en su carpeta | Busca en el `php.ini` la línea de `extension_dir`. Tiene que estar sin punto y coma delante: `extension_dir = "ext"` |
| Un aviso con `Module "pdo_mysql" is already loaded` | La línea está dos veces en el fichero | Borra una de las dos |

### Paso 4. Copia los ficheros del entorno

En el repositorio de recursos (enlace en Classroom), la carpeta `ud6/entorno/` trae cuatro ficheros. Crea una carpeta `ud6/` en la raíz de tu repositorio y cópialos dentro, respetando las carpetas:

```
ud6/
├── comprobar-entorno.php
├── config/
│   └── config.local.ejemplo.php
└── datos/
    ├── crear-bd.sql
    └── crear-usuario.ejemplo.sql
```

**Tiene que salir:**

```
$ find ud6 -type f | sort
ud6/comprobar-entorno.php
ud6/config/config.local.ejemplo.php
ud6/datos/crear-bd.sql
ud6/datos/crear-usuario.ejemplo.sql
```

Dos de esos ficheros son **ejemplos**. En los pasos 6 y 7 los copias y rellenas cada copia con una contraseña, y esas copias no se suben nunca. Díselo a Git antes de crearlas. Abre el `.gitignore` de la raíz de tu repositorio, el del apartado 9 de la UD5, y añade al final estas dos líneas:

```
ud6/config/config.local.php
ud6/datos/crear-usuario.sql
```

El resto de la aplicación llega en el apartado 3.

### Paso 5. Crea la base de datos

`ud6/datos/crear-bd.sql` es un guion de SQL: crea la base de datos `club`, sus tres tablas y sus datos. Lo lees entero en el apartado 2. Ahora solo lo cargas, **como `root`**, de una de estas dos maneras.

- **Con Workbench.** Abre tu conexión de `root`. Con el primer botón de la barra de la pestaña (*Open a script file in this editor*) elige el fichero, y ejecútalo entero con el primer rayo. Es el apartado 5 de la guía. En el panel *Output* no tiene que quedar ninguna línea con error.
- **Con el cliente del terminal.** Con el servidor se instala también un cliente de texto, `mysql`. En Git Bash, desde la raíz del repositorio, escribe `winpty "/c/Program Files/MySQL/MySQL Server 8.4/bin/mysql.exe" -u root -p`. Te pide la contraseña de `root`, que no se ve mientras la tecleas. Cuando aparezca el indicador `mysql>`, escribe `source ud6/datos/crear-bd.sql` y, al terminar, `exit`. `winpty` es un puente entre Git Bash y los programas de Windows que piden datos por teclado. Si con él la orden da un error, prueba sin él.

**Tiene que salir**, en una pestaña de consulta de Workbench o en el indicador `mysql>`:

```sql
SELECT (SELECT COUNT(*) FROM club.usuarios) AS usuarios, (SELECT COUNT(*) FROM club.salidas) AS salidas, (SELECT COUNT(*) FROM club.inscripciones) AS inscripciones;
```

```
+----------+---------+---------------+
| usuarios | salidas | inscripciones |
+----------+---------+---------------+
|        8 |      12 |             0 |
+----------+---------+---------------+
```

Así enseña los resultados el cliente del terminal. En Workbench verás los mismos datos en la rejilla.

**Si no sale**, lee el primer error del panel *Output*. Si dice `Access denied`, has ejecutado el guion desde una conexión que no es la de `root`.

Cargar el guion otra vez no estropea nada. Empieza borrando la base de datos, así que la deja como el primer día. Es tu botón de «volver a empezar» para toda la unidad.

### Paso 6. Crea el usuario de la aplicación

Tu aplicación no va a entrar en MySQL como `root`. Tendrá su propio usuario, `club`, que solo puede leer y escribir filas de la base de datos `club`. El porqué está en el apartado 2.

1. Copia `ud6/datos/crear-usuario.ejemplo.sql` como `ud6/datos/crear-usuario.sql`.
2. En la copia, cambia `ESCRIBE-AQUI-TU-CONTRASEÑA` por una contraseña inventada para este usuario. Que no sea la de `root`.
3. Carga la copia como `root`, igual que en el paso 5.

**Tiene que salir**, como `root`:

```sql
SHOW GRANTS FOR 'club'@'localhost';
```

```
+------------------------------------------------------------------------+
| Grants for club@localhost                                              |
+------------------------------------------------------------------------+
| GRANT USAGE ON *.* TO `club`@`localhost`                               |
| GRANT SELECT, INSERT, UPDATE, DELETE ON `club`.* TO `club`@`localhost` |
+------------------------------------------------------------------------+
```

**Si no sale**, mira que hayas cargado la copia y no el ejemplo. Y un aviso para más adelante: si un día cambias la contraseña en `crear-usuario.sql` y lo vuelves a cargar, la contraseña **no cambia**. El guion solo crea el usuario si no existe. Para cambiarla, ejecuta como `root` `ALTER USER 'club'@'localhost' IDENTIFIED BY 'la-nueva';`.

### Paso 7. Dile la contraseña a tu aplicación

Copia `ud6/config/config.local.ejemplo.php` como `ud6/config/config.local.php`. Es el fichero local del apartado 9 de la UD5: lo que cambia en tu equipo y no se sube. El ejemplo es este:

```php
<?php
// config/config.local.ejemplo.php — copia este fichero como config.local.php y deja solo lo que cambia en TU equipo.
// config.local.php no se sube al repositorio: está en .gitignore. Aquí va la contraseña de la base de datos, y solo aquí.
return [
    'bd_clave'   => 'ESCRIBE-AQUI-TU-CONTRASEÑA',             // la del usuario club, la misma que pusiste en crear-usuario.sql
    'depuracion' => true,
];
```

En la copia, pon en `bd_clave` la contraseña del paso 6, entre las comillas.

**Tiene que salir**, con las dos copias ya creadas:

```
$ git status --short -uall
 M .gitignore
?? ud6/comprobar-entorno.php
?? ud6/config/config.local.ejemplo.php
?? ud6/datos/crear-bd.sql
?? ud6/datos/crear-usuario.ejemplo.sql
```

`git status --short` lista lo que Git ve distinto de lo último confirmado. Con `-uall` nombra uno a uno los ficheros nuevos, en lugar de resumirlos en su carpeta. Están los cuatro del paso 4 y el `.gitignore`, que has cambiado. **No están** `config.local.php` ni `crear-usuario.sql`. En tu repositorio puede haber más líneas: lo que importa es que esos dos no aparezcan.

**Si alguno de los dos aparece**, su línea del `.gitignore` no coincide letra a letra con su ruta.

### Paso 8. La comprobación final: PHP entra en MySQL

```
$ php ud6/comprobar-entorno.php
  bien   PHP tiene el controlador de MySQL (pdo_mysql)
  bien   config.local.php existe y tiene una contraseña
  bien   PHP entra en MySQL
  bien   como club@localhost
  bien   el servidor es MySQL 8.4
  bien   con los permisos justos: leer y escribir filas en club, y nada más
  bien   8 usuarios y 12 salidas
  bien   las eñes y las tildes han llegado enteras: Cañón de Añisclo

Entorno preparado.
```

`comprobar-entorno.php` repasa los pasos en orden, sin cambiar nada: el controlador (paso 3), tu fichero local (paso 7), la conexión (pasos 2, 5 y 6), quién ha entrado y con qué permisos (paso 6) y los datos (paso 5). No está impreso aquí porque usa lo que vas a aprender en el apartado 3: ábrelo cuando lo termines.

**Si no sale**, el guion se para en lo primero que falta y dice a qué paso volver. Así se ve cuando la contraseña de `config.local.php` no es la del paso 6:

```
$ php ud6/comprobar-entorno.php
  bien   PHP tiene el controlador de MySQL (pdo_mysql)
  bien   config.local.php existe y tiene una contraseña
  FALTA  PHP no ha podido entrar en MySQL: SQLSTATE[HY000] [1045] Access denied for user 'club'@'localhost' (using password: YES)

El servidor contesta, pero no acepta ese usuario con esa contraseña. Tiene que ser la misma en crear-usuario.sql y en config.local.php: pasos 6 y 7.
```

El texto que empieza por `SQLSTATE` es el mensaje de MySQL, tal como lo recibe PHP. El número entre corchetes, `1045`, es el del error. La unidad te enseñará a leerlos.

Guarda esta orden. Vale para toda la unidad: cuando algo de la base de datos no responda, empieza por ella.

### Para toda la unidad

**Qué sirve PHP Server en cada apartado.** El ajuste está en `.vscode/settings.json`, en la raíz del repositorio, como en la UD5. Después de cambiarlo, `PHP Server: Reload server`.

| Qué estás haciendo | `phpserver.relativePath` | Direcciones |
|---|---|---|
| El apartado 1, que mira tu aplicación de la UD5 | `ud5/publico` | `http://localhost:3000/salidas` |
| Los apartados 2 y 4 | No hace falta servidor web | Workbench, y `php fichero.php` desde `ud6/` |
| El apartado 3 y, después, siempre que haga falta el navegador | `ud6/publico` | `http://localhost:3000/salidas` |

**Tu punto de partida.** El caso hilo sigue siendo el **Club de Montaña Os Ibones** (ficticio). Sus datos pasan de los ficheros a una base de datos, y la aplicación es la que terminaste en la UD5. No la necesitas hasta el apartado 3, que empieza diciendo cómo llevarla a `ud6/`.

**Si trabajas también en casa.** Son los mismos ocho pasos en tu equipo, enteros: los ficheros locales y la base de datos no viajan con el repositorio. Dos cosas pueden cambiar en Windows. Tu `php.ini` puede estar en otra carpeta: la dice `php --ini`. Y si esa orden contesta `(none)`, tu PHP no carga ninguno: en su carpeta hay uno de muestra, `php.ini-development`. Cópialo allí mismo con el nombre `php.ini` y quítale el punto y coma a la línea `;extension_dir = "ext"`. En macOS y Linux cambian la instalación (el apartado 3 de la guía para macOS y el 8 para Linux), el paso 2 y la ruta del `php.ini`. Y mira la lista de controladores antes de tocar nada, porque puede que `mysql` ya esté. Si tu servidor no es de la serie 8.4, `comprobar-entorno.php` te lo avisa.

**Tres fronteras de alcance.**

- **Diseñar bases de datos y escribir SQL** es materia del módulo de Bases de Datos. Aquí las tablas se te dan hechas, y el SQL de cada consulta se escribe con lo que ya sabes. Lo nuevo es lo que PHP hace con él.
- **No se instala ningún framework**, ni Composer.
- **Laravel y su ORM se leen**, en el apartado 9. No se ejecutan en esta unidad.

**Ejercicios del entorno.**

- **E1.** Monta el entorno en tu equipo, paso a paso. Entrega la salida de `php ud6/comprobar-entorno.php`, la de `git status --short -uall` y una nota con dos datos: cuántos minutos te ha llevado el paso 1 y qué pantallas del instalador no coincidían con la guía.
- **E2.** Provoca tres fallos, uno cada vez, y deshaz cada uno antes de pasar al siguiente: (a) cambia una letra de `bd_clave` en tu `config.local.php`; (b) para el servicio de MySQL, con **Detener** en la ventana del paso 2; (c) pon un punto y coma delante de `extension=pdo_mysql` en el `php.ini`. Después de cada uno ejecuta `php ud6/comprobar-entorno.php`. Entrega, de cada fallo, la línea que empieza por `FALTA`, el número que va entre corchetes, si lo hay, y el paso al que te manda. En el fallo (b), el texto que sigue al número lo escribe Windows.

<div style="page-break-before: always;"></div>

## Apartado 1. Lo que el club olvida: por qué una base de datos y con qué se habla con ella

Tu aplicación de la UD5 está bien repartida, y aun así olvida cosas. Antes de arreglarlo, míralo. Pon el servidor en `ud5/publico` (la primera fila de la tabla del «Entorno de trabajo»).

**Ejemplo trabajado: dos ventanas.** En la ventana normal entra Lucía (`lucia.ramos`). En una de incógnito, Jorge (`jorge.aisa`). La contraseña de los dos es la de los socios, `ibones2026`. Los dos miran la ficha del Cañón de Añisclo, y Lucía se apunta:

```
view-source:http://localhost:3000/salidas/2 — como lucia.ramos
    <dt>Libres</dt><dd>6</dd>
    <button type="submit">Inscribirme</button>

Formulario enviado a http://localhost:3000/salidas/2/inscripcion — como lucia.ramos
Campos: ningún campo
HTTP/1.1 302 Found
Location: /salidas/2

view-source:http://localhost:3000/salidas/2 — como lucia.ramos
<p class="aviso">Inscripción registrada en Cañón de Añisclo.</p>
    <dt>Libres</dt><dd>6</dd>
<p class="nota">Ya estás en esta salida.</p>

view-source:http://localhost:3000/salidas/2 — como jorge.aisa, en la ventana de incógnito
    <dt>Libres</dt><dd>6</dd>
    <button type="submit">Inscribirme</button>
```

Lee los cuatro bloques en orden.

1. Antes de apuntarse, Lucía ve 6 plazas libres y el botón.
2. Pulsa el botón. El `302` es la redirección de siempre: la inscripción se ha aceptado.
3. Su ficha lo confirma, «Ya estás en esta salida». Pero las libres siguen siendo 6.
4. Jorge, en su ventana, ve 6 libres y el botón. Para él no ha pasado nada.

Ahora Lucía pulsa «Salir» y vuelve a entrar:

```
view-source:http://localhost:3000/salidas/2 — como lucia.ramos, después de salir y volver a entrar
    <dt>Libres</dt><dd>6</dd>
    <button type="submit">Inscribirme</button>
```

El botón está otra vez. Su inscripción ha desaparecido.

Son tres olvidos, y los tres tienen la misma causa.

- **Jorge no se entera.** La inscripción se guardó en la sesión de Lucía. Lo hace `RegistroEnSesion`, la clase del apartado 10 de la UD5. Una sesión es de un solo navegador.
- **Las plazas no bajan.** Salen de `datos/salidas.php`, y nadie escribe en ese fichero.
- **Lucía tampoco lo conserva.** Al salir se destruye su sesión, y con ella lo apuntado.

Hay un cuarto que ya conoces: cuando una monitora publica una salida, la aplicación dice «publicada» y no la guarda en ningún sitio.

**Qué le falta a un fichero.** Podrías escribir en el fichero, como hizo la UD3 con el JSON de usuarios. Arreglaría el primer olvido y dejaría tres problemas.

- **Dos escrituras a la vez.** Lucía y Jorge se apuntan en el mismo segundo. Cada petición lee el fichero y encuentra 9 inscritos, suma uno y escribe 10. Se han apuntado dos personas y el fichero dice 10. La segunda escritura ha pisado a la primera y nadie ha avisado.
- **Las preguntas.** «¿A qué salidas va Lucía?» o «¿cuántas plazas quedan en total?» obligan a leer el fichero entero y a recorrerlo con un bucle escrito para cada pregunta.
- **Las reglas.** Un fichero guarda lo que le den. Si un programa escribe 31 inscritos en una salida de 25 plazas, el fichero lo acepta.

Un **gestor de bases de datos** es un programa hecho para esas tres cosas. Pone en fila a quienes escriben a la vez, contesta a preguntas escritas en SQL y se niega a guardar lo que incumple las reglas que le hayas dado.

**La tentación** es «con un JSON me vale». Vale mientras escriba una sola persona y nadie pregunte nada. La web de un club con socios que se apuntan desde su casa no es ese caso.

**Cómo se comprueba.** Con la prueba de las dos ventanas. La repetirás en el apartado 8, con la base de datos puesta: Jorge verá una plaza menos, y Lucía seguirá apuntada después de salir y volver a entrar.

**Con qué habla PHP con una base de datos.** Hay tres tecnologías, de menos a más capas.

| | Extensión propia del gestor | PDO | Un ORM |
|---|---|---|---|
| Qué es | Funciones de PHP hechas para un solo gestor. La de MySQL se llama `mysqli` | Una clase de PHP con la misma forma para todos los gestores, y un controlador para cada uno | Una librería que se instala aparte y trabaja encima de una de las dos anteriores. Eloquent, la de Laravel, es una |
| Quién escribe el SQL | Tú | Tú | La librería, a partir de llamadas a métodos |
| Si mañana cambia el gestor | Se reescribe todo el acceso a datos | Cambian la dirección de la base de datos y lo que el SQL tenga de particular | Cambia la configuración |
| Qué hay que instalar | Activar una extensión | Activar una extensión | Composer y la librería |
| Qué puedes no saber | Nada: lo escribes todo | Nada: lo escribes todo | Qué SQL se lanza. Hay que aprender a mirarlo |

Un **ORM** (*Object-Relational Mapper*) es una librería que convierte filas en objetos y llamadas a métodos en SQL. Viste uno por lectura en el apartado 11 de la UD5: el modelo `Salida` de Laravel.

Aplicada al club: una aplicación pequeña, tres tablas y alguien que está aprendiendo cómo funciona el acceso a datos. **PDO** es la que enseña el mecanismo sin atarte a un gestor. Es la de esta unidad. El ORM vuelve en el apartado 9, cuando puedas emparejar cada cosa que hace con una consulta escrita por ti.

**El error típico** es elegir por costumbre: «es la que sale en el tutorial», «es la que usé la otra vez». Se elige con el caso delante y con criterios: cuántas tablas, cuánta gente programando, qué gestor y si puede cambiar, qué hay que instalar.

**Cómo se comprueba** una elección: se puede defender fila a fila con la tabla. Es el E4.

**Dónde vive el gestor: al lado de tu aplicación o dentro de ella.**

- **Cliente-servidor.** El gestor es un programa aparte, siempre en marcha, que escucha en un puerto. Los clientes se conectan a él con un usuario y una contraseña, y pueden ser varios a la vez. Los datos están en una carpeta suya, que tu aplicación no abre nunca. **MySQL** es de este tipo.
- **Embebido.** No hay programa aparte. El gestor es una librería que va dentro de PHP, y la base de datos entera es **un fichero** de tu proyecto. No hay instalación, ni usuarios, ni puerto. **SQLite** es de este tipo.

**El error típico** es creer que un gestor embebido «no es de verdad». SQLite tiene tablas, SQL y restricciones. Lo que no tiene es un programa que atienda a varios clientes por la red. Se elige por quién escribe y desde dónde: un solo programa en un solo equipo puede ir con un gestor embebido, y varios programas o varios equipos a la vez piden cliente-servidor.

Esta unidad usa MySQL. El apartado 9 enseña qué cambiaría con SQLite.

**Cómo se comprueba: dónde está el dato.** Pregúntaselo a tu servidor, en Workbench y como `root`: `SELECT @@datadir, @@port;`. Contesta con una carpeta del sistema, que no es de tu repositorio, y con el puerto 3306. Con un gestor embebido no hay a quién preguntar: el dato es un fichero que ves en tu carpeta.

**Ejercicios del apartado.**

- **E3.** Repite la prueba de las dos ventanas con otra salida y con otros dos socios. Entrega las líneas del código fuente que demuestran cada olvido y contesta: ¿qué dato se pierde en cada uno, y dónde estaba guardado?
- **E4.** Una tienda de material de montaña (ficticia) va a rehacer su web. Programan tres personas, habrá unas cuarenta tablas y el dueño no descarta cambiar de gestor. Copia la tabla de tecnologías y añádele una columna, «Para la tienda», con lo que supone cada fila en ese caso. Elige una tecnología y defiéndela en cinco líneas. Después di qué cambiaría en tu respuesta si programara una sola persona y hubiera cuatro tablas.
- **E5.** Clasifica estas cinco situaciones: ¿fichero, gestor embebido o gestor cliente-servidor? Da tu razón en una línea para cada una. (a) Las preferencias de un programa de escritorio: tema e idioma. (b) Las notas de una aplicación de móvil que funciona sin conexión. (c) La web de una librería que vende en línea, y el programa de su almacén, que lee los mismos pedidos. (d) Un guion que procesa una vez al mes un listado de 200 líneas. (e) La web del club.

<div style="page-break-before: always;"></div>

## Apartado 2. La base de datos del club: tres tablas, leídas enteras

En el paso 5 cargaste `crear-bd.sql` sin leerlo. Ahora se lee. El SQL lo conoces de primero, así que este apartado no lo explica. Explica qué significa cada decisión **para tu aplicación**.

Todo lo de este apartado se ejecuta en Workbench, con la conexión de `root`, salvo donde se diga otra cosa. Los resultados están impresos como los enseña el cliente del terminal. Los errores salen en el panel *Output*, con el mismo número y el mismo texto.

**El esquema** de una base de datos es su forma: qué tablas tiene, con qué columnas, de qué tipo y con qué reglas. Este es el del club, y el principio de sus datos:

```sql
-- datos/crear-bd.sql — la base de datos del Club de Montaña Os Ibones (datos de aula, ficticios)
-- Crea la base de datos, sus tres tablas y los datos de partida. Se puede ejecutar las veces que haga falta:
-- empieza borrando la base de datos, así que siempre deja lo mismo. Lo ejecuta root; la aplicación entra con otro usuario.

SET NAMES utf8mb4;   -- este fichero está en UTF-8: sin esta línea, según con qué programa se cargue, «Cañón» se guarda mal

DROP DATABASE IF EXISTS club;
CREATE DATABASE club CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
USE club;

CREATE TABLE usuarios (
    id      INT UNSIGNED NOT NULL AUTO_INCREMENT,
    usuario VARCHAR(30)  NOT NULL,
    nombre  VARCHAR(60)  NOT NULL,
    correo  VARCHAR(120) NOT NULL,
    rol     ENUM('socio', 'monitor', 'administracion') NOT NULL DEFAULT 'socio',
    hash    VARCHAR(255) NOT NULL,
    PRIMARY KEY (id),
    UNIQUE KEY uq_usuarios_usuario (usuario)
) ENGINE=InnoDB;

CREATE TABLE salidas (
    id         INT UNSIGNED      NOT NULL AUTO_INCREMENT,
    nombre     VARCHAR(80)       NOT NULL,
    fecha      DATE              NOT NULL,
    dificultad ENUM('baja', 'media', 'alta') NOT NULL,
    plazas     SMALLINT UNSIGNED NOT NULL,
    inscritos  SMALLINT UNSIGNED NOT NULL DEFAULT 0,
    PRIMARY KEY (id),
    CONSTRAINT ck_salidas_plazas    CHECK (plazas >= 1),
    CONSTRAINT ck_salidas_inscritos CHECK (inscritos <= plazas)
) ENGINE=InnoDB;

CREATE TABLE inscripciones (
    salida_id   INT UNSIGNED NOT NULL,
    usuario_id  INT UNSIGNED NOT NULL,
    apuntado_el DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (salida_id, usuario_id),
    CONSTRAINT fk_inscripciones_salida  FOREIGN KEY (salida_id)  REFERENCES salidas (id),
    CONSTRAINT fk_inscripciones_usuario FOREIGN KEY (usuario_id) REFERENCES usuarios (id)
) ENGINE=InnoDB;

INSERT INTO usuarios (id, usuario, nombre, correo, rol, hash) VALUES
    (1, 'lucia.ramos', 'Lucía Ramos', 'lucia.ramos@example.org', 'socio', '$2y$10$pl.c1VhKXo9QiPWHKOUH1OeIaq3s.UCkJ5zRED/O7d5uqkLA4OXv.'),
    -- … (7 filas más: están en el fichero)

INSERT INTO salidas (nombre, fecha, dificultad, plazas, inscritos) VALUES
    ('Ibón de Estanés', '2026-10-04', 'media', 20, 17),
    -- … (11 filas más: están en el fichero)
```

**Las cuatro órdenes de arriba no crean tablas, y las cuatro importan.**

- `SET NAMES utf8mb4;` dice en qué codificación está escrito lo que viene después. `utf8mb4` es el nombre que MySQL le da al UTF-8 completo. Sin esa línea, un programa que cargue el fichero creyendo que está en otra codificación guarda «CaÃ±Ã³n de AÃ±isclo» donde pone «Cañón de Añisclo», y no da ningún error. Por eso es la primera línea de todo guion de este módulo.
- `DROP DATABASE IF EXISTS club;` y `CREATE DATABASE club …` hacen que el guion empiece siempre de cero. Por eso se puede cargar las veces que haga falta.
- `COLLATE utf8mb4_0900_ai_ci` elige la **colación**: las reglas con las que MySQL compara y ordena los textos. Las letras del final dicen lo que no distingue: `ai`, las tildes (*accent insensitive*); `ci`, las mayúsculas (*case insensitive*). Lo notarás en el apartado 4, al buscar.
- `USE club;` hace que las tablas se creen dentro de esa base de datos.

**Las tablas guardan las reglas que ya escribiste en PHP.** Es lo más importante del guion. En la UD5, la clase `Salida` no dejaba crear una salida imposible, y la clase `Inscripciones` no dejaba apuntarse dos veces. Ahora la tabla tampoco deja guardarlo:

| La regla, en tu código | La misma regla, en la tabla |
|---|---|
| Una `Salida` no se crea con una dificultad inventada | `dificultad ENUM('baja', 'media', 'alta')` |
| Ni con menos de una plaza | `CHECK (plazas >= 1)` |
| Ni con más inscritos que plazas | `CHECK (inscritos <= plazas)` |
| `YaInscrito`: nadie se apunta dos veces a la misma salida | `PRIMARY KEY (salida_id, usuario_id)` en `inscripciones` |
| `SalidaNoEncontrada`: nadie se apunta a una salida que no existe | `FOREIGN KEY (salida_id) REFERENCES salidas (id)` |
| No hay dos cuentas con el mismo nombre de usuario (apartado 9 de la UD3) | `UNIQUE KEY uq_usuarios_usuario (usuario)` |

Una **restricción** es eso: una regla escrita en la tabla, que el gestor hace cumplir a todo el que escriba en ella. A tu aplicación, a Workbench y a cualquier otro programa que se conecte.

Cinco detalles más que tu código va a notar.

- `id INT UNSIGNED NOT NULL AUTO_INCREMENT`: el identificador lo pone MySQL, no tú. Empieza en 1.
- `fecha DATE`: a PHP le llegará como un texto, `'2026-10-18'`, igual que estaba en el fichero.
- `inscritos` sigue siendo una columna de `salidas`. El fichero de la UD5 traía 146 inscritos y el club solo tiene cinco socios con cuenta: esas personas no se pueden convertir en filas. Se conservan como un número, y la tabla `inscripciones` empieza vacía. Desde ahora, apuntarse serán dos escrituras: una fila nueva en `inscripciones` y un inscrito más en `salidas`. Es el trabajo del apartado 8.
- `apuntado_el DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP`: la hora de cada inscripción la pone MySQL si tú no la das.
- Cada restricción lleva **nombre**: `ck_salidas_inscritos`, `fk_inscripciones_salida`. Ese nombre es el que saldrá en el mensaje de error.

**El error típico con el esquema** es cambiar la base de datos a mano, con el ratón, en Workbench. En tu equipo funciona. En el de quien clone tu repositorio, no: su base de datos sale del guion, y el guion no sabe nada de tu cambio. Lo que se cambia es `crear-bd.sql`, y se vuelve a cargar.

**Cómo se comprueba** el esquema: cargando el guion y contando.

```sql
SELECT (SELECT COUNT(*) FROM usuarios) AS usuarios, (SELECT COUNT(*) FROM salidas) AS salidas, (SELECT COUNT(*) FROM salidas WHERE inscritos = plazas) AS completas, (SELECT SUM(inscritos) FROM salidas) AS inscritos, (SELECT COUNT(*) FROM inscripciones) AS inscripciones;
```

```
+----------+---------+-----------+-----------+---------------+
| usuarios | salidas | completas | inscritos | inscripciones |
+----------+---------+-----------+-----------+---------------+
|        8 |      12 |         3 |       146 |             0 |
+----------+---------+-----------+-----------+---------------+
```

Ocho cuentas y doce salidas, las de siempre. Tres completas: Peña Oroel, Ibones de Anayet y Basa de la Mora, como en la UD5. Y los 146 inscritos: 17 + 25 + 9 + 12 + 12 + 5 + 14 + 16 + 3 + 21 + 4 + 8 = 146.

**Ejemplo trabajado: tres filas imposibles.** Las restricciones se prueban intentando saltárselas. Primera: una salida con más inscritos que plazas.

```sql
INSERT INTO salidas (nombre, fecha, dificultad, plazas, inscritos) VALUES ('Prueba', '2027-01-17', 'baja', 10, 11);
```

```
ERROR 3819 (HY000): Check constraint 'ck_salidas_inscritos' is violated.
```

El mensaje nombra la restricción que lo ha parado, `ck_salidas_inscritos`: 11 no es menor ni igual que 10. La fila no se ha guardado. `3819` es el número que MySQL da a ese error.

Segunda: una inscripción a una salida que no existe.

```sql
INSERT INTO inscripciones (salida_id, usuario_id) VALUES (99, 1);
```

```
ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails (`club`.`inscripciones`, CONSTRAINT `fk_inscripciones_salida` FOREIGN KEY (`salida_id`) REFERENCES `salidas` (`id`))
```

Es largo, y se lee por el final. `fk_inscripciones_salida` es la clave ajena que falla: `salida_id` tiene que ser el `id` de una fila de `salidas`, y no hay ninguna con el 99.

Tercera: la misma inscripción, dos veces. Ejecuta esta línea una vez, y entra. Ejecútala otra vez:

```sql
INSERT INTO inscripciones (salida_id, usuario_id) VALUES (3, 1);
```

```
ERROR 1062 (23000): Duplicate entry '3-1' for key 'inscripciones.PRIMARY'
```

`'3-1'` es la pareja repetida: salida 3, usuario 1. `inscripciones.PRIMARY` es la clave primaria de esa tabla, que está hecha de las dos columnas.

Al terminar, **vuelve a cargar `crear-bd.sql`**: la primera inscripción de la tercera prueba sí se guardó, y hay que dejar la base de datos como estaba.

**El error típico con las restricciones** tiene dos formas. Una es fiarlo todo al formulario: «eso ya lo valido yo en PHP». La otra es la contraria: quitar la validación de PHP «porque ya está la tabla». Hacen falta las dos. PHP da el mensaje que entiende una persona, junto a su campo. La tabla para lo que a PHP se le escape, y lo que llegue por otro camino. Por eso se la llama **la segunda línea de defensa**.

**De los ficheros a las tablas.** Los datos del guion no están tecleados. Salen, con un programa, de los dos ficheros de la UD5: las mismas doce salidas y las mismas ocho cuentas, con los mismos hash. Por eso las contraseñas de aula siguen valiendo. Pasar datos de un almacén a otro se llama **migrar**.

Una cosa cambia, y la vas a notar en las direcciones: **el identificador**. En el fichero era la posición de la fila, de 0 a 11. En la tabla lo pone `AUTO_INCREMENT`, de 1 a 12. Cada salida tiene ahora el número de antes más uno. En el fichero, la posición 2 era Cañón de Añisclo. En la tabla:

```sql
SELECT id, nombre FROM salidas WHERE id IN (2, 3);
```

```
+----+---------------------+
| id | nombre              |
+----+---------------------+
|  2 | Peña Oroel          |
|  3 | Cañón de Añisclo    |
+----+---------------------+
```

`/salidas/2` será Peña Oroel, y el Cañón de Añisclo pasa a ser `/salidas/3`.

**El error típico al migrar** es cargar los datos dos veces. Un guion que solo tuviera los `INSERT` de las salidas, ejecutado dos veces, deja 24 salidas. El del club no puede duplicar, porque empieza borrando. **Se comprueba** cargándolo dos veces y repitiendo la consulta de los recuentos: tiene que dar lo mismo. Es el E8.

**El usuario de la aplicación.** Este es el fichero que copiaste en el paso 6:

```sql
-- datos/crear-usuario.ejemplo.sql — el usuario con el que entra la aplicación del club
-- 1. Copia este fichero como crear-usuario.sql (esa copia no se sube: está en .gitignore).
-- 2. En la copia, cambia ESCRIBE-AQUI-TU-CONTRASEÑA por una contraseña tuya. La misma va en config/config.local.php.
-- 3. Ejecútala una vez, como root, después de crear-bd.sql.
-- El usuario puede leer y escribir filas de la base de datos club. No puede crear ni borrar tablas, ni ver otras bases de datos.

CREATE USER IF NOT EXISTS 'club'@'localhost' IDENTIFIED BY 'ESCRIBE-AQUI-TU-CONTRASEÑA';
GRANT SELECT, INSERT, UPDATE, DELETE ON club.* TO 'club'@'localhost';
```

Son dos órdenes.

- `CREATE USER … 'club'@'localhost' IDENTIFIED BY '…'` crea el usuario con su contraseña. El nombre tiene dos partes: quién es, `club`, y desde dónde puede conectarse, `localhost`, este mismo equipo. Desde otro equipo, ese usuario no entra.
- `GRANT SELECT, INSERT, UPDATE, DELETE ON club.* TO …` le da cuatro permisos sobre todas las tablas de la base de datos `club`, que es lo que significa `club.*`. Son las cuatro cosas que una aplicación hace con filas: leerlas, añadirlas, cambiarlas y borrarlas.

Lo que no está escrito, no lo puede hacer: crear o borrar tablas, mirar otras bases de datos o crear usuarios.

**Para qué.** Es una medida de seguridad con nombre propio, el **mínimo privilegio**: cada programa entra con los permisos justos para hacer su trabajo. El día que tu aplicación tenga un fallo, y el apartado 4 enseña uno, el daño llega hasta donde llegan los permisos de su usuario. Con `club`, hasta las filas de tres tablas. Con `root`, hasta todas las bases de datos del servidor y todos sus usuarios.

| Quién | Para qué | Dónde vive su contraseña |
|---|---|---|
| `root` | Crear la base de datos y los usuarios, desde Workbench | En tu gestor de contraseñas, fuera del repositorio |
| `club` | Lo que hace la aplicación | En `config/config.local.php` y en `datos/crear-usuario.sql`, que no se suben |

**Cómo se comprueba.** Lo que puede hacer se lo preguntaste a MySQL en el paso 6, con `SHOW GRANTS`. Salieron dos líneas. La primera, `GRANT USAGE ON *.*`, no es un permiso: `USAGE` significa «puede entrar, y nada más». La segunda son sus cuatro permisos.

Lo que no puede hacer se comprueba intentándolo. Crea en Workbench una segunda conexión, como en el apartado 4 de la guía, con el nombre `club-ud6` y `club` en **Username**. Ábrela y ejecuta:

```sql
DROP TABLE inscripciones;
```

```
ERROR 1142 (42000): DROP command denied to user 'club'@'localhost' for table 'inscripciones'
```

`DROP command denied`: MySQL nombra la orden que ha rechazado, el usuario y la tabla. La tabla sigue ahí.

**La tentación** es poner `root` en la aplicación, «porque así funciona todo». Funciona todo, también lo que no debería poder hacerse nunca desde una página web.

**Ejercicios del apartado.**

- **E6.** Lee el esquema y decide, **antes de ejecutar nada**, cuáles de estas cuatro filas no entrarían y qué restricción las para. Después ejecútalas como `root` y compara cada mensaje con tu respuesta. Al terminar, vuelve a cargar `crear-bd.sql`. (a) Una salida `'Raquetas en Lizara'`, del `'2027-02-14'`, de dificultad `'media'` y con 0 plazas. (b) Una salida `'Peña Oroel'`, del `'2027-03-07'`, `'baja'`, con 25 plazas. (c) Una salida `'Travesía de Guara'`, del `'2027-03-14'`, `'extrema'`, con 12 plazas. (d) Un usuario `'lucia.ramos'`, de nombre `'Lucía R.'`, correo `'lucia.r@example.org'`, rol `'socio'` y hash `'x'`.
- **E7.** Entra con la conexión `club-ud6`. Ejecuta `SHOW GRANTS;` y después estas cuatro órdenes: `SELECT COUNT(*) FROM salidas;`, `DROP TABLE inscripciones;`, `CREATE TABLE prueba (n INT);` y `SELECT user FROM mysql.user;`. Entrega qué contesta MySQL a cada una. Después, **sin probarlo**, di qué habría pasado con cada una si la conexión fuera la de `root`.
- **E8.** Carga `crear-bd.sql` dos veces seguidas y demuestra con la consulta de los recuentos que la base de datos queda igual. Después añade una salida a mano, con un `INSERT`, comprueba que hay trece, vuelve a cargar el guion y comprueba que hay doce. ¿Qué línea del guion lo consigue?

<div style="page-break-before: always;"></div>

## Apartado 3. Conectar: una conexión, en un solo sitio

**Lo que necesitas.** Desde aquí trabajas con la aplicación entera, en `ud6/`. Es la que terminaste en la UD5.

- **Si la tuya está completa**, copia el contenido de tu `ud5/` dentro de `ud6/`.
- **Si no lo está**, copia el contenido de la carpeta `ud6/partida/` del repositorio de recursos. Aparece allí cuando se cierra la entrega de la actividad de la UD5.

En los dos casos, si al copiar se te pregunta si quieres reemplazar `config.local.php` o `config.local.ejemplo.php`, contesta que **no**: los de `ud6/` son los del «Entorno de trabajo», y llevan tu contraseña.

Cambia PHP Server a `ud6/publico` (la tercera fila de la tabla del entorno). En el terminal, entra en la carpeta con `cd ud6`: todas las órdenes de este apartado y del siguiente se escriben desde ahí. **Tiene que salir** el calendario de siempre en `http://localhost:3000/salidas`, y esto en el terminal:

```
$ php pruebas/probar.php | tail -1
19 comprobaciones, 0 fallos
```

Son las pruebas del apartado 12 de la UD5. Si añadiste alguna, tu primer número será mayor. El segundo tiene que ser cero.

**Dónde está la base de datos: el DSN.** Para conectarse, PHP necesita saber tres cosas: dónde está la base de datos, con qué usuario entra y con qué contraseña. Son valores que cambian de un equipo a otro, así que van a la configuración. Añade tres claves al final de `config/config.php`:

```php
<?php
// config/config.php — los parámetros de la aplicación: lo que puede cambiar sin tocar el código
return [
    'nombre_club'      => 'Club de Montaña Os Ibones',
    'temporada'        => 'Temporada de otoño',
    'por_pagina'       => 5,                                  // salidas por página en el calendario
    'inactividad_max'  => 15 * 60,                            // segundos sin peticiones que cierran la sesión
    'zona_horaria'     => 'Europe/Madrid',
    'depuracion'       => false,                              // true: los errores se enseñan con su traza. Nunca en producción
    'fichero_salidas'  => __DIR__ . '/../datos/salidas.php',
    'fichero_usuarios' => __DIR__ . '/../datos/usuarios.php',
    'bd_dsn'           => 'mysql:host=127.0.0.1;port=3306;dbname=club;charset=utf8mb4',   // dónde está la base de datos
    'bd_usuario'       => 'club',                             // con qué usuario entra la aplicación: nunca root
    'bd_clave'         => '',                                 // la contraseña va en config.local.php, que no se sube
];
```

Las dos rutas de ficheros siguen ahí. La aplicación las usa hasta que el almacén de salidas pase a la base de datos, en el apartado 5.

El valor de `bd_dsn` es un **DSN** (*Data Source Name*): un texto que le dice a PDO con qué gestor hablar y dónde está la base de datos. Se lee por trozos:

| Trozo | Qué dice |
|---|---|
| `mysql:` | Qué controlador usa PDO: el que activaste en el paso 3 |
| `host=127.0.0.1` | En qué equipo está el servidor. Esa dirección significa siempre «este mismo equipo» |
| `port=3306` | En qué puerto escucha |
| `dbname=club` | Con qué base de datos se trabaja |
| `charset=utf8mb4` | En qué codificación se hablan PHP y MySQL: la misma del guion |

Después del nombre del controlador van dos puntos. Entre un trozo y el siguiente, un punto y coma. No hay espacios.

Verás muchos ejemplos con `host=localhost`. Parece lo mismo y no siempre lo es: en macOS y Linux, PHP entiende `localhost` como «sin usar la red», y busca el servidor de una manera que puede no estar configurada. `127.0.0.1` funciona igual en todos los sistemas.

El usuario y la contraseña no forman parte del DSN. Van aparte: `bd_usuario`, que es `club`, y `bd_clave`, que en este fichero está **vacía**. La de verdad está en tu `config.local.php`, desde el paso 7. `Config::desdeFicheros()` superpone el fichero local al general, como en el apartado 9 de la UD5: en tu equipo, `bd_clave` vale lo que diga el local.

En el apartado 9 de la UD3, la contraseña de la base de datos estaba escrita en el código, para no distraer. Ahora va donde debe.

**El error típico con el DSN** es escribir mal el nombre de un trozo. PDO no avisa: se salta lo que no entiende. Con `database=club` en lugar de `dbname=club`, la conexión se abre sin ninguna base de datos elegida, y el error llega más tarde, en la primera consulta: `SQLSTATE[3D000]: Invalid catalog name: 1046 No database selected`.

**La clase que abre la conexión.** Crea `src/Nucleo/Conexion.php`:

```php
<?php
declare(strict_types=1);

namespace Club\Nucleo;

use PDO;

/** Abre la conexión con la base de datos. Es el único sitio de la aplicación donde se escribe «new PDO». */
class Conexion
{
    public static function abrir(Config $config): PDO
    {
        return new PDO($config->get('bd_dsn'), $config->get('bd_usuario'), $config->get('bd_clave'), [
            PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,   // un error de la base de datos lanza una excepción
            PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,         // cada fila llega como un array con el nombre de sus columnas
            PDO::ATTR_EMULATE_PREPARES   => false,                    // las consultas preparadas las prepara el servidor
        ]);
    }
}
```

Línea a línea, lo nuevo.

- `use PDO;` deja llamar a la clase por su nombre corto. `PDO` es una clase de PHP, no tuya: vive fuera del espacio de nombres `Club`.
- `public static function abrir(Config $config): PDO` es un método `static`, como `Config::desdeFicheros()`. Recibe la configuración y devuelve la conexión, que es un objeto `PDO`.
- `new PDO(…)` recibe cuatro argumentos: el DSN, el usuario, la contraseña y un array de opciones. **En esa línea se conecta.** Si el servidor no contesta o la contraseña no vale, lanza una `PDOException`, que es la clase de las excepciones de PDO.
- Las opciones son parejas de constante y valor. Las constantes se escriben `PDO::` y su nombre. Son tres.
    - `PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION`: cuando la base de datos rechace algo, PDO lanzará una excepción.
    - `PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC`: cada fila llegará como un array con los nombres de sus columnas, igual que las filas de `datos/salidas.php`. Sin esta opción, cada dato llega dos veces en la misma fila: con su nombre y con su número de columna.
    - `PDO::ATTR_EMULATE_PREPARES => false`: las consultas preparadas las prepara el servidor. Tiene su explicación un poco más abajo.

**Ejemplo trabajado: la primera pregunta.** Dos guiones, en `ud6/`. El primero abre la conexión para todos los guiones de prueba de la unidad:

```php
<?php
declare(strict_types=1);
// conectar.php — abre la conexión para los guiones de prueba. Se usa así:  $pdo = require __DIR__ . '/conectar.php';
use Club\Nucleo\Conexion;
use Club\Nucleo\Config;

require __DIR__ . '/arranque.php';

$config = Config::desdeFicheros(__DIR__ . '/config/config.php', __DIR__ . '/config/config.local.php');
return Conexion::abrir($config);
```

No imprime nada. Carga la configuración como lo hace `aplicacion.php` y **devuelve** la conexión con `return`, igual que un fichero de datos devuelve su array. El segundo la usa:

```php
<?php
declare(strict_types=1);
// quien-soy.php — la primera pregunta a la base de datos: con qué usuario he entrado y dónde estoy
$pdo = require __DIR__ . '/conectar.php';

echo 'Usuario: ', $pdo->query('SELECT CURRENT_USER()')->fetchColumn(), "\n";
echo 'Base de datos: ', $pdo->query('SELECT DATABASE()')->fetchColumn(), "\n";
echo 'Salidas: ', $pdo->query('SELECT COUNT(*) FROM salidas')->fetchColumn(), "\n";
```

```
$ php quien-soy.php
Usuario: club@localhost
Base de datos: club
Salidas: 12
```

`$pdo->query('…')` envía una pregunta en SQL, y `fetchColumn()` devuelve el primer dato de la respuesta. Las dos tienen su sitio en los apartados 4 y 5. Las preguntas son tres. `CURRENT_USER()` contesta con qué usuario te ha reconocido MySQL: `club@localhost`, no `root`. `DATABASE()`, en qué base de datos estás. La tercera cuenta las salidas: PHP ha leído de la tabla.

**Así se comprueba una conexión**: preguntándole quién es y dónde está.

**Los errores, a la vista.** Este guion hace dos veces la misma consulta mal escrita. Con `setAttribute()` se cambia una opción de una conexión que ya está abierta. Aquí se usa solo para el experimento:

```php
<?php
declare(strict_types=1);
// silencio.php — la misma consulta mal escrita, con los errores en silencio y con los errores como excepciones
$pdo = require __DIR__ . '/conectar.php';

$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_SILENT);       // solo para este experimento: los errores, callados
$resultado = $pdo->query('SELECT nombre FROM salida');            // la tabla se llama salidas
var_dump($resultado);
echo "El guion sigue como si nada.\n";

$pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);    // como la deja Conexion
$pdo->query('SELECT nombre FROM salida');
echo "Esta línea no se ejecuta.\n";
```

```
$ php silencio.php
bool(false)
El guion sigue como si nada.

Fatal error: Uncaught PDOException: SQLSTATE[42S02]: Base table or view not found: 1146 Table 'club.salida' doesn't exist in /ruta/silencio.php:12
Stack trace:
#0 /ruta/silencio.php(12): PDO->query('SELECT nombre F...')
#1 {main}
  thrown in /ruta/silencio.php on line 12
```

Con los errores en silencio, `query()` devuelve `false` y el guion sigue. La consulta ha fallado y nada lo dice. El fallo aparecerá más abajo, cuando alguien intente usar ese `false` como si fuera un resultado, o no aparecerá: la página saldrá con una lista vacía.

Con los errores como excepciones, el guion se para en la línea de la consulta y la traza dice qué ha pasado. El mensaje tiene tres partes, y las vas a ver en toda la unidad.

- `SQLSTATE[42S02]` es un código de cinco caracteres que es igual en todos los gestores.
- `1146` es el número del error en MySQL.
- `Table 'club.salida' doesn't exist` es el texto: en la base de datos `club` no hay ninguna tabla `salida`.

Si la traza te sale dos veces, es lo que explicó el apartado 2 de la UD5.

En las versiones actuales de PHP, las excepciones son el valor de fábrica de esa opción. Se escribe de todos modos. Quien lea `Conexion` sabe que la aplicación cuenta con ello, y no depende de la versión de PHP del servidor.

**El error típico** es dejar los errores en silencio. Hay otra forma de hacerlo sin tocar la opción: capturar la excepción con un `catch` vacío. **Se comprueba** con una consulta mal escrita a propósito: tiene que parar el guion.

**Preparar de verdad en el servidor.** Una **consulta preparada** es la del apartado 9 de la UD3: la pregunta se envía con huecos, y los datos van aparte. PDO sabe hacerlo de dos maneras.

- **Emulando.** PDO se guarda la pregunta. Cuando llegan los datos, los mete él mismo en el SQL, protegidos, y le manda al servidor una frase entera. El servidor nunca ve los huecos. Con MySQL, es el valor de fábrica.
- **Sin emular.** PDO le manda al servidor la pregunta con sus huecos, y el servidor la analiza. Los datos viajan después, aparte, y nunca forman parte del SQL.

Con `ATTR_EMULATE_PREPARES` a `false` eliges la segunda. La separación entre la pregunta y los datos la hace el propio servidor, no un programa intermedio. Y un error en la pregunta salta antes:

```php
<?php
declare(strict_types=1);
// quien-prepara.php — ¿quién lee la pregunta cuando se prepara: PDO o el servidor?
$pdo = require __DIR__ . '/conectar.php';

foreach ([true, false] as $emular) {
    $pdo->setAttribute(PDO::ATTR_EMULATE_PREPARES, $emular);
    echo $emular ? 'Emulando:   ' : 'Sin emular: ';
    try {
        $pdo->prepare('SELECT nombre FROM salida WHERE id = :id');   // la tabla se llama salidas
        echo "prepare() no se queja\n";
    } catch (PDOException $e) {
        echo 'prepare() falla. ', $e->getMessage(), "\n";
    }
}
```

```
$ php quien-prepara.php
Emulando:   prepare() no se queja
Sin emular: prepare() falla. SQLSTATE[42S02]: Base table or view not found: 1146 Table 'club.salida' doesn't exist
```

El `foreach` da dos vueltas, una con cada valor de la opción. En las dos se prepara la misma consulta, con el nombre de la tabla mal escrito. Emulando, `prepare()` no dice nada: nadie ha leído todavía esa pregunta. Sin emular, falla en el momento, porque el servidor ya la ha leído.

**El error típico** es copiar una conexión de un tutorial, sin esa línea. Casi todo funciona igual, hasta que algo se comporta distinto. El apartado 4 enseña un caso.

**Una conexión por petición, creada en un sitio.** Abrir una conexión cuesta: hay que llegar al servidor e identificarse. Con una por petición basta. Se crea en la entrada de la aplicación, con las demás piezas, y se **entrega** a quien la necesite por su constructor, como la sesión y la configuración en la UD5. En `aplicacion.php` son dos líneas: un `use Club\Nucleo\Conexion;` arriba, con los demás, y esta, en el paso 1:

```php
// 1. Las piezas: se crean aquí y se entregan a quien las necesita
$sesion   = new Sesion($config->get('inactividad_max'));
$pdo      = Conexion::abrir($config);                    // una conexión por petición, y se reparte desde aquí
$salidas  = new SalidasEnFichero($config->get('fichero_salidas'));
```

De momento nadie la recibe. En el apartado 5 se la entregarás al almacén de salidas.

Aun así ya se nota. Toda petición abre la conexión, así que toda la web necesita que la base de datos conteste. Con todo en su sitio:

```
Red › salidas › Encabezados de respuesta
HTTP/1.1 200 OK
```

Ahora cambia una letra de `bd_clave` en tu `config.local.php` y recarga la página:

```
view-source:http://localhost:3000/salidas
<p class="aviso">PDOException: SQLSTATE[HY000] [1045] Access denied for user &#039;club&#039;@&#039;localhost&#039; (using password: YES) (Conexion.php, línea 13)</p>
```

No has escrito nada para esto. La `PDOException` que lanza `Conexion` no la captura nadie, y llega a la función que registraste con `set_exception_handler()` en el apartado 10 de la UD5. Como tu fichero local tiene `depuracion` encendido, enseña el mensaje. `&#039;` es la comilla simple, escapada por `e()`. `(using password: YES)` dice que se envió una contraseña, no cuál.

Con `'depuracion' => false`, que es lo que vería un visitante:

```
Red › salidas › Encabezados de respuesta
HTTP/1.1 500 Internal Server Error

view-source:http://localhost:3000/salidas
<p class="aviso">Algo ha fallado. Inténtalo dentro de un rato.</p>
```

Un fallo de conexión no le cuenta nada a quien visita la web: ni el gestor, ni el usuario, ni la línea. Deja `bd_clave` y `depuracion` como estaban antes de seguir.

**El error típico** es escribir `new PDO` en cada clase o en cada método que consulta. Cada uno abre su conexión, los datos de acceso acaban repartidos por el código y no hay forma de darle a una clase otra base de datos para probarla. **Se comprueba** buscando:

```
Buscar en archivos
Buscar: new PDO(
Archivos para incluir: ud6/src

1 resultado en 1 archivo
src/Nucleo/Conexion.php
  13: return new PDO($config->get('bd_dsn'), $config->get('bd_usuario'), $config->get('bd_clave'), [
```

Un resultado. Está en `Conexion`, y en ningún otro sitio de `src/`.

**Lo de cada equipo y los secretos, fuera del repositorio.** Con la base de datos hay más cosas que no deben subirse. Cada una tiene su sitio:

| Dato | Dónde vive | ¿Se sube? |
|---|---|---|
| El DSN y el nombre del usuario | `config/config.php` | Sí. No son secretos |
| La contraseña de `club` | `config/config.local.php` y `datos/crear-usuario.sql` | No. Están en `.gitignore` |
| La contraseña de `root` | Tu gestor de contraseñas | No está en ningún fichero del proyecto |
| La base de datos | El servidor de MySQL | No. Se sube `datos/crear-bd.sql`, el guion que la reconstruye |

Quien clone tu repositorio hace lo que hiciste tú en el entorno: carga `crear-bd.sql`, crea su usuario con su contraseña y escribe su `config.local.php`. Si tu aplicación solo funciona con tu fichero local, no está terminada.

**El error típico** es escribir la contraseña en `config.php` «un momento, para probar», y confirmar. Borrar la línea en el commit siguiente no lo arregla: el commit anterior sigue en el historial, con la contraseña dentro. Si te pasa, cambia la contraseña con el `ALTER USER` del paso 6.

**Cómo se comprueba.** Con el `git status --short -uall` del paso 7, antes de cada commit: ningún fichero local en la lista.

**Ejercicios del apartado.**

- **E9.** Añade a tu `config.local.php` una clave `bd_dsn` y pruébala con tres valores, uno cada vez: el DSN bueno con `port=3307`; con `dbname=clubb`; y con `database=club` en lugar de `dbname=club`. Ejecuta `php quien-soy.php` con cada uno. Entrega la primera línea de cada error y di en cuál de los tres falla al conectar y en cuál al preguntar. Quita la clave al terminar. Después ejecuta el guion desde otra carpeta, con `php ud6/quien-soy.php` desde la raíz del repositorio: ¿por qué sigue encontrando sus ficheros?
- **E10.** Quita de `Conexion` la línea de `ATTR_ERRMODE`. Escribe `sin-opcion.php`, que haga una consulta a la tabla `salida`, que no existe, sin tocar ninguna opción. ¿Se para o sigue? Pregúntaselo a la conexión con `var_dump($pdo->getAttribute(PDO::ATTR_ERRMODE) === PDO::ERRMODE_EXCEPTION);`, explica el resultado con lo que dice el apartado y vuelve a poner la línea. Después quita la de `FETCH_ASSOC`, imprime con `print_r()` una fila de `salidas` y di qué ha cambiado. Vuelve a ponerla.
- **E11.** Escribe `consulta-rota.php`, que prepare `SELECT nombre FROM salidas WHERE dificultad = :dificultad AND` (termina en `AND`, a propósito) y después la ejecute con la dificultad `alta`. Pon un `echo` entre `prepare()` y `execute()`. Ejecútalo con la conexión tal como está, y otra vez con un `$pdo->setAttribute(PDO::ATTR_EMULATE_PREPARES, true);` delante del `prepare()`: ¿en cuál de las dos líneas salta el error en cada caso? Entrega las dos salidas.
- **E12.** Monta el apartado en tu `ud6/`. Entrega la salida de `php quien-soy.php`, la búsqueda de `new PDO(` en `ud6/src` y un `git status --short -uall` en el que se vean tus cambios y no aparezca ningún fichero local. Di en qué dos ficheros de tu equipo está escrita la contraseña de `club`.

<div style="page-break-before: always;"></div>

## Apartado 4. Preguntar sin dejar que te cambien la pregunta: consultas preparadas

Ya hay conexión. Ahora se pregunta. Los guiones de este apartado van en una carpeta nueva, `ud6/consultas/`, y se ejecutan desde `ud6/`. En el apartado 5, estas mismas consultas pasarán a una clase.

**Una pregunta fija: `query()`.**

```php
<?php
declare(strict_types=1);
// consultas/todas.php — el calendario entero, por fecha: una pregunta fija, sin ningún dato de fuera
$pdo = require __DIR__ . '/../conectar.php';

$resultado = $pdo->query('SELECT id, nombre, fecha, plazas, inscritos FROM salidas ORDER BY fecha');
foreach ($resultado as $fila) {
    echo str_pad((string) $fila['id'], 2, ' ', STR_PAD_LEFT), '  ', $fila['fecha'], '  ', $fila['nombre'];
    echo ': ', $fila['inscritos'], ' de ', $fila['plazas'], "\n";
}
```

```
$ php consultas/todas.php
 1  2026-10-04  Ibón de Estanés: 17 de 20
 2  2026-10-11  Peña Oroel: 25 de 25
 3  2026-10-18  Cañón de Añisclo: 9 de 15
 4  2026-10-25  San Juan de la Peña: 12 de 30
 5  2026-11-08  Ibones de Anayet: 12 de 12
 6  2026-11-15  Mallos de Riglos: 5 de 18
 7  2026-11-22  Cañón del Vero: 14 de 20
 8  2026-11-29  Basa de la Mora (Ibón de Plan): 16 de 16
 9  2026-12-06  Moncayo por Agramonte: 3 de 14
10  2026-12-13  Salto de Bierge y pasarelas del Vero: 21 de 28
11  2026-12-20  Peña Foratata: 4 de 10
12  2026-12-27  Belén montañero en Oroel: 8 de 35
```

Lo nuevo son dos líneas.

- `$pdo->query('…')` envía el SQL al servidor y devuelve un objeto con el resultado, pendiente de leer. Su clase es `PDOStatement`.
- `foreach ($resultado as $fila)` lo recorre fila a fila. Cada `$fila` es un array con los nombres de las columnas, por la opción `FETCH_ASSOC` de la conexión.

El `(string)` de `$fila['id']` está porque esa columna llega como un número entero, y `str_pad()` pide un texto. En el `SELECT`, las columnas van nombradas una a una, sin asterisco: el guion recibe lo que pide, aunque mañana la tabla tenga una columna más.

`query()` vale para las preguntas que has escrito enteras tú. Esta lo es: no lleva ningún dato que venga de fuera.

**Una pregunta con un dato de fuera: preparar, ejecutar, leer.** Casi todas lo llevan: el número de la dirección, lo que alguien escribe en un buscador, el usuario de un formulario. En estos guiones, el dato de fuera llega por el terminal. `$argv` es un array que PHP rellena con lo que escribes detrás del nombre del guion: `$argv[1]` es la primera palabra.

```php
<?php
declare(strict_types=1);
// consultas/cuenta.php — busca una cuenta por su nombre de usuario. Uso: php consultas/cuenta.php marta.gil
$pdo = require __DIR__ . '/../conectar.php';

$usuario = $argv[1] ?? '';

$consulta = $pdo->prepare('SELECT usuario, nombre, rol FROM usuarios WHERE usuario = :usuario');
$consulta->execute(['usuario' => $usuario]);
$filas = $consulta->fetchAll();

echo "Filas: ", count($filas), "\n";
foreach ($filas as $fila) {
    echo '  ', $fila['usuario'], ' · ', $fila['nombre'], ' · ', $fila['rol'], "\n";
}
```

```
$ php consultas/cuenta.php marta.gil
Filas: 1
  marta.gil · Marta Gil · socio
```

Son tres pasos, uno por línea.

- `prepare()` envía la pregunta con un **marcador**, `:usuario`: un hueco con nombre, en el sitio donde irá el dato. El servidor la analiza ya, sin el dato. Devuelve un `PDOStatement`.
- `execute(['usuario' => $usuario])` envía el dato. La clave del array es el nombre del marcador, sin los dos puntos. El dato viaja aparte, como dato: el servidor no lo lee nunca como SQL.
- `fetchAll()` devuelve todas las filas del resultado, en un array.

El marcador va sin comillas: `usuario = :usuario`, no `usuario = ':usuario'`.

**La tentación: pegar el dato.** Parece más corto escribir la variable dentro del SQL. `cuenta-pegada.php` es igual que el anterior, salvo estas tres líneas:

```php
$sql = "SELECT usuario, nombre, rol FROM usuarios WHERE usuario = '$usuario'";
echo $sql, "\n";
$filas = $pdo->query($sql)->fetchAll();
```

Imprime el SQL que va a enviar, para que lo veas. Con un nombre de usuario normal, funciona. Con el de la segunda orden, mira:

```
$ php consultas/cuenta-pegada.php marta.gil
SELECT usuario, nombre, rol FROM usuarios WHERE usuario = 'marta.gil'
Filas: 1
  marta.gil · Marta Gil · socio

$ php consultas/cuenta-pegada.php "x' OR '1'='1"
SELECT usuario, nombre, rol FROM usuarios WHERE usuario = 'x' OR '1'='1'
Filas: 8
  lucia.ramos · Lucía Ramos · socio
  jorge.aisa · Jorge Aísa · socio
  marta.gil · Marta Gil · socio
  pablo.lobera · Pablo Lobera · socio
  nuria.sanz · Nuria Sanz · socio
  carlos.mur · Carlos Mur · monitor
  elena.pueyo · Elena Pueyo · monitor
  junta · Junta directiva · administracion
```

Lee el SQL que ha salido en la segunda. La comilla que venía dentro del dato ha cerrado el texto, y lo que seguía, `OR '1'='1'`, ya no es dato: es SQL. Como `'1'='1'` siempre es verdad, la condición se cumple en todas las filas. Alguien ha pedido una cuenta y se ha llevado las ocho.

Eso es una **inyección de SQL**: un dato que el programa pega en la consulta y que el gestor ejecuta como parte de ella. Es el ataque que anunció el apartado 9 de la UD3. Quien escribe el dato ha cambiado la pregunta.

El mismo dato, contra la versión preparada:

```
$ php consultas/cuenta.php "x' OR '1'='1"
Filas: 0
```

Ha buscado una cuenta cuyo nombre de usuario sea, letra a letra, `x' OR '1'='1`. No hay ninguna. Ocho filas frente a cero, con la misma tabla y el mismo dato.

**La regla.** Todo valor que no hayas escrito tú en el código va en un marcador: lo que llega de un formulario, de la dirección, de una cookie o de la sesión.

Un marcador solo puede ocupar el sitio de un **valor**. No vale para el nombre de una tabla o de una columna, ni para un `ASC` o un `DESC`. Si el orden lo elige el visitante, se resuelve como en la UD5: una lista de órdenes permitidos, escrita en PHP, y el SQL de cada uno lo escribes tú.

**Cómo se comprueba.** Lanzando el ataque contra tus propias consultas. Es el E14.

**Varios datos y un comodín: `execute()` con un array.**

```php
<?php
declare(strict_types=1);
// consultas/buscar.php — salidas por un trozo del nombre y, si se pide, por dificultad. Uso: php consultas/buscar.php ibon alta
$pdo = require __DIR__ . '/../conectar.php';

$texto      = $argv[1] ?? '';
$dificultad = $argv[2] ?? '';

$sql   = 'SELECT nombre, dificultad FROM salidas WHERE nombre LIKE :patron';
$datos = ['patron' => '%' . $texto . '%'];
if ($dificultad !== '') {
    $sql .= ' AND dificultad = :dificultad';                 // se añade un trozo de SQL escrito aquí; el dato va al array
    $datos['dificultad'] = $dificultad;
}

$consulta = $pdo->prepare($sql . ' ORDER BY fecha');
$consulta->execute($datos);
$filas = $consulta->fetchAll();

echo "Filas: ", count($filas), "\n";
foreach ($filas as $fila) {
    echo '  ', $fila['nombre'], ' (', $fila['dificultad'], ")\n";
}
```

```
$ php consultas/buscar.php ibon
Filas: 3
  Ibón de Estanés (media)
  Ibones de Anayet (alta)
  Basa de la Mora (Ibón de Plan) (media)

$ php consultas/buscar.php ibon alta
Filas: 1
  Ibones de Anayet (alta)

$ php consultas/buscar.php "l'ibón"
Filas: 0
```

Cuatro cosas que mirar.

- **El comodín va en el dato.** En el SQL solo hay `LIKE :patron`. Los signos de porcentaje se le ponen al valor, en PHP: `'%' . $texto . '%'`.
- **El SQL crece con trozos tuyos.** El `if` añade `AND dificultad = :dificultad` solo cuando se pide una dificultad, y mete su dato en el array. Lo que se añade al SQL es un texto fijo, escrito por ti. Lo que viene de fuera va siempre al array. Eso no es pegar datos.
- **Un marcador, una clave.** El array de `execute()` lleva una clave por cada marcador del SQL: ni una más ni una menos.
- **La búsqueda no distingue tildes ni mayúsculas.** `ibon` encuentra «Ibón» e «Ibones». Lo hace la colación `utf8mb4_0900_ai_ci` del apartado 2. La búsqueda de la UD5 sí distinguía las tildes.

La tercera orden busca un texto con una comilla, y no pasa nada: cero filas, y ningún error.

**El error típico** es dejar el comodín en el SQL: `LIKE '%:patron%'`. Dentro de unas comillas, `:patron` ya no es un marcador. Es un texto. PDO se encuentra con un dato y ningún hueco donde ponerlo, y contesta `SQLSTATE[HY093]: Invalid parameter number`.

**Cómo se comprueba.** Buscando un texto con una comilla, como en la tercera orden.

**Números en `LIMIT` y `OFFSET`: `bindValue()`.** El calendario se enseña de cinco en cinco. La página 2:

```php
<?php
declare(strict_types=1);
// consultas/pagina.php — una página del calendario, de cinco en cinco. Uso: php consultas/pagina.php 2
$pdo = require __DIR__ . '/../conectar.php';

$porPagina = 5;                                              // en la aplicación sale de la configuración
$pagina    = max(1, (int) ($argv[1] ?? 1));

$consulta = $pdo->prepare('SELECT id, nombre, fecha FROM salidas ORDER BY fecha LIMIT :cuantas OFFSET :desde');
$consulta->bindValue('cuantas', $porPagina, PDO::PARAM_INT);
$consulta->bindValue('desde', ($pagina - 1) * $porPagina, PDO::PARAM_INT);
$consulta->execute();

echo "Página $pagina\n";
foreach ($consulta as $fila) {
    echo str_pad((string) $fila['id'], 4, ' ', STR_PAD_LEFT), '  ', $fila['fecha'], '  ', $fila['nombre'], "\n";
}
```

```
$ php consultas/pagina.php 2
Página 2
   6  2026-11-15  Mallos de Riglos
   7  2026-11-22  Cañón del Vero
   8  2026-11-29  Basa de la Mora (Ibón de Plan)
   9  2026-12-06  Moncayo por Agramonte
  10  2026-12-13  Salto de Bierge y pasarelas del Vero
```

La cuenta: para la página 2 se saltan (2 − 1) × 5 = 5 salidas y se piden 5. Salen de la sexta a la décima por fecha.

- `bindValue('cuantas', $porPagina, PDO::PARAM_INT)` une un valor a un marcador **diciendo de qué tipo es**. `PDO::PARAM_INT` es «un número entero». Después, `execute()` va sin array.
- `max(1, (int) …)` convierte lo que llega en un entero y no deja bajar de 1. El número se valida en PHP antes de que llegue a la consulta.
- El último `foreach` recorre `$consulta` directamente: una consulta preparada y ejecutada se lee igual que el resultado de `query()`.

¿Por qué no un array, como antes? Este experimento envía el mismo `LIMIT` de las dos maneras, con el servidor preparando y con PDO emulando:

```php
<?php
declare(strict_types=1);
// consultas/limite.php — el mismo LIMIT, enviado de dos maneras, con el servidor preparando y con PDO emulando
$pdo = require __DIR__ . '/../conectar.php';

$sql = 'SELECT nombre FROM salidas ORDER BY fecha LIMIT :cuantas';

foreach ([false, true] as $emular) {
    $pdo->setAttribute(PDO::ATTR_EMULATE_PREPARES, $emular);  // solo para este experimento
    echo $emular ? "Emulando\n" : "Sin emular\n";

    $consulta = $pdo->prepare($sql);
    $consulta->bindValue('cuantas', 2, PDO::PARAM_INT);
    $consulta->execute();
    echo '  bindValue con PARAM_INT: ', count($consulta->fetchAll()), " filas\n";

    try {
        $consulta = $pdo->prepare($sql);
        $consulta->execute(['cuantas' => 2]);
        echo '  execute con un array:    ', count($consulta->fetchAll()), " filas\n";
    } catch (PDOException $e) {
        echo '  execute con un array:    ', $e->getMessage(), "\n";
    }
}
```

```
$ php consultas/limite.php
Sin emular
  bindValue con PARAM_INT: 2 filas
  execute con un array:    2 filas
Emulando
  bindValue con PARAM_INT: 2 filas
  execute con un array:    SQLSTATE[42000]: Syntax error or access violation: 1064 You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near ''2'' at line 1
```

Sin emular, las dos formas devuelven dos filas. Emulando, `bindValue()` con su tipo sigue funcionando, y el array falla. Mira el final del mensaje: `near ''2''`. Hay un `'2'`, con comillas. Es la emulación del apartado 3, vista por dentro: PDO ha metido el dato en el SQL, y como `execute()` lo envía todo como texto, lo ha puesto entre comillas. `LIMIT '2'` no es SQL válido.

Con tu conexión, el array habría funcionado. `bindValue()` con `PDO::PARAM_INT` funciona con cualquiera, y además dice lo que el dato es. En `LIMIT` y `OFFSET`, úsalo siempre.

**El error típico** tiene dos formas. Una es pegar los números en el SQL, «porque son números»: si vienen de la dirección, son texto hasta que tú los conviertes. La otra es confiar en que el servidor rechazará un valor absurdo. No lo rechaza: lo convierte. A esta conexión, un `LIMIT` que recibe el texto `cinco` le devuelve 0 filas, sin ningún aviso.

**Cómo se comprueba.** Las páginas, sumadas, dan el total: 5 + 5 + 2 = 12. Es el E16.

| La pregunta… | Se envía con |
|---|---|
| No lleva ningún dato de fuera | `query()` |
| Lleva datos que se comparan con `=` o con `LIKE` | `prepare()` y `execute()` con un array |
| Lleva números para `LIMIT` u `OFFSET` | `prepare()`, `bindValue()` con `PDO::PARAM_INT` y `execute()` |

**Ejercicios del apartado.**

- **E13.** Escribe `consultas/por-fecha.php`, que reciba dos fechas por el terminal y liste las salidas que hay entre ellas, las dos incluidas, con dos marcadores: `:desde` y `:hasta`. Pruébalo con `2026-11-01` y `2026-11-30` y entrega la salida. ¿Qué devuelve si le das las fechas en el orden contrario, y por qué no es un error?
- **E14.** Reproduce el ataque del apartado contra `cuenta-pegada.php` y contra `cuenta.php`. Después lanza contra los dos este otro dato, con las comillas dobles y con un espacio detrás de los dos guiones: `"x' UNION SELECT usuario, hash, rol FROM usuarios -- "`. Entrega las cuatro salidas y contesta: ¿qué aparece en la columna del nombre?, ¿por qué es más grave que el primer ataque?, ¿qué permiso del usuario `club` lo hace posible?, ¿y qué es lo único que lo impide?
- **E15.** Busca con `buscar.php` estos cinco textos: `peña`, `PEÑA`, `pena`, `d'` y `%`. Entrega cuántas filas da cada uno y explica por qué. El último devuelve las doce: ¿es una inyección? Razónalo con lo que es un marcador.
- **E16.** Pide a `pagina.php` las páginas 1, 2 y 3 y comprueba que suman doce salidas, sin ninguna repetida. Después pídele la `0`, la `abc` y la `99`, y explica qué hace el guion con cada una y qué línea lo decide.

<div style="page-break-before: always;"></div>

## Apartado 5. Lo que vuelve: filas, conjuntos de resultados y objetos

Una consulta devuelve un **conjunto de resultados**: las filas que cumplen la pregunta, pendientes de leer. Este apartado enseña las maneras de leerlo y termina sustituyendo el almacén de ficheros por uno de base de datos. Sigues en `ud6/`, con el terminal.

**Una fila o todas: `fetch()` y `fetchAll()`.**

```php
<?php
declare(strict_types=1);
// consultas/una-o-todas.php — fetch() trae una fila; fetchAll(), todas. Uso: php consultas/una-o-todas.php 3
$pdo = require __DIR__ . '/../conectar.php';

$consulta = $pdo->prepare('SELECT id, nombre, plazas FROM salidas WHERE id = :id');
$consulta->execute(['id' => (int) ($argv[1] ?? 0)]);
var_dump($consulta->fetch());

$consulta = $pdo->prepare('SELECT id, nombre, plazas FROM salidas WHERE dificultad = :dificultad ORDER BY fecha');
$consulta->execute(['dificultad' => 'alta']);
$filas = $consulta->fetchAll();
echo count($filas), ' filas. La primera: ', $filas[0]['nombre'], "\n";
```

```
$ php consultas/una-o-todas.php 3
array(3) {
  ["id"]=>
  int(3)
  ["nombre"]=>
  string(19) "Cañón de Añisclo"
  ["plazas"]=>
  int(15)
}
4 filas. La primera: Cañón de Añisclo

$ php consultas/una-o-todas.php 99
bool(false)
4 filas. La primera: Cañón de Añisclo
```

- `fetch()` devuelve **la fila siguiente** del resultado, como un array. Vale cuando esperas una sola: una ficha.
- `fetchAll()` las devuelve **todas**, en un array de filas. Vale para un listado.

La segunda orden pide la salida 99, que no existe. `fetch()` no devuelve `null`: devuelve `false`. Es **el error típico** de este par. Quien escribe `if ($fila === null)` no entra nunca en ese `if`, y dos líneas más abajo le pide `['nombre']` a un `false`. La comparación correcta es `$fila === false`. `fetchAll()` no tiene esa trampa: sin filas, devuelve un array vacío.

**Cómo se comprueba.** Pidiendo algo que no existe, como el 99.

**Un solo dato y una lista de pares.**

```php
<?php
declare(strict_types=1);
// consultas/contar.php — un solo dato con fetchColumn(), y una lista de pares con FETCH_KEY_PAIR
$pdo = require __DIR__ . '/../conectar.php';

echo 'Completas: ', $pdo->query('SELECT COUNT(*) FROM salidas WHERE inscritos = plazas')->fetchColumn(), "\n";

$pares = $pdo->query("SELECT id, nombre FROM salidas WHERE dificultad = 'baja' ORDER BY fecha")->fetchAll(PDO::FETCH_KEY_PAIR);
print_r($pares);
```

```
$ php consultas/contar.php
Completas: 3
Array
(
    [2] => Peña Oroel
    [4] => San Juan de la Peña
    [10] => Salto de Bierge y pasarelas del Vero
    [12] => Belén montañero en Oroel
)
```

- `fetchColumn()` devuelve **el primer dato de la fila siguiente**, suelto, sin array. Es lo que hace falta para un `COUNT(*)`.
- `fetchAll()` admite un argumento, el **modo de lectura**, que cambia la forma de lo que devuelve. Con `PDO::FETCH_KEY_PAIR`, una consulta de dos columnas se convierte en un array en el que la primera es la clave y la segunda el valor. Es justo lo que pide el control `Desplegable` de la UD5.

Hay otro modo, `PDO::FETCH_COLUMN`, que devuelve una sola columna como una lista. Lo usarás en el apartado 8.

**El error típico** es contar en PHP: `count($consulta->fetchAll())`. Da el mismo número, pero el servidor ha enviado todas las filas, con todas sus columnas, para que PHP las cuente y las tire. Contar es trabajo del gestor: `SELECT COUNT(*)` devuelve una fila con un número. **Se comprueba** mirando el SQL: si la página solo necesita un número, la consulta tiene que devolver un número.

**De qué tipo llega cada columna.**

```php
<?php
declare(strict_types=1);
// consultas/tipos.php — de qué tipo llega a PHP cada columna de una fila
$pdo = require __DIR__ . '/../conectar.php';

var_dump($pdo->query('SELECT id, nombre, fecha, dificultad, plazas FROM salidas WHERE id = 3')->fetch());
```

```
$ php consultas/tipos.php
array(5) {
  ["id"]=>
  int(3)
  ["nombre"]=>
  string(19) "Cañón de Añisclo"
  ["fecha"]=>
  string(10) "2026-10-18"
  ["dificultad"]=>
  string(4) "alta"
  ["plazas"]=>
  int(15)
}
```

`id` y `plazas` llegan como `int`. El nombre y la dificultad, como `string`. La fecha, también como `string`: PHP no la convierte en ningún objeto. `string(19)` cuenta bytes, no letras: «Cañón de Añisclo» tiene 16 letras, y tres de ellas ocupan dos bytes.

Importa porque tus ficheros llevan `declare(strict_types=1)`, y el constructor de `Salida` pide un `int` para el identificador y para las plazas. Si llegaran como texto, fallaría. **El error típico** es darlo por hecho. Una columna calculada, o la misma consulta con otro gestor, puede traer un texto donde esperabas un número. **Se comprueba** así, con un `var_dump()` de una fila, antes de construir objetos con ella.

**De fila a objeto: el almacén cumple el contrato.** La UD5 dejó escrito un contrato, `RepositorioSalidas`, y una clase que lo cumplía leyendo un fichero. Ahora lo cumple otra, que lee la tabla. Crea `src/Modelo/SalidasEnBD.php`:

```php
<?php
declare(strict_types=1);

namespace Club\Modelo;

use PDO;
use PDOException;

/** Las salidas, leídas de la tabla salidas. Cumple el mismo contrato que SalidasEnFichero. */
class SalidasEnBD implements RepositorioSalidas
{
    private const COLUMNAS = 'id, nombre, fecha, dificultad, plazas, inscritos';

    public function __construct(private PDO $pdo)
    {
    }

    public function todas(): array
    {
        $salidas = [];
        foreach ($this->pdo->query('SELECT ' . self::COLUMNAS . ' FROM salidas ORDER BY id') as $fila) {
            $salidas[$fila['id']] = $this->aObjeto($fila);
        }
        return $salidas;
    }

    public function porId(int $id): ?Salida
    {
        $consulta = $this->pdo->prepare('SELECT ' . self::COLUMNAS . ' FROM salidas WHERE id = :id');
        $consulta->execute(['id' => $id]);
        $fila = $consulta->fetch();
        return $fila === false ? null : $this->aObjeto($fila);
    }

    /** @param array<string, mixed> $fila una fila de la tabla */
    private function aObjeto(array $fila): Salida
    {
        return new Salida($fila['id'], $fila['nombre'], $fila['fecha'], $fila['dificultad'], $fila['plazas'], $fila['inscritos']);
    }
}
```

Por piezas.

- **El constructor** recibe la conexión. No la abre: se la entregan. `use PDOException;` no se usa todavía: hará falta en el apartado 7.
- **`COLUMNAS`** es una constante con la lista de columnas, para escribirla una vez. Se une al SQL con un punto. No es pegar un dato: es un texto fijo, escrito por ti.
- **`todas()`** usa `query()`, porque la pregunta no lleva datos de fuera. Guarda cada salida bajo su identificador, como hacía la clase del fichero.
- **`porId()`** prepara, ejecuta y lee con `fetch()`. Su última línea es la comparación con `false` de más arriba: si no hay fila, el método devuelve `null`, que es lo que promete el contrato.
- **`aObjeto()`** convierte una fila en un objeto `Salida`. Es `private`: solo la usa esta clase. La fila pasa por el constructor de `Salida`, con sus comprobaciones de la UD5. Lo que sale de este almacén son objetos que ya se han validado, no arrays.

**El error típico** es saltarse este paso y repartir las filas, como arrays, por los controladores y las vistas. Funciona, y deshace la UD5: las reglas de `Salida` dejan de aplicarse y cada vista depende de cómo se llamen las columnas.

Las cuentas del club hacen el mismo viaje. Sustituye `src/Modelo/Usuarios.php` por esta versión:

```php
<?php
declare(strict_types=1);

namespace Club\Modelo;

use PDO;

/** Las cuentas del club, leídas de la tabla usuarios. */
class Usuarios
{
    public function __construct(private PDO $pdo)
    {
    }

    /**
     * Comprueba un usuario y su contraseña.
     *
     * @return array{usuario: string, nombre: string, rol: string}|null la cuenta, sin su hash, o null si algo no coincide
     */
    public function autenticar(string $usuario, string $clave): ?array
    {
        $consulta = $this->pdo->prepare('SELECT usuario, nombre, rol, hash FROM usuarios WHERE usuario = :usuario');
        $consulta->execute(['usuario' => $usuario]);
        $cuenta = $consulta->fetch();
        if ($cuenta === false || !password_verify($clave, $cuenta['hash'])) {
            return null;
        }
        return ['usuario' => $cuenta['usuario'], 'nombre' => $cuenta['nombre'], 'rol' => $cuenta['rol']];
    }
}
```

El método público es el mismo, y el controlador que lo usa no cambia. Dentro hay una consulta preparada y un `fetch()` con su `false`. El hash sale de la tabla, se comprueba con `password_verify()` como en la UD3 y no sale de la clase.

**Entregar la conexión.** En `aplicacion.php` cambian tres cosas. Arriba, `use Club\Modelo\SalidasEnBD;` sustituye al `use` de `SalidasEnFichero`. Y en el paso 1, el almacén y la clase de las cuentas reciben `$pdo`:

```php
// 1. Las piezas: se crean aquí y se entregan a quien las necesita
$sesion   = new Sesion($config->get('inactividad_max'));
$pdo      = Conexion::abrir($config);                    // una conexión por petición, y se reparte desde aquí
$salidas  = new SalidasEnBD($pdo);
$fabricas = [
    PortadaControlador::class => fn() => new PortadaControlador($sesion, $config),
    SesionControlador::class  => fn() => new SesionControlador($sesion, $config, new Usuarios($pdo)),
```

La línea de `SalidasControlador` se queda como estaba hasta el apartado 8.

Ya nadie lee ficheros. Borra de `config/config.php` las dos líneas de `fichero_salidas` y `fichero_usuarios`, y borra `datos/salidas.php`, `datos/usuarios.php` y `src/Modelo/SalidasEnFichero.php`. Una búsqueda de `fichero_` en `ud6` no tiene que encontrar nada.

**Cómo se comprueba.** Con el guion `listar.php` del apartado 3 de la UD5, cambiando solo el almacén. La función `completas()` es la misma, letra a letra:

```php
<?php
declare(strict_types=1);
// consultas/almacen.php — el listar.php de la UD5, con el almacén nuevo. La función es la misma, letra a letra
use Club\Modelo\RepositorioSalidas;
use Club\Modelo\SalidasEnBD;

$pdo = require __DIR__ . '/../conectar.php';

/** Cuenta las salidas completas de cualquier almacén que cumpla el contrato. */
function completas(RepositorioSalidas $almacen): int {
    $total = 0;
    foreach ($almacen->todas() as $salida) {
        if ($salida->estaCompleta()) {
            $total++;
        }
    }
    return $total;
}

$almacen = new SalidasEnBD($pdo);
echo count($almacen->todas()), ' salidas, ', completas($almacen), " completas\n";
echo $almacen->porId(3)->nombre, ': ', $almacen->porId(3)->libres(), " libres\n";
var_dump($almacen->porId(99));
```

```
$ php consultas/almacen.php
12 salidas, 3 completas
Cañón de Añisclo: 6 libres
NULL
```

Las tres líneas de la UD5. La única diferencia es el número: el Cañón de Añisclo es ahora la salida 3. Y en el navegador, con el servidor en `ud6/publico`:

```
Formulario enviado a http://localhost:3000/entrar — como un visitante
Campos: usuario=lucia.ramos, clave=nopuedeser
HTTP/1.1 200 OK

Formulario enviado a http://localhost:3000/entrar — como un visitante
Campos: usuario=x' OR '1'='1, clave=ibones2026
HTTP/1.1 200 OK

Formulario enviado a http://localhost:3000/entrar — como un visitante
Campos: usuario=lucia.ramos, clave=ibones2026
HTTP/1.1 302 Found
Location: /salidas

view-source:http://localhost:3000/salidas — como lucia.ramos
        <span>Has entrado como Lucía Ramos.</span>
```

Una contraseña mala y el ataque del apartado 4 se quedan en el formulario, con un `200`. La contraseña de aula entra. Las cuentas salen de la tabla.

**Ejercicios del apartado.**

- **E17.** Escribe `consultas/ficha.php`, que reciba un identificador y enseñe el nombre y las plazas libres de esa salida, o el texto «No existe» si no la hay. Pruébalo con el 3 y con el 99. ¿Qué devuelve `fetch()` en el segundo caso, y qué pasa en tu guion si comparas con `null`?
- **E18.** Escribe `consultas/desplegable.php`, que pinte con el control `Desplegable` de la UD5 una lista de todas las salidas que no están completas: el identificador como valor y el nombre como texto. Usa `PDO::FETCH_KEY_PAIR`. Entrega el HTML que sale.
- **E19.** Monta `SalidasEnBD` y `Usuarios` en tu `ud6/` y entrégales la conexión. Entrega la salida de `consultas/almacen.php`, la de `php pruebas/probar.php` y la lista de ficheros que has borrado.
- **E20.** Haz un `var_dump()` de una fila de `usuarios` y otro de una fila de `inscripciones` (añade antes una inscripción a mano, y vuelve a cargar `crear-bd.sql` al terminar). Anota el tipo con el que llega cada columna. ¿Con qué tipo llega `apuntado_el`?

<div style="page-break-before: always;"></div>

## Apartado 6. Las mismas páginas, con datos de verdad

No has tocado ningún controlador ni ninguna vista, y la web ya enseña lo que hay en la tabla. Es lo que prometió la UD5: cambia el almacén y nada más. En este apartado se mira en el navegador, con el servidor en `ud6/publico`.

**Publicar: del conjunto de resultados a la página.** El camino de una fila hasta la pantalla tiene cuatro tramos. `SalidasEnBD` la lee y la convierte en un objeto. `Calendario` filtra y ordena los objetos. El controlador elige los de la página pedida. La vista los pinta, escapando cada dato con `e()`.

```
view-source:http://localhost:3000/salidas
<p class="resumen">12 salidas</p>
        <a href="/salidas/1"><strong>Ibón de Estanés</strong></a>

view-source:http://localhost:3000/salidas/3
<h1>Cañón de Añisclo</h1>
    <dt>Libres</dt><dd>6</dd>

view-source:http://localhost:3000/salidas/2
<h1>Peña Oroel</h1>
    <dt>Libres</dt><dd>Ninguna: está completa</dd>
```

Doce salidas. La ficha de la 3 es el Cañón de Añisclo, con sus 6 libres. La 2 es ahora Peña Oroel: es el identificador que cambió en el apartado 2.

| Dirección, tras `http://localhost:3000` | Busca con `Ctrl+F` | Coincidencias |
|---|---|---|
| `/salidas` | `class="tarjeta"` | 5 |
| `/salidas?pagina=3` | `class="tarjeta"` | 2 |
| `/salidas?dificultad=alta` | `class="tarjeta"` | 4 |
| `/salidas?q=ibón` | `class="tarjeta"` | 2 |
| `/salidas?q=ibon` | `class="tarjeta"` | 1 |

Las cuentas de la UD5: 5 por página, 2 en la tercera (12 − 10), 4 de dificultad alta.

Las dos últimas filas son la búsqueda. La sigue haciendo `Calendario`, en PHP, sobre los objetos: por eso distingue las tildes, igual que en la UD5. Con `ibón` salen dos. Sin tilde, solo «Ibones de Anayet». El `LIKE` del apartado 4 habría dado tres en los dos casos. No es un fallo: son dos reglas distintas, y la aplicación conserva la suya.

**El error típico** es dejar de escapar «porque el dato viene de mi base de datos». Una base de datos guarda lo que le llegó, y le llegó de un formulario. Pon marcas de HTML en un nombre, en Workbench y como `root`:

```sql
UPDATE salidas SET nombre = '<b>Peña</b> Oroel' WHERE id = 2;
```

```
view-source:http://localhost:3000/salidas/2
<h1>&lt;b&gt;Peña&lt;/b&gt; Oroel</h1>
```

La página enseña las marcas como texto, porque la vista escribe `e($salida->nombre)`. Sin `e()`, el navegador las habría obedecido. **Así se comprueba.** Vuelve a cargar `crear-bd.sql` para dejar el nombre como estaba.

**Lo que no existe es un `404`.**

```
Red › 99 › Encabezados de respuesta
HTTP/1.1 404 Not Found

Red › abc › Encabezados de respuesta
HTTP/1.1 404 Not Found

Red › 3 › Encabezados de respuesta
HTTP/1.1 200 OK
```

Tampoco has escrito nada para esto. El controlador llama a `porId()`, que devuelve `null` para el 99, y lanza `NoEncontrado`, como en la UD5. Para `abc` ni siquiera se consulta: `filter_var()` lo descarta antes. Hay una excepción que no es de tu aplicación y depende de la versión de PHP: con algunas, una dirección cuyo último trozo lleva un punto, como `/salidas/3.5`, el servidor de desarrollo la toma por el nombre de un fichero, no lo encuentra y contesta él con su propio `404`, sin llegar a `index.php`. Con el PHP del aula la petición sí llega, y el `404` es el tuyo, como el de `abc`.

**El error típico** es no mirar ese `null` y pedirle el nombre: un error fatal y un `500`, donde tenía que haber un `404`. **Se comprueba** en la pestaña Red, con una dirección inventada.

**Paginar en la base de datos: `COUNT` y `LIMIT`.** La aplicación pagina como en la UD5: trae las doce salidas y se queda con cinco. Con doce filas, da igual. Con doce mil, cada visita movería doce mil filas para enseñar cinco. La forma que aguanta el crecimiento son dos consultas con la misma condición: una cuenta y la otra trae solo la página.

```php
<?php
declare(strict_types=1);
// consultas/pagina-con-total.php — una página de una búsqueda y su total. Uso: php consultas/pagina-con-total.php media 2
$pdo = require __DIR__ . '/../conectar.php';

$dificultad = $argv[1] ?? 'media';
$pagina     = max(1, (int) ($argv[2] ?? 1));
$porPagina  = 3;

$cuenta = $pdo->prepare('SELECT COUNT(*) FROM salidas WHERE dificultad = :dificultad');
$cuenta->execute(['dificultad' => $dificultad]);
$total   = $cuenta->fetchColumn();
$paginas = max(1, (int) ceil($total / $porPagina));

$consulta = $pdo->prepare('SELECT nombre, fecha FROM salidas WHERE dificultad = :dificultad ORDER BY fecha LIMIT :cuantas OFFSET :desde');
$consulta->bindValue('dificultad', $dificultad);
$consulta->bindValue('cuantas', $porPagina, PDO::PARAM_INT);
$consulta->bindValue('desde', ($pagina - 1) * $porPagina, PDO::PARAM_INT);
$consulta->execute();

echo "$total salidas, $paginas páginas. Página $pagina:\n";
foreach ($consulta as $fila) {
    echo '  ', $fila['fecha'], '  ', $fila['nombre'], "\n";
}
```

```
$ php consultas/pagina-con-total.php media 1
4 salidas, 2 páginas. Página 1:
  2026-10-04  Ibón de Estanés
  2026-11-15  Mallos de Riglos
  2026-11-22  Cañón del Vero

$ php consultas/pagina-con-total.php media 2
4 salidas, 2 páginas. Página 2:
  2026-11-29  Basa de la Mora (Ibón de Plan)
```

La cuenta, a la vista: hay 4 salidas de dificultad media, y de 3 en 3 son `ceil(4 / 3)` = 2 páginas. `ceil()` redondea hacia arriba. La segunda página trae la salida que falta.

Dos detalles. El `WHERE` es el mismo en las dos consultas: si no lo fuera, el total no correspondería a lo que se pagina. Y en la segunda, los tres datos se unen con `bindValue()`. El de la dificultad va sin tipo, porque es un texto.

**El error típico** es el del apartado 5: contar en PHP lo que puede contar el gestor. **Se comprueba** con la suma: 3 + 1 = 4.

**Ejercicios del apartado.**

- **E21.** Añade a `SalidasEnBD` dos métodos: `contar(string $dificultad): int` y `pagina(string $dificultad, int $pagina, int $porPagina): array`, que devuelva objetos `Salida`. Una dificultad vacía no filtra. Escribe un guion que los use y entrega los recuentos de cada página para `alta`, para `baja` y sin filtro, con la suma. No hace falta cambiar el controlador.
- **E22.** Repite la prueba de las marcas con otro texto: `<script>alert(1)</script>` en el nombre de una salida. Entrega la línea del código fuente del calendario donde aparece y explica qué habría pasado si la tarjeta no usara `e()`. Vuelve a cargar `crear-bd.sql` al terminar.
- **E23.** Pide `/salidas/99`, `/salidas/0`, `/salidas/-1` y `/salidas/3.5`. Entrega el código de estado de cada una y di, para cada una, si llega a hacerse una consulta a la base de datos y por qué.

<div style="page-break-before: always;"></div>

## Apartado 7. Guardar y cambiar: `INSERT` y `UPDATE`

Hasta aquí la aplicación solo ha leído. Desde aquí escribe, y lo primero es lo que la UD5 dejó pendiente: la salida que publica una monitora tiene que guardarse.

**El contrato crece.** Añade a la interfaz `RepositorioSalidas` dos métodos:

```php
    /** Guarda una salida nueva, sin inscritos, y devuelve el identificador que le ha tocado. */
    public function crear(string $nombre, string $fecha, string $dificultad, int $plazas): int;

    /**
     * Cambia las plazas de una salida. Devuelve false si no ha cambiado ninguna fila.
     *
     * @throws \DomainException si quedarían menos plazas que inscritos
     */
    public function cambiarPlazas(int $id, int $plazas): bool;
```

Una interfaz obliga a todas las clases que la firman. Son dos: `SalidasEnBD` y `SalidasEnMemoria`, la de las pruebas.

**`INSERT` preparado y `lastInsertId()`.** En `SalidasEnBD`:

```php
    public function crear(string $nombre, string $fecha, string $dificultad, int $plazas): int
    {
        $consulta = $this->pdo->prepare(
            'INSERT INTO salidas (nombre, fecha, dificultad, plazas) VALUES (:nombre, :fecha, :dificultad, :plazas)'
        );
        $consulta->execute(['nombre' => $nombre, 'fecha' => $fecha, 'dificultad' => $dificultad, 'plazas' => $plazas]);
        return (int) $this->pdo->lastInsertId();
    }
```

Es una consulta preparada como las de leer: cuatro marcadores y un array con cuatro claves. Lo nuevo es la última línea. El `INSERT` no dice qué `id` tendrá la fila, porque lo pone MySQL. `lastInsertId()` se lo pregunta a la conexión: es el identificador que acaba de generar. Lo devuelve como texto, y el `(int)` lo convierte.

En el controlador, la acción `publicar()` cambia sus tres últimas líneas:

```php
        $id = $this->salidas->crear($valores['nombre'], $valores['fecha'], $valores['dificultad'], (int) $valores['plazas']);
        $this->sesion->avisar("Salida «{$valores['nombre']}» publicada.");
        return $this->redirigir('/salidas/' . $id);
```

Antes solo avisaba. Ahora guarda y redirige a la ficha de la salida nueva, que existe. Es el patrón de la UD3: después de un `POST` que cambia algo, una redirección. Entra como `elena.pueyo`, con `monitor2026`, y publica:

```
Formulario enviado a http://localhost:3000/salidas — como elena.pueyo
Campos: nombre=Raquetas en Lizara, fecha=2027-02-14, dificultad=media, plazas=20
HTTP/1.1 302 Found
Location: /salidas/13

view-source:http://localhost:3000/salidas/13 — como elena.pueyo
<p class="aviso">Salida «Raquetas en Lizara» publicada.</p>
<h1>Raquetas en Lizara</h1>
    <dt>Libres</dt><dd>20</dd>
```

`Location: /salidas/13`: el 13 es lo que devolvió `lastInsertId()`. **Se comprueba** donde están los datos, en Workbench:

```sql
SELECT id, nombre, fecha, dificultad, plazas, inscritos FROM salidas WHERE id = 13;
```

```
+----+--------------------+------------+------------+--------+-----------+
| id | nombre             | fecha      | dificultad | plazas | inscritos |
+----+--------------------+------------+------------+--------+-----------+
| 13 | Raquetas en Lizara | 2027-02-14 | media      |     20 |         0 |
+----+--------------------+------------+------------+--------+-----------+
```

Los inscritos valen 0 sin que nadie lo haya escrito: es el `DEFAULT 0` de la columna.

**El error típico** es montar el `INSERT` con los valores del formulario dentro del texto. Es la inyección del apartado 4, y aquí escribe.

**La regla en el modelo y la restricción en la tabla.** El formulario ha pasado por `ReglasSalida::validar()` antes de guardar. Este guion se lo salta y llama al almacén directamente, con una dificultad inventada:

```php
<?php
declare(strict_types=1);
// consultas/sin-formulario.php — una salida imposible, guardada sin pasar por ReglasSalida: ¿quién la para?
use Club\Modelo\SalidasEnBD;

$pdo     = require __DIR__ . '/../conectar.php';
$almacen = new SalidasEnBD($pdo);

try {
    $almacen->crear('Travesía de Guara', '2027-03-14', 'extrema', 12);
    echo "Guardada.\n";
} catch (PDOException $e) {
    echo $e->getMessage(), "\n";
}
echo 'Salidas en la tabla: ', count($almacen->todas()), "\n";
```

```
$ php consultas/sin-formulario.php
SQLSTATE[01000]: Warning: 1265 Data truncated for column 'dificultad' at row 1
Salidas en la tabla: 13
```

La ha parado la tabla. `Data truncated for column 'dificultad'` es lo que dice MySQL cuando un valor no está en la lista de un `ENUM`. Sigue habiendo 13 salidas.

Las dos defensas hacen trabajos distintos. `ReglasSalida` contesta con una frase para una persona, junto a su campo. La tabla contesta con un error para quien programa, y solo se llega a ella cuando algo se ha saltado la primera. **La tentación** es quitar una porque existe la otra.

**`UPDATE` con `WHERE`, y `rowCount()`.** Una monitora necesita cambiar las plazas de una salida. En `SalidasEnBD`:

```php
    public function cambiarPlazas(int $id, int $plazas): bool
    {
        $consulta = $this->pdo->prepare('UPDATE salidas SET plazas = :plazas WHERE id = :id');
        try {
            $consulta->execute(['plazas' => $plazas, 'id' => $id]);
        } catch (PDOException $e) {
            if ($e->errorInfo[1] === 3819) {                  // el número de MySQL para una restricción CHECK
                throw new \DomainException('No puede haber menos plazas que personas inscritas.');
            }
            throw $e;
        }
        return $consulta->rowCount() === 1;
    }
```

- El `WHERE id = :id` decide qué fila cambia. Es lo más importante de la sentencia.
- `rowCount()` dice cuántas filas ha cambiado la última ejecución. Aquí tiene que ser una.
- El `try` y el `catch` son el último punto del apartado.

**El error típico** es olvidar el `WHERE`. Este guion lo enseña sin romper nada, porque deshace sus cambios al acabar con `rollBack()`, que se explica en el apartado 8. Ejecútalo con la base de datos recién cargada:

```php
<?php
declare(strict_types=1);
// consultas/sin-where.php — cuántas filas cambia un UPDATE, con WHERE y sin él. Lo deshace al acabar
$pdo = require __DIR__ . '/../conectar.php';

$pdo->beginTransaction();                                    // todo lo de abajo se deshace con el rollBack() del final
$con = $pdo->prepare('UPDATE salidas SET plazas = plazas + 1 WHERE id = :id');
$con->execute(['id' => 3]);
echo 'Filas cambiadas con WHERE: ', $con->rowCount(), "\n";

$sin = $pdo->prepare('UPDATE salidas SET plazas = plazas + 1');
$sin->execute();
echo 'Filas cambiadas sin WHERE: ', $sin->rowCount(), "\n";
$pdo->rollBack();
```

```
$ php consultas/sin-where.php
Filas cambiadas con WHERE: 1
Filas cambiadas sin WHERE: 12
```

Sin `WHERE`, las doce salidas del club habrían ganado una plaza. MySQL no pregunta si estás seguro. **Se comprueba** con `rowCount()`: un cambio pensado para una fila que dice otro número es un fallo.

Un aviso sobre ese número: MySQL cuenta las filas que **cambian**, no las que encuentra. Si guardas las mismas plazas que ya había, `rowCount()` da 0, aunque la salida exista.

En `SalidasEnMemoria` van los dos métodos gemelos, para que las pruebas sigan teniendo un almacén completo:

```php
    public function crear(string $nombre, string $fecha, string $dificultad, int $plazas): int
    {
        $id = $this->salidas === [] ? 1 : max(array_keys($this->salidas)) + 1;
        $this->salidas[$id] = new Salida($id, $nombre, $fecha, $dificultad, $plazas);
        return $id;
    }

    public function cambiarPlazas(int $id, int $plazas): bool
    {
        $antes = $this->porId($id);
        if ($antes === null) {
            return false;
        }
        if ($plazas < $antes->inscritos()) {
            throw new \DomainException('No puede haber menos plazas que personas inscritas.');
        }
        $this->salidas[$id] = new Salida($id, $antes->nombre, $antes->fecha, $antes->dificultad, $plazas, $antes->inscritos());
        return true;
    }
```

Un objeto `Salida` no deja cambiar sus plazas, así que `cambiarPlazas()` crea otro con los mismos datos y las plazas nuevas.

**El formulario de las plazas.** Son dos rutas, dos acciones y una vista. En `rutas.php`, debajo de la de inscripción:

```php
$enrutador->get('/salidas/{id}/plazas', [SalidasControlador::class, 'plazas'], 'monitor');
$enrutador->post('/salidas/{id}/plazas', [SalidasControlador::class, 'cambiarPlazas'], 'monitor');
```

En `SalidasControlador`, antes de `buscar()`:

```php
    /** GET /salidas/{id}/plazas — solo monitores. */
    public function plazas(string $id, string $valor = '', ?string $error = null): string
    {
        $salida = $this->buscar($id);
        $regla  = ReglasSalida::CAMPOS['plazas'];
        $campo  = new Campo('plazas', 'Plazas', 'number', $valor === '' ? (string) $salida->plazas() : $valor, ['required' => 'required', 'min' => $regla['min'], 'max' => $regla['max']], $error);
        $formulario = new Formulario("/salidas/{$salida->id}/plazas", 'post', [$campo], 'Guardar', $this->sesion->token());
        return $this->vista('plazas', ['salida' => $salida, 'formulario' => $formulario], 'Cambiar plazas');
    }

    /** POST /salidas/{id}/plazas — solo monitores. */
    public function cambiarPlazas(string $id): string
    {
        $this->exigirToken();
        $salida = $this->buscar($id);
        $valor  = texto($_POST, 'plazas');
        $regla  = ReglasSalida::CAMPOS['plazas'];
        $plazas = filter_var($valor, FILTER_VALIDATE_INT, ['options' => ['min_range' => $regla['min'], 'max_range' => $regla['max']]]);
        if ($plazas === false) {
            return $this->plazas($id, $valor, "Plazas: un número entero entre {$regla['min']} y {$regla['max']}.");
        }
        try {
            $this->salidas->cambiarPlazas($salida->id, $plazas);
        } catch (\DomainException $e) {
            return $this->plazas($id, $valor, $e->getMessage());
        }
        $this->sesion->avisar("{$salida->nombre}: ahora tiene $plazas plazas.");
        return $this->redirigir('/salidas/' . $salida->id);
    }
```

`plazas()` pinta un formulario de un solo campo, con los límites de `ReglasSalida`. `cambiarPlazas()` sigue el orden de siempre: el token, la salida, la validación con `filter_var()` y sus dos límites, el almacén y la redirección. Si algo no vale, vuelve a pintar el formulario con el error. La barra de `\DomainException` está porque esa clase es de PHP, no del espacio de nombres del controlador.

La vista nueva, `vistas/plazas.php`:

```php
<?php declare(strict_types=1); // vistas/plazas.php — recibe: $salida (un objeto Salida), $formulario (un control) ?>
<h1>Plazas de <?= e($salida->nombre) ?></h1>
<p><?= e($salida->inscritos()) ?> personas inscritas.</p>
<?= $formulario->pintar() ?>
```

Y la ficha necesita un enlace para llegar. En `ver()`, la línea del `return` se sustituye por estas:

```php
        $borrado = $this->sesion->rol() === 'administracion'
            ? new Formulario("/salidas/{$salida->id}/borrado", 'post', [], 'Borrar esta salida', $this->sesion->token())
            : null;
        return $this->vista('ficha', [
            'salida' => $salida, 'formulario' => $formulario, 'nota' => $opcion['aviso'] ?? null,
            'borrado' => $borrado, 'editable' => $this->sesion->rol() === 'monitor',
        ], $salida->nombre);
    }
```

En `vistas/ficha.php`, antes del enlace de volver:

```php
<?php if ($editable): ?>
<p><a href="<?= e(url('/salidas/' . $salida->id . '/plazas')) ?>">Cambiar las plazas</a></p>
<?php endif; ?>
<?php if ($borrado !== null): ?>
<?= $borrado->pintar() ?>
<?php endif; ?>
```

El botón de borrar es para el apartado 8. Como monitora, en la ficha del Cañón de Añisclo:

```
Formulario enviado a http://localhost:3000/salidas/3/plazas — como elena.pueyo
Campos: plazas=18
HTTP/1.1 302 Found
Location: /salidas/3

view-source:http://localhost:3000/salidas/3 — como elena.pueyo
<p class="aviso">Cañón de Añisclo: ahora tiene 18 plazas.</p>
    <dt>Plazas</dt><dd>18</dd>
    <dt>Libres</dt><dd>9</dd>
```

De 15 plazas a 18: con 9 inscritos, quedan 18 − 9 = 9 libres.

**Traducir el error de la base de datos.** Ahora pide 5 plazas para esa misma salida, que tiene 9 inscritos:

```
Formulario enviado a http://localhost:3000/salidas/3/plazas — como elena.pueyo
Campos: plazas=5
HTTP/1.1 200 OK
    <p class="error">No puede haber menos plazas que personas inscritas.</p>
```

El formulario no lo sabía: 5 está entre sus límites. Lo ha parado la restricción `ck_salidas_inscritos`. Si haces el mismo cambio en Workbench, MySQL contesta esto:

```sql
UPDATE salidas SET plazas = 5 WHERE id = 3;
```

```
ERROR 3819 (HY000): Check constraint 'ck_salidas_inscritos' is violated.
```

Eso no se le enseña a una monitora. Por eso `cambiarPlazas()` captura la `PDOException` y mira su número. `errorInfo` es un array que acompaña a toda excepción de PDO: en la posición 0 está el `SQLSTATE`, en la 1 el número del gestor y en la 2 el texto. Si el número es `3819`, el de una restricción `CHECK`, lanza una `\DomainException` con una frase para personas. Si es cualquier otro, vuelve a lanzar la misma excepción con `throw $e`: no sabe qué ha pasado, y no lo esconde.

El controlador captura la `\DomainException` y pinta su mensaje junto al campo. No sabe nada de SQL ni de números de error: la traducción se hace en el almacén, que es quien habla con la base de datos.

**El error típico** tiene dos formas. Una es enseñar el mensaje de la base de datos a quien visita. La otra es un `catch` que lo traduce todo a «ha habido un error»: tapa los fallos que sí hay que ver. **Se comprueba** con `depuracion` a `false`: el caso previsto da su frase, y uno imprevisto da el `500` de siempre.

**Ejercicios del apartado.**

- **E24.** Monta el alta en tu `ud6/`. Publica una salida y entrega el bloque del formulario con su `Location` y la fila en Workbench. Después recarga la ficha nueva con `F5`: ¿se ha guardado dos veces? Explica por qué no.
- **E25.** Envía el formulario de publicar con una dificultad que no está en la lista, editándolo en el panel Elementos. ¿Quién la para, y con qué mensaje? Después repite `sin-formulario.php` con `0` plazas. Entrega las dos respuestas y di cuál de las dos defensas ha actuado en cada caso.
- **E26.** La regla «no menos plazas que inscritos» la hace cumplir hoy solo la tabla. Escríbela también en PHP, en `cambiarPlazas()` del controlador, antes de llamar al almacén, con el mismo mensaje. Demuestra que funciona. Después explica por qué no quitas la traducción del `3819`.
- **E27.** En `sin-where.php`, quita el `beginTransaction()` y el `rollBack()`, ejecútalo una vez y mira el calendario. Entrega cuántas filas han cambiado y cómo lo has arreglado.

<div style="page-break-before: always;"></div>

## Apartado 8. Borrar, y que no se rompa nada: integridad

Borrar no tiene vuelta atrás. Y apuntarse a una salida, que parece sencillo, son dos escrituras que tienen que ocurrir juntas. Este apartado trata de que los datos sigan siendo verdad cuando algo falla a medias, o cuando dos personas hacen lo mismo a la vez. Es lo que el resultado de aprendizaje llama mantener la **integridad** de la información.

**`DELETE`: por `POST`, con token y con rol.** El tercer método del contrato, en `RepositorioSalidas`:

```php
    /**
     * Borra una salida. Devuelve false si no existía.
     *
     * @throws \DomainException si tiene personas apuntadas
     */
    public function borrar(int $id): bool;
```

En `SalidasEnBD`:

```php
    public function borrar(int $id): bool
    {
        $consulta = $this->pdo->prepare('DELETE FROM salidas WHERE id = :id');
        try {
            $consulta->execute(['id' => $id]);
        } catch (PDOException $e) {
            if ($e->errorInfo[1] === 1451) {                  // el número de MySQL para «otra tabla usa esta fila»
                throw new \DomainException('No se puede borrar: hay personas apuntadas a esta salida.');
            }
            throw $e;
        }
        return $consulta->rowCount() === 1;
```

Tiene la forma de `cambiarPlazas()`: un `WHERE` con el identificador, un `rowCount()` y una traducción. En `SalidasEnMemoria`:

```php
    public function borrar(int $id): bool
    {
        $estaba = isset($this->salidas[$id]);
        unset($this->salidas[$id]);
        return $estaba;
    }
```

Borra la junta, y nadie más. La ruta, en `rutas.php`:

```php
$enrutador->post('/salidas/{id}/borrado', [SalidasControlador::class, 'borrar'], 'administracion');
```

Y la acción, en `SalidasControlador`:

```php
    /** POST /salidas/{id}/borrado — solo la junta. */
    public function borrar(string $id): string
    {
        $this->exigirToken();
        $salida = $this->buscar($id);
        try {
            $this->salidas->borrar($salida->id);
        } catch (\DomainException $e) {
            $this->sesion->avisar($e->getMessage());
            return $this->redirigir('/salidas/' . $salida->id);
        }
        $this->sesion->avisar("Salida «{$salida->nombre}» borrada.");
        return $this->redirigir('/salidas');
    }

```

Entra como `junta`, con `junta2026`. En la ficha de la salida 13, la que publicaste en el apartado 7, está el botón que dejó preparado `ver()`.

```
Red › borrado › Encabezados de respuesta
HTTP/1.1 405 Method Not Allowed
Allow: POST

Formulario enviado a http://localhost:3000/salidas/13/borrado — como junta
Campos: ningún campo
HTTP/1.1 302 Found
Location: /salidas

view-source:http://localhost:3000/salidas — como junta
<p class="aviso">Salida «Raquetas en Lizara» borrada.</p>
<p class="resumen">12 salidas</p>
```

El primer bloque es lo que pasa si alguien escribe la dirección del borrado en la barra del navegador. Eso es un `GET`, y la tabla de rutas solo conoce esa dirección con `POST`: contesta `405` y no borra nada. El segundo es el botón: `302`, y el calendario vuelve a tener doce salidas.

Son tres protecciones, y ninguna es nueva. La ruta es de `POST`. La acción exige el token de la sesión. Y la tabla de rutas reserva la dirección al perfil `administracion`.

**El error típico** es un enlace que borra: `<a href="/salidas/13/borrar">`. Un enlace es un `GET`, y un `GET` lo lanza cualquiera: un buscador que recorre la web, o una imagen puesta en otra página con esa dirección. **Se comprueba** como en el primer bloque: escribiendo la dirección a mano.

**Borrar lo que otros usan: la clave ajena.** Las inscripciones todavía se guardan en la sesión, así que apunta a Lucía a mano al Ibón de Estanés, la salida 1. En Workbench, como `root`:

```sql
INSERT INTO inscripciones (salida_id, usuario_id) VALUES (1, 1);
```

Después, la junta intenta borrar esa salida:

```
Formulario enviado a http://localhost:3000/salidas/1/borrado — como junta
Campos: ningún campo
HTTP/1.1 302 Found
Location: /salidas/1

view-source:http://localhost:3000/salidas/1 — como junta
<p class="aviso">No se puede borrar: hay personas apuntadas a esta salida.</p>
<h1>Ibón de Estanés</h1>
```

No se ha borrado. La ha parado la clave ajena `fk_inscripciones_salida`: hay una fila en `inscripciones` que apunta a esa salida, y si la salida desapareciera, esa fila se quedaría apuntando a nada. En Workbench, el mismo borrado contesta así:

```sql
DELETE FROM salidas WHERE id = 1;
```

```
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`club`.`inscripciones`, CONSTRAINT `fk_inscripciones_salida` FOREIGN KEY (`salida_id`) REFERENCES `salidas` (`id`))
```

`borrar()` reconoce ese error por su número, `1451`, y lo traduce a la frase que ha visto la junta.

Una precisión. La clave ajena protege las filas de `inscripciones`. Los inscritos «de antes», los del número que vino del fichero, no tienen fila: una salida que solo tenga de esos sí se puede borrar.

**La tentación** es `ON DELETE CASCADE`. Es una opción de la clave ajena que borra las inscripciones cuando se borra su salida. El error desaparece, y con él las inscripciones de todos los socios, sin que nadie lo haya decidido. La tabla del club no la lleva: prefiere negarse. **Se comprueba** intentando el borrado.

**Dos escrituras que van juntas: la transacción.** Apuntarse son dos cambios: un inscrito más en `salidas` y una fila en `inscripciones`. Para ver cómo queda una salida después de cada prueba, escribe antes este guion de ayuda. No tiene nada nuevo:

```php
<?php
declare(strict_types=1);
// consultas/estado.php — cómo está una salida: sus inscritos y quién tiene fila en inscripciones. Uso: php consultas/estado.php 3
$pdo = require __DIR__ . '/../conectar.php';

$consulta = $pdo->prepare('SELECT nombre, inscritos, plazas FROM salidas WHERE id = :id');
$consulta->execute(['id' => (int) $argv[1]]);
$salida = $consulta->fetch();

$consulta = $pdo->prepare('SELECT u.usuario FROM inscripciones i JOIN usuarios u ON u.id = i.usuario_id WHERE i.salida_id = :id ORDER BY u.usuario');
$consulta->execute(['id' => (int) $argv[1]]);
$apuntados = $consulta->fetchAll(PDO::FETCH_COLUMN);

echo $salida['nombre'], ': ', $salida['inscritos'], ' de ', $salida['plazas'], ' · filas en inscripciones: ', count($apuntados);
echo $apuntados === [] ? "\n" : ' (' . implode(', ', $apuntados) . ")\n";
```

Vuelve a cargar `crear-bd.sql`. Este otro guion hace los dos cambios uno detrás de otro, y el segundo falla, porque la cuenta `nadie` no existe:

```php
<?php
declare(strict_types=1);
// consultas/a-medias.php — apuntar a alguien con dos escrituras sueltas, cuando la segunda falla. Uso: php consultas/a-medias.php 3 nadie
$pdo = require __DIR__ . '/../conectar.php';

[$salida, $usuario] = [(int) $argv[1], $argv[2]];

$plaza = $pdo->prepare('UPDATE salidas SET inscritos = inscritos + 1 WHERE id = :salida AND inscritos < plazas');
$plaza->execute(['salida' => $salida]);
echo 'Primera escritura: ', $plaza->rowCount(), " plaza ocupada\n";

$fila = $pdo->prepare('INSERT INTO inscripciones (salida_id, usuario_id) SELECT :salida, id FROM usuarios WHERE usuario = :usuario');
$fila->execute(['salida' => $salida, 'usuario' => $usuario]);
echo 'Segunda escritura: ', $fila->rowCount(), " filas en inscripciones\n";
```

```
$ php consultas/a-medias.php 3 nadie
Primera escritura: 1 plaza ocupada
Segunda escritura: 0 filas en inscripciones
$ php consultas/estado.php 3
Cañón de Añisclo: 10 de 15 · filas en inscripciones: 0
```

10 de 15, y ninguna fila. Hay una plaza ocupada por nadie, y ningún error lo ha anunciado. Es **el error típico**: hacer la primera escritura y fallar en la segunda.

Una **transacción** es un grupo de cambios que la base de datos trata como uno solo: o quedan hechos todos, o no queda ninguno. Tiene tres órdenes.

- `beginTransaction()` la abre. Desde ahí, los cambios son provisionales.
- `commit()` los confirma todos.
- `rollBack()` los deshace todos.

Con ellas se escribe el tercer registro que anunció la UD5. Vuelve a cargar `crear-bd.sql` y crea `src/Modelo/RegistroEnBD.php`:

```php
<?php
declare(strict_types=1);

namespace Club\Modelo;

use PDO;

/** El registro de inscripciones, en la base de datos: lo que apunta una persona lo ve todo el club. */
class RegistroEnBD implements RegistroInscripciones
{
    public function __construct(private PDO $pdo)
    {
    }

    public function apuntados(int $idSalida): array
    {
        $consulta = $this->pdo->prepare(
            'SELECT u.usuario FROM inscripciones i JOIN usuarios u ON u.id = i.usuario_id
              WHERE i.salida_id = :salida ORDER BY i.apuntado_el, u.usuario'
        );
        $consulta->execute(['salida' => $idSalida]);
        return $consulta->fetchAll(PDO::FETCH_COLUMN);
    }

    /**
     * Dos escrituras que van juntas: la plaza que se ocupa y la fila de quién la ocupa. O las dos, o ninguna.
     *
     * @throws SalidaCompleta si otra persona se ha llevado la última plaza mientras tanto
     */
    public function apuntar(int $idSalida, string $socio): void
    {
        $this->pdo->beginTransaction();
        try {
            $plaza = $this->pdo->prepare('UPDATE salidas SET inscritos = inscritos + 1 WHERE id = :salida AND inscritos < plazas');
            $plaza->execute(['salida' => $idSalida]);
            if ($plaza->rowCount() === 0) {
                throw new SalidaCompleta('La salida se ha completado mientras te apuntabas.');
            }
            $fila = $this->pdo->prepare('INSERT INTO inscripciones (salida_id, usuario_id) SELECT :salida, id FROM usuarios WHERE usuario = :usuario');
            $fila->execute(['salida' => $idSalida, 'usuario' => $socio]);
            if ($fila->rowCount() === 0) {
                throw new \DomainException("No hay ninguna cuenta con el nombre $socio.");
            }
            $this->pdo->commit();
        } catch (\Throwable $e) {
            $this->pdo->rollBack();
            throw $e;
        }
    }
}
```

Lee `apuntar()` de arriba abajo.

1. Abre la transacción.
2. Ocupa la plaza, con un `UPDATE` cuyo `WHERE` tiene dos condiciones: que sea esa salida y que `inscritos < plazas`. Si no cambia ninguna fila, no quedaba sitio: lanza `SalidaCompleta`.
3. Escribe la fila. El `INSERT … SELECT` busca el `id` de la cuenta por su nombre de usuario y lo guarda. Si la cuenta no existe, no inserta nada, y el método lanza una excepción.
4. Si ha llegado hasta ahí, `commit()`.
5. Si algo ha lanzado una excepción, la que sea, el `catch` hace `rollBack()` y la vuelve a lanzar. `\Throwable` es el tipo de todo lo que se puede lanzar en PHP.

`apuntados()` lee los nombres con un `JOIN`, porque la tabla guarda identificadores y la interfaz de la UD5 habla de nombres de usuario. Usa el modo `PDO::FETCH_COLUMN` del apartado 5.

Entrégaselo a la aplicación. En `aplicacion.php`, `use Club\Modelo\RegistroEnBD;` sustituye al de `RegistroEnSesion`, y en la línea de `SalidasControlador`, `new RegistroEnBD($pdo)` ocupa el sitio de `new RegistroEnSesion($sesion)`. La clase `Inscripciones` no se toca: sigue pidiendo un `RegistroInscripciones`, y le da igual cuál.

El mismo caso de antes, ahora con el registro:

```php
<?php
declare(strict_types=1);
// consultas/apuntar.php — apunta a alguien con RegistroEnBD: las dos escrituras, en una transacción. Uso: php consultas/apuntar.php 3 nadie
use Club\Modelo\RegistroEnBD;

$pdo = require __DIR__ . '/../conectar.php';

try {
    (new RegistroEnBD($pdo))->apuntar((int) $argv[1], $argv[2]);
    echo "Apuntado.\n";
} catch (Throwable $e) {
    echo get_class($e), ': ', $e->getMessage(), "\n";
}
```

```
$ php consultas/apuntar.php 3 nadie
DomainException: No hay ninguna cuenta con el nombre nadie.
$ php consultas/estado.php 3
Cañón de Añisclo: 9 de 15 · filas en inscripciones: 0

$ php consultas/apuntar.php 3 lucia.ramos
Apuntado.
$ php consultas/estado.php 3
Cañón de Añisclo: 10 de 15 · filas en inscripciones: 1 (lucia.ramos)
```

Con la cuenta que no existe, 9 de 15: la plaza que ocupó el primer cambio se ha devuelto. Con Lucía, 10 de 15 y su fila. Las dos cosas, o ninguna. **Así se comprueba** una transacción: provocando el fallo en la segunda escritura y mirando la primera.

**La última plaza, pedida dos veces.** Queda una plaza. Jorge y Marta abren la ficha a la vez, los dos ven una libre y los dos pulsan el botón.

```php
<?php
declare(strict_types=1);
// consultas/ultima-plaza.php — dos personas piden la última plaza de la salida 6. Las dos han leído que queda una
use Club\Modelo\RegistroEnBD;
use Club\Modelo\SalidaCompleta;
use Club\Modelo\SalidasEnBD;

$pdo = require __DIR__ . '/../conectar.php';
$pdo->exec('UPDATE salidas SET inscritos = plazas - 1 WHERE id = 6');   // se prepara el caso: queda una plaza

$almacen  = new SalidasEnBD($pdo);
$registro = new RegistroEnBD($pdo);

$loQueVeJorge = $almacen->porId(6);
$loQueVeMarta = $almacen->porId(6);
echo 'Jorge lee: ', $loQueVeJorge->libres(), ' libre. Marta lee: ', $loQueVeMarta->libres(), " libre.\n";

foreach (['jorge.aisa', 'marta.gil'] as $socio) {
    try {
        $registro->apuntar(6, $socio);
        echo "$socio: dentro\n";
    } catch (SalidaCompleta $e) {
        echo "$socio: ", $e->getMessage(), "\n";
    }
}
```

```
$ php consultas/ultima-plaza.php
Jorge lee: 1 libre. Marta lee: 1 libre.
jorge.aisa: dentro
marta.gil: La salida se ha completado mientras te apuntabas.
$ php consultas/estado.php 6
Mallos de Riglos: 18 de 18 · filas en inscripciones: 1 (jorge.aisa)
```

Los dos leyeron lo mismo, y era verdad cuando lo leyeron. Entra Jorge. Cuando llega el `UPDATE` de Marta, la condición `inscritos < plazas` ya no se cumple: no cambia ninguna fila, y `apuntar()` lanza `SalidaCompleta`. Queda 18 de 18, con una sola fila.

Quien decide es la base de datos, en una sola sentencia que comprueba y escribe a la vez. **El error típico** es hacerlo en tres pasos: leer los inscritos, comprobar en PHP que caben y escribir después. Entre la lectura y la escritura cabe otra petición, y las dos escriben. La comprobación de `Salida::inscribir()` sigue en su sitio, y da el mensaje en el caso normal. La que no falla nunca es la del `WHERE`.

**La prueba del apartado 1, resuelta.** Con el registro ya entregado a la aplicación, repite las dos ventanas. Lucía se apunta a San Juan de la Peña, la salida 4:

```
Formulario enviado a http://localhost:3000/salidas/4/inscripcion — como lucia.ramos
Campos: ningún campo
HTTP/1.1 302 Found
Location: /salidas/4

view-source:http://localhost:3000/salidas/4 — como lucia.ramos
<p class="aviso">Inscripción registrada en San Juan de la Peña.</p>
    <dt>Libres</dt><dd>17</dd>
<p class="nota">Ya estás en esta salida.</p>

view-source:http://localhost:3000/salidas/4 — como jorge.aisa, en la ventana de incógnito
    <dt>Libres</dt><dd>17</dd>
    <button type="submit">Inscribirme</button>
```

Y Lucía, después de salir y volver a entrar:

```
view-source:http://localhost:3000/salidas/4 — como lucia.ramos, después de salir y volver a entrar
    <dt>Libres</dt><dd>17</dd>
<p class="nota">Ya estás en esta salida.</p>
```

Jorge ve una plaza menos: de 18 libres a 17. Y Lucía sigue apuntada. Los tres olvidos del apartado 1 ya no están. Las pruebas de la UD5 tampoco se han enterado de nada:

```
$ php pruebas/probar.php | tail -1
19 comprobaciones, 0 fallos
```

**Ejercicios del apartado.**

- **E28.** Monta el borrado en tu `ud6/`. Borra una salida sin personas apuntadas y después intenta borrar otra en la que se haya apuntado alguien. Entrega los dos bloques y la respuesta de MySQL al mismo borrado hecho en Workbench.
- **E29.** Demuestra que un `GET` no borra: escribe la dirección de borrado de una salida en la barra del navegador, como `junta`, y entrega el código de estado y la cabecera `Allow`. Después envía el `POST` sin el token, y otra vez con una cuenta de socio. Entrega los tres códigos y qué pieza contesta cada uno.
- **E30.** Estropea a propósito la segunda escritura de `RegistroEnBD`: escribe mal el nombre de la tabla `inscripciones`. Apunta a una socia con `consultas/apuntar.php` y mira el estado de la salida. Después quita las tres órdenes de la transacción y repite. Entrega las dos salidas, explica la diferencia y deja la clase como estaba.
- **E31.** Repite la última plaza con dos ventanas del navegador y dos socios. Deja antes una sola plaza en una salida, con un `UPDATE` en Workbench. Entrega lo que ve cada uno y el estado final. ¿Qué mensaje recibe el segundo, y de qué clase sale?
- **E32.** Escribe la baja: un método `borrarse(int $idSalida, string $socio): void` en `RegistroEnBD`, que borre la fila de `inscripciones` y reste un inscrito, las dos cosas en una transacción. ¿Qué tiene que pasar si esa persona no estaba apuntada? Pruébalo con un guion y entrega el estado de la salida antes y después.

<div style="page-break-before: always;"></div>

## Apartado 9. Otro gestor y otras herramientas: el mismo código con SQLite, y qué hace un ORM

Este apartado es de **lectura**: no se instala ni se ejecuta nada. Contesta a dos preguntas que te harán fuera del aula. ¿Qué habría que tocar si el club cambiara de gestor? ¿Y qué habría cambiado si, en lugar de escribir tú las consultas, las hubiera escrito un ORM?

**El mismo código con otro gestor.** El apartado 1 presentó SQLite, el gestor embebido: la base de datos es un fichero. PDO tiene un controlador para él, y el DSN es el nombre del controlador y la ruta de ese fichero:

```php
    'bd_dsn' => 'sqlite:' . __DIR__ . '/../datos/club.sqlite',
```

No hay servidor, ni puerto, ni usuario, ni contraseña. Al preparar este apartado se ha hecho la prueba: las tres tablas, creadas en un fichero de SQLite con los mismos datos, y las tres clases del modelo —`SalidasEnBD`, `Usuarios` y `RegistroEnBD`— **sin cambiar una letra**. Esto contestan:

```
12 salidas, 3 completas
Cañón de Añisclo: 6 libres
Entra lucia.ramos: sí
Apuntada. Inscritos en la 3: 10
Salida nueva, con el identificador 13
PDOException: SQLSTATE[23000]: Integrity constraint violation: 19 CHECK constraint failed: ck_salidas_inscritos
```

Las cinco primeras líneas son las de siempre: las doce salidas, el Cañón de Añisclo, el inicio de sesión, la inscripción con su transacción y un alta con su identificador. `prepare()`, `execute()`, `fetch()`, `lastInsertId()` y `beginTransaction()` no saben con qué gestor hablan. Es lo que da PDO.

La sexta línea es distinta, y enseña dónde se acaba eso. Es el intento de dejar 5 plazas en una salida con 10 inscritos. La restricción lo ha parado, pero el mensaje no es el del apartado 7: SQLite da a ese error el número 19, no el 3819. Tu `cambiarPlazas()` no lo ha reconocido y no lo ha traducido. Con una clave ajena pasa lo mismo.

Lo que cambiaría, entero:

| Qué | Con MySQL | Con SQLite |
|---|---|---|
| El DSN | Servidor, puerto, base de datos y codificación | La ruta de un fichero |
| El identificador automático | `INT UNSIGNED NOT NULL AUTO_INCREMENT` | `INTEGER PRIMARY KEY AUTOINCREMENT` |
| Una lista cerrada de valores | `ENUM('baja', 'media', 'alta')` | Un texto con `CHECK (dificultad IN ('baja', 'media', 'alta'))` |
| Las fechas | `DATE`: el 30 de febrero no entra | Se guardan como texto: el 30 de febrero entra |
| Las claves ajenas | Siempre vigiladas | Apagadas en cada conexión hasta que se envía `PRAGMA foreign_keys = ON` |
| Los números de error | 3819, 1451 | 19 para toda restricción |
| `LIKE '%ibon%'` sobre los nombres | 3 salidas: no distingue tildes | 1 salida: sí las distingue |
| Quién puede entrar | Usuarios con contraseña y permisos | Quien pueda leer el fichero |

Tres filas son del esquema, y se resuelven escribiendo otro `crear-bd.sql`. Las demás son de comportamiento, y son las que hacen daño: el código funciona y hace otra cosa.

**El error típico** es creer que el SQL es igual en todos los gestores. Las sentencias de cada día lo son casi siempre. Los tipos, los errores y las comparaciones de texto, no. **Se comprueba** con una tabla como esta, hecha antes de cambiar, y con las pruebas del apartado 10, pasadas contra el gestor nuevo.

**Qué es un ORM, y qué has escrito tú.** Un ORM es la tercera tecnología de la tabla del apartado 1: una librería que escribe el SQL a partir de llamadas a métodos, y devuelve objetos. Este es el trabajo de tu `SalidasEnBD` y de tu `RegistroEnBD`, escrito con Eloquent, el ORM de Laravel. Primero, el modelo. Es el `Salida` que leíste en el apartado 11 de la UD5, con dos líneas más:

```php
class Salida extends Model
{
    protected $fillable = ['nombre', 'fecha', 'dificultad', 'plazas'];
    public $timestamps = false;

    public function libres(): int
    {
        return $this->plazas - $this->inscritos;
    }
}
```

Esas dos líneas son lo que el ORM necesita que le digas de tu tabla. `$fillable` es la lista de columnas que se pueden rellenar de una vez desde un array: sin ella, Eloquent rechaza un `create()`. Y `$timestamps = false` le avisa de que la tabla no tiene las dos columnas de fecha, la de alta y la del último cambio, que él da por hechas y quiere escribir en cada cambio. Un ORM ahorra SQL, pero no adivina tu esquema.

Con ese modelo, las operaciones:

```php
use App\Models\Salida;
use Illuminate\Support\Facades\DB;

$todas  = Salida::all();
$salida = Salida::find(3);
$nueva  = Salida::create(['nombre' => 'Raquetas en Lizara', 'fecha' => '2027-02-14', 'dificultad' => 'media', 'plazas' => 20]);
$salida->update(['plazas' => 18]);
$salida->delete();

DB::transaction(function () use ($salida, $usuario) {
    // la plaza y la fila de la inscripción: los dos cambios, o ninguno
});
```

Se lee contra lo tuyo:

| Con Eloquent | Lo que escribiste tú | El SQL que hay debajo |
|---|---|---|
| `Salida::all()` | `todas()` | Un `SELECT` de toda la tabla |
| `Salida::find(3)` | `porId(3)` | Un `SELECT … WHERE id = ?`, preparado |
| `Salida::create([…])` | `crear(…)` y `lastInsertId()` | Un `INSERT` preparado |
| `$salida->update([…])` | `cambiarPlazas(…)` | Un `UPDATE … WHERE id = ?` |
| `$salida->delete()` | `borrar(…)` | Un `DELETE … WHERE id = ?` |
| `DB::transaction(…)` | `beginTransaction()`, `commit()` y `rollBack()` | Lo mismo: confirma al acabar y deshace si se lanza una excepción |

No hay nada en la primera columna que no sepas explicar con las otras dos. Eso es lo que te llevas de haberlo escrito a mano.

Lo que el ORM no hace por ti es lo que más ha costado en esta unidad. No decide qué restricciones lleva la tabla. No sabe que la última plaza se disputa con un `WHERE inscritos < plazas`. No elige qué cambios van juntos. Y no traduce el error de una restricción a una frase para una monitora.

**El error típico** es usar un ORM sin saber qué SQL lanza. Una línea que parece inocente, dentro de un bucle, puede hacer una consulta por vuelta. **Se comprueba** como en la tabla: emparejando cada llamada con su consulta. Si no sabes decir qué SQL hay debajo de una línea, todavía no la entiendes.

**Ejercicios del apartado.**

- **E33.** Sin ejecutar nada, escribe lo que cambiaría para llevar el club a SQLite: el valor de `bd_dsn` y las líneas de `crear-bd.sql` que hay que reescribir, con su versión nueva. Después di qué dos métodos de tu `SalidasEnBD` dejarían de traducir sus errores, y por qué.
- **E34.** Empareja cada una de estas cinco líneas de Eloquent con el método tuyo que hace ese trabajo y con el SQL que hay debajo: `Salida::where('dificultad', 'alta')->get()`, `Salida::where('dificultad', 'alta')->count()`, `Salida::orderBy('fecha')->skip(5)->take(5)->get()`, `Salida::find(99)` y `Salida::where('id', 3)->update(['plazas' => 18])`. Di, en cada una, qué devolvería si no hubiera ninguna fila.

<div style="page-break-before: always;"></div>

## Apartado 10. Probar y documentar una aplicación con base de datos

Las pruebas de la UD5 no tocaban ningún dato: usaban almacenes de memoria. Siguen valiendo, y las has visto pasar en cada apartado. Pero ahora hay una clase, `SalidasEnBD`, que solo se puede probar contra una base de datos de verdad. Y una prueba que escribe deja rastro.

**Probar sin dejar rastro: todo dentro de una transacción.** El apartado 8 enseñó que lo que se escribe después de `beginTransaction()` es provisional hasta el `commit()`. Una prueba puede aprovecharlo: abre la transacción, escribe lo que necesite, comprueba, y al final hace `rollBack()`. Crea `pruebas/probar-bd.php`:

```php
<?php
declare(strict_types=1);
// pruebas/probar-bd.php — el almacén de salidas, probado contra la base de datos sin dejar rastro. Se ejecuta con: php pruebas/probar-bd.php
use Club\Modelo\SalidasEnBD;

$pdo = require __DIR__ . '/../conectar.php';

$hechas = 0;
$fallos = 0;

function comprobar(string $que, bool $condicion): void {
    global $hechas, $fallos;
    $hechas++;
    if (!$condicion) {
        $fallos++;
    }
    echo $condicion ? '  bien   ' : '  FALLA  ', $que, "\n";
}

function lanza(string $clase, callable $funcion): bool {
    try {
        $funcion();
    } catch (Throwable $e) {
        return $e instanceof $clase;
    }
    return false;
}

$almacen = new SalidasEnBD($pdo);
$antes   = count($almacen->todas());

$pdo->beginTransaction();                                    // todo lo que escriban las pruebas es provisional

echo "SalidasEnBD\n";
$id = $almacen->crear('Salida de prueba', '2027-01-17', 'baja', 10);
comprobar('crear() guarda una salida más', count($almacen->todas()) === $antes + 1);
comprobar('que nace sin inscritos', $almacen->porId($id)->inscritos() === 0);
comprobar('cambiarPlazas() cambia esa fila', $almacen->cambiarPlazas($id, 12) && $almacen->porId($id)->plazas() === 12);
$pdo->prepare('UPDATE salidas SET inscritos = 12 WHERE id = :id')->execute(['id' => $id]);
comprobar('y no deja menos plazas que inscritos', lanza(DomainException::class, fn() => $almacen->cambiarPlazas($id, 5)));
comprobar('una dificultad inventada no entra', lanza(PDOException::class, fn() => $almacen->crear('Mal', '2027-01-17', 'extrema', 10)));
comprobar('borrar() la quita', $almacen->borrar($id) && $almacen->porId($id) === null);
comprobar('y borrar lo que no existe devuelve false', $almacen->borrar($id) === false);

$pdo->rollBack();                                            // y aquí se deshace todo

echo "\n$hechas comprobaciones, $fallos fallos\n";
echo 'Salidas antes: ', $antes, '. Salidas después: ', count($almacen->todas()), ".\n";
exit($fallos === 0 ? 0 : 1);
```

`comprobar()` y `lanza()` son las de `probar.php`. Lo nuevo son tres cosas.

- `$antes` cuenta las salidas **antes** de empezar. Las pruebas no dan por hecho que haya doce: comparan con lo que había.
- Entre `beginTransaction()` y `rollBack()` se crea una salida, se le cambian las plazas, se le suben los inscritos, se intenta estropearla de dos maneras y se borra. Cada paso se comprueba leyendo de la propia base de datos: dentro de una transacción, tu conexión sí ve sus cambios provisionales.
- La última línea vuelve a contar, ya fuera.

```
$ php pruebas/probar-bd.php
SalidasEnBD
  bien   crear() guarda una salida más
  bien   que nace sin inscritos
  bien   cambiarPlazas() cambia esa fila
  bien   y no deja menos plazas que inscritos
  bien   una dificultad inventada no entra
  bien   borrar() la quita
  bien   y borrar lo que no existe devuelve false

7 comprobaciones, 0 fallos
Salidas antes: 12. Salidas después: 12.
```

Siete comprobaciones, y doce salidas antes y después. Tus datos de trabajo no se han movido.

Tiene dos límites, y conviene conocerlos.

- **El contador no vuelve atrás.** `rollBack()` deshace las filas, pero no el contador de `AUTO_INCREMENT`. La próxima salida que publiques después de estas pruebas no será la 13: será la 14.
- **No sirve para probar lo que abre su propia transacción.** `RegistroEnBD::apuntar()` llama a `beginTransaction()`, y PDO no deja abrir una dentro de otra: contesta `There is already an active transaction`. Lo que tiene transacción propia se prueba como en el apartado 8, con guiones, y después se vuelve al principio.

**El error típico** es probar contra los datos buenos sin protección: cada pasada deja una «Salida de prueba» más en el calendario. **Se comprueba** con el recuento de antes y después.

**Volver al principio.** Para todo lo demás está `crear-bd.sql`. Cargarlo deja la base de datos como el primer día: las doce salidas, las ocho cuentas, ninguna inscripción y los contadores a cero. Lo has hecho ya muchas veces en la unidad.

**El error típico** es arreglar los datos a mano: borrar en Workbench la salida que sobra y corregir el número que ha quedado mal. Nunca queda exactamente igual, y la siguiente prueba falla por un motivo que no es suyo. **Se comprueba** cargando el guion y repitiendo la consulta de los recuentos del apartado 2.

**Documentar: que otra persona la ponga en marcha.** Una aplicación con base de datos no funciona al clonarla. Le faltan la base de datos, el usuario y el fichero local, y ninguno de los tres está en el repositorio. Lo que sí tiene que estar es la manera de crearlos. Eso es el `README.md` de `ud6/`:

```markdown
# Web del Club de Montaña Os Ibones

Calendario de salidas del club, con inscripciones. Aplicación PHP con un MVC propio y los datos en MySQL. El club y sus datos son ficticios.

## Qué necesita

- PHP con la extensión `pdo_mysql` activada.
- MySQL Server, serie 8.4, en marcha en este equipo (puerto 3306).

## Puesta en marcha

Desde la raíz del repositorio:

1. Crea la base de datos: carga `ud6/datos/crear-bd.sql` como `root`. Se puede cargar las veces que haga falta: deja siempre lo mismo.
2. Crea el usuario de la aplicación: copia `ud6/datos/crear-usuario.ejemplo.sql` como `crear-usuario.sql`, escribe en la copia una contraseña y cárgala como `root`.
3. Dile esa contraseña a la aplicación: copia `ud6/config/config.local.ejemplo.php` como `config.local.php` y escríbela en `bd_clave`.
4. Comprueba el equipo: `php ud6/comprobar-entorno.php`. Tiene que acabar en «Entorno preparado».
5. Sirve la carpeta `ud6/publico` y abre `/salidas`.

Las dos copias de los pasos 2 y 3 no se suben: están en `.gitignore`.

## Pruebas

Desde `ud6/`: `php pruebas/probar.php` (las reglas, sin base de datos) y `php pruebas/probar-bd.php` (el almacén, contra la base de datos; no deja rastro).

## Cuentas de aula

| Perfil | Usuarios | Contraseña |
|---|---|---|
| Socios | `lucia.ramos`, `jorge.aisa`, `marta.gil`, `pablo.lobera`, `nuria.sanz` | `ibones2026` |
| Monitores | `carlos.mur`, `elena.pueyo` | `monitor2026` |
| Junta | `junta` | `junta2026` |

## La base de datos

| Tabla | Qué guarda | Lo que no deja hacer |
|---|---|---|
| `usuarios` | Las cuentas, con el hash de su contraseña | Dos cuentas con el mismo nombre de usuario |
| `salidas` | El calendario, con sus plazas y sus inscritos | Más inscritos que plazas; una dificultad que no sea baja, media o alta |
| `inscripciones` | Quién va a qué salida | Apuntarse dos veces; apuntarse a una salida que no existe; borrar una salida con personas apuntadas |

La aplicación entra con el usuario `club`, que solo puede leer y escribir filas de esa base de datos.
```

Tiene las tres cosas que alguien necesita y no puede adivinar.

- **La puesta en marcha**, en pasos numerados y en orden, con su comprobación. Son tus ocho pasos del «Entorno de trabajo», contados para quien ya tiene MySQL instalado.
- **El esquema**, en una tabla: qué guarda cada tabla y qué no deja hacer. Quien llega no tiene por qué leer el SQL para saberlo.
- **Las cuentas de prueba.** Son de aula y por eso están escritas. Las contraseñas de la base de datos no están, ni tienen que estar.

Las decisiones, con su porqué, van como siempre en `DECISIONES.md`: por qué PDO, por qué la aplicación no entra como `root`, por qué `inscritos` es una columna.

**El error típico** es «en mi equipo funciona». Funciona porque en tu equipo están tu base de datos y tu fichero local. **Se comprueba** de una sola manera: en una carpeta limpia. Clona tu repositorio en otra carpeta, sigue tu README al pie de la letra y no hagas nada que no esté escrito. Lo que tengas que improvisar es lo que le falta.

**Ejercicios del apartado.**

- **E35.** Escribe `pruebas/probar-usuarios.php`, con tres comprobaciones de la clase `Usuarios` dentro de una transacción: que una cuenta de aula entra con su contraseña, que con otra no entra, y que una cuenta nueva, insertada por la prueba con un hash hecho con `password_hash()`, entra y después no deja rastro. Entrega la salida y el recuento de usuarios de antes y de después.
- **E36.** Escribe el `README.md` de tu `ud6/` y pídele a un compañero que lo siga en una carpeta limpia de su equipo, sin ayuda. Entrega el README y la lista de lo que tu compañero ha tenido que preguntarte. Corrígelo hasta que no pregunte nada.

<div style="page-break-before: always;"></div>

## Apartado 11. Errores frecuentes

Los seis errores de este apartado dicen dónde mirar si se lee su mensaje entero. Casi todos los has visto ya: aquí están juntos, con lo que significa cada uno y con su arreglo.

**Error 1.** **`could not find driver`.** La traza empieza por `Uncaught PDOException: could not find driver`. PHP no tiene el controlador de MySQL. No es un fallo de tu código ni de la base de datos: es el paso 3 del «Entorno de trabajo». Si te pasa en el navegador y no en el terminal, te falta el `PHP Server: Reload server`.

**Error 2.** **La conexión no se abre.** El número entre corchetes dice por qué:

| Lo que dice | Qué ha pasado | Dónde se arregla |
|---|---|---|
| `SQLSTATE[HY000] [2002] Connection refused` | Nadie escucha en ese puerto: el servidor está parado, o el puerto del DSN no es el suyo | Paso 2 del entorno, o `bd_dsn` |
| `SQLSTATE[HY000] [1045] Access denied for user 'club'@'localhost' (using password: YES)` | El servidor contesta y no acepta ese usuario con esa contraseña | `bd_clave`, en `config.local.php` |
| `SQLSTATE[HY000] [1045] Access denied for user 'club'@'localhost' (using password: NO)` | Lo mismo, pero no se ha enviado ninguna contraseña: falta el fichero local, o su clave está mal escrita | `config.local.php` |
| `SQLSTATE[HY000] [1044] Access denied for user 'club'@'localhost' to database 'clubb'` | El usuario entra, pero no tiene permiso sobre esa base de datos, o no existe | `dbname`, o cargar `crear-bd.sql` |

En Windows, el texto del primero lo escribe el sistema y es otro. El número es el mismo.

**Error 3.** **`SQLSTATE[HY093]: Invalid parameter number`.** Los marcadores del SQL y las claves del array de `execute()` no casan. Tiene tres causas. Un marcador escrito entre comillas, que ya no es un marcador (apartado 4). Una clave de más o de menos en el array. Y **el mismo marcador usado dos veces** en una consulta, por ejemplo para buscar un texto en dos columnas: con el servidor preparando, cada marcador se usa una sola vez. Se arregla con dos nombres, `:texto1` y `:texto2`, y dos claves con el mismo valor.

**Error 4.** **`Trying to access array offset`.** Es un aviso, no un error, y por eso la página sigue y sale a medias. Has usado como fila lo que devolvió `fetch()` cuando no había fila: un `false` (apartado 5). El arreglo no es callar el aviso. Es mirar el `false` antes de usarlo.

**Error 5.** **`command denied to user 'club'@'localhost'`.** Entero es `SQLSTATE[42000]: Syntax error or access violation: 1142 DROP command denied to user 'club'@'localhost' for table 'inscripciones'`. No hagas caso de «Syntax error»: PDO pone ese rótulo a todo lo que lleva ese código. Lo que importa es el final: el usuario de la aplicación ha intentado algo que sus permisos no cubren. Casi nunca se arregla dándole más permisos. Lo normal es que esa orden no sea trabajo de la aplicación, sino de `crear-bd.sql`, que se carga como `root`.

**Error 6.** **`There is already an active transaction`.** Has llamado a `beginTransaction()` con una transacción ya abierta. Pasa cuando un método que abre la suya se llama desde otro que ya había abierto una, o desde una prueba como la del apartado 10. Una operación, una transacción: la abre quien conoce la operación entera.

**Ejercicio del apartado.**

- **E37.** Estos cinco mensajes son reales, de la base de datos del club. Para cada uno, di qué significa, escribe una línea de PHP o de SQL que lo provoque y di cómo se arregla. (a) `SQLSTATE[42S22]: Column not found: 1054 Unknown column 'plaza' in 'field list'` (b) `SQLSTATE[23000]: Integrity constraint violation: 1062 Duplicate entry '3-1' for key 'inscripciones.PRIMARY'` (c) `SQLSTATE[HY093]: Invalid parameter number: parameter was not defined` (d) `SQLSTATE[42000]: Syntax error or access violation: 1064 You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near '' at line 1` (e) `SQLSTATE[23000]: Integrity constraint violation: 19 CHECK constraint failed: ck_salidas_inscritos`, que no es de MySQL: ¿de qué gestor es, y qué método de tu almacén lo habría dejado pasar sin traducir?

<div style="page-break-before: always;"></div>

## Apartado 12. La IA en esta unidad

Puedes usar un asistente de IA en esta unidad con la regla del módulo: **el uso se declara en el `DECISIONES.md` de cada entrega**, y lo que entregas lo defiendes.

- **Usos razonables aquí**:
    - Pedir otra explicación de una idea que se resista: qué diferencia hay entre emular una consulta preparada y prepararla en el servidor, o por qué la última plaza la decide un `WHERE`.
    - Que te ayude a leer un mensaje de error de MySQL.
    - Que te proponga casos difíciles para tus pruebas: qué pasa si dos personas hacen lo mismo a la vez, o si la segunda escritura falla.
    - Que te explique qué SQL hay debajo de una línea de un ORM.
- **Lo que debes verificar siempre**:
    - **Ejecuta** todo lo que te dé, contra tu base de datos, y pásale tus pruebas.
    - Busca en su código **variables dentro del SQL**. Un asistente escribe con frecuencia consultas con el dato pegado, sobre todo en los `LIKE`, en los `ORDER BY` y en los `LIMIT`. Lanza contra ellas el ataque del apartado 4.
    - Mira **con qué usuario conecta** y dónde ha puesto la contraseña. Es habitual que proponga `root` y que escriba la contraseña en el propio código.
    - Mira las opciones de la conexión. Si falta `ATTR_EMULATE_PREPARES`, su código se ha pensado para otra configuración: lo que ahí funciona, como repetir un marcador, con la tuya da el error 3 del apartado 11.
    - Vigila que no cambie de herramienta: `mysqli` en lugar de PDO, o un ORM que pide Composer. Y que no te resuelva una regla con un `ON DELETE CASCADE` que nadie ha pedido.
    - Lo que afirme sobre un gestor o sobre un número de error, contrástalo ejecutándolo o con el manual (apartado 14).
- **Lo que se te pedirá defender**: la actividad evaluativa se defiende. Tendrás que explicar cuatro cosas.
    - Una consulta preparada de tu código, y qué pasaría si el dato fuera pegado.
    - Con qué usuario entra tu aplicación, qué puede hacer y dónde está su contraseña.
    - Qué restricción de tus tablas para un dato imposible, rompiéndola en directo.
    - Qué cambios de tu aplicación van en una transacción, y qué pasaría sin ella.

    Si las consultas las escribió un asistente y no sabes decir dónde viaja el dato, la defensa lo descubre en la primera pregunta.

<div style="page-break-before: always;"></div>

## Apartado 13. Actividad evaluativa final

**Contexto — el obrador.** El *Obrador Farinetas* (negocio ficticio de aula) hace pan y bollería y los reparte cada mañana a tiendas y bares de los pueblos de alrededor. Los pedidos llegan por teléfono a la oficina, que los apunta en una hoja de cálculo. Quieren una web que trabaje sobre una base de datos. Es la primera fase de la **aplicación ancla** del módulo: sobre esta misma base de datos seguirás trabajando en las unidades que vienen.

Un pedido es de un cliente, para una fecha, y lleva una o varias **líneas**: un producto, una cantidad y el precio al que se vendió. Está siempre en uno de cuatro estados, y solo cambia por estos caminos:

| Acción | De qué estado a cuál | Quién |
|---|---|---|
| Preparar | `pendiente` → `preparado` | El perfil `obrador` |
| Entregar | `preparado` → `entregado` | El perfil `reparto` |
| Anular | `pendiente` o `preparado` → `anulado` | El perfil `oficina` |

Tres normas más de la casa.

- Un pedido **entregado o anulado no se modifica**: ni su estado ni sus líneas.
- Los pedidos los da de alta la oficina, y nacen `pendiente`. El precio de cada línea es el que tenga el producto ese día, y se guarda en la línea: si mañana sube el pan, los pedidos de ayer no cambian.
- Solo se puede **borrar** un pedido anulado, y lo borra la oficina. Los demás se conservan.

**Los datos** son ficticios y se te dan hechos, en `ud6/datos/crear-bd.sql` de la plantilla: la base de datos `obrador`, con seis tablas (`usuarios`, `rutas`, `clientes`, `productos`, `pedidos` y `lineas_pedido`), veinte clientes, doce productos y doce meses de pedidos: 329 pedidos con 949 líneas. **No cambies ese fichero**: quien corrige carga el suyo. Las cinco cuentas de aula, con sus contraseñas, están en el README. No hay registro de usuarios. Trabaja siempre con alias.

**Instrucciones.** 10 ejercicios, 1 punto cada uno. Construyes **una sola aplicación**, con la arquitectura de la UD5 y el acceso a datos de esta unidad, y cada ejercicio le añade una parte o la pone a prueba. Se responde **con código que se ejecuta** (los ficheros que no pasen `php -l` no puntúan) y, donde se pida, razonando la decisión. La plantilla trae el núcleo del MVC, con el espacio de nombres `Obrador`, y una aplicación mínima que pinta la portada. No trae conexión, ni modelo, ni consultas. Puedes traer y adaptar lo que has escrito en la unidad.

Cuatro condiciones valen para toda la actividad, y quien corrige las comprueba antes de mirar nada más.

- **Se reproduce.** En un clon limpio de tu repositorio, siguiendo tu README, la aplicación arranca con la base de datos de `crear-bd.sql` recién cargada.
- **No entra como `root`.** La aplicación usa el usuario `obrador`, con los permisos del fichero de ejemplo.
- **Ninguna contraseña de la base de datos está en el repositorio**, ni en su historial.
- **Todo dato que venga de fuera llega a la base de datos por un marcador.**

Las evidencias van en `ud6/evidencias/`, un fichero por ejercicio (`ae2.md`… `ae10.md`): salidas del terminal, bloques de la pestaña Red y líneas del código fuente, copiados como texto, y capturas donde ayuden.

- **AE1** `[RA6.a]` En `DECISIONES.md`: (a) qué tecnología de acceso a datos usas y por qué, comparada con otras dos, con este caso delante: quién va a programar, cuántas tablas hay y qué más va a leer esta base de datos; (b) qué tendrías que cambiar, fichero a fichero, si el obrador pasara a otro gestor, y qué parte de tu código dejaría de funcionar sin dar error.
- **AE2** `[RA6.b]` La conexión: una sola por petición, abierta en un único sitio y entregada a quien la necesita; con los errores como excepciones y las consultas preparadas en el servidor; con el DSN y el usuario en la configuración y la contraseña en un fichero local que no se sube. Evidencias: la búsqueda que demuestra que la conexión se abre en un solo sitio; `git status --short -uall` con tus ficheros locales creados; lo que ve un visitante cuando la contraseña es incorrecta, con la depuración apagada y encendida; y lo que contesta MySQL cuando tu aplicación intenta borrar una tabla.
- **AE3** `[RA6.c]` El catálogo: la lista de productos, con un filtro por categoría, leído contra una lista cerrada, y una búsqueda por nombre. Las dos cosas, juntas o por separado, con consultas preparadas. Evidencias: cuántos productos salen sin filtro, con cada categoría, con una búsqueda y con las dos cosas a la vez; y lo que contesta la búsqueda a un texto con una comilla.
- **AE4** `[RA6.c, RA6.e]` La ficha de un pedido: su cliente, su pueblo, su fecha, su estado, sus líneas con el nombre de cada producto, y su total. Detrás, un almacén que devuelve objetos de tu modelo, no filas. Lo que no existe contesta `404`. Evidencias: la ficha de un pedido de tres líneas o más, con la cuenta de su total a la vista; el tipo con el que llega a PHP cada columna de una línea; y el código de estado de un pedido que no existe y de una dirección con letras en lugar del número.
- **AE5** `[RA6.d, RA6.e]` El listado de pedidos, del más reciente al más antiguo, con un filtro por estado y **paginado en la base de datos**: una consulta que cuenta y otra que trae solo la página, del tamaño que diga la configuración. Todo lo que se pinta, escapado. Evidencias: el total y el número de páginas sin filtro y con cada estado; la suma de las páginas de un estado; lo que contesta a una página que no existe; y cómo llega al navegador el nombre de un cliente al que le has puesto marcas de HTML desde Workbench.
- **AE6** `[RA6.e]` Un resumen para la oficina, solo para su perfil: por pueblo, cuántos pedidos entregados y qué importe suman, ordenado de más a menos, con una fila de total. Los cálculos los hace la base de datos. Evidencias: la tabla, y una comprobación hecha por otro camino de que la fila de total es la suma de las demás.
- **AE7** `[RA6.f]` El alta de un pedido, para la oficina: un cliente, una fecha y entre una y tres líneas. Con validación en el servidor, cada error junto a su campo, lo enviado repoblado y redirección a la ficha nueva. El pedido y sus líneas se guardan **juntos o no se guardan**. Evidencias: un alta correcta, con su `Location` y sus filas en la base de datos; tres envíos que no deben entrar, uno de ellos saltándose el formulario, con quién para cada uno; y un alta cuya segunda línea falla, con la demostración de que no queda nada del pedido.
- **AE8** `[RA6.f]` Los tres cambios de estado, por `POST`, con token y con el perfil que le toca a cada uno, declarado en la tabla de rutas. La ficha ofrece a cada perfil solo lo que puede hacer con ese pedido. Un pedido entregado o anulado no cambia, aunque alguien envíe la petición a mano. Evidencias: el recorrido completo de un pedido, de `pendiente` a `entregado`, con los tres perfiles; la matriz de qué botón ve cada perfil en un pedido de cada estado; y tres peticiones que no deben pasar, con lo que contesta cada una y cuántas filas han cambiado.
- **AE9** `[RA6.f]` El borrado de un pedido anulado, con sus líneas, en una transacción. Evidencias: lo que contesta MySQL, en Workbench, si se intenta borrar el pedido sin borrar antes sus líneas; lo que ve la oficina si intenta borrar un pedido que no está anulado; un borrado correcto, con los recuentos de antes y de después; un borrado al que le haces fallar el segundo paso, con la demostración de que no se ha borrado nada; y lo que contesta un `GET` a la dirección de borrado.
- **AE10** `[RA6.g]` Probar y documentar. `pruebas/probar-bd.php`, que se ejecuta desde el terminal, con al menos diez comprobaciones de tus almacenes contra la base de datos, tres de ellas de cosas que no deben poder hacerse, y que no deje rastro: los recuentos de antes y de después, iguales. En `ae10.md`, un intento de inyección contra tu búsqueda y otro contra tu filtro, con lo que contestan. Y el `README.md` de `ud6/`, con la puesta en marcha paso a paso, las tablas y lo que hace cada perfil, **probado en un clon limpio**.

**Entrega.** En tu repositorio del aula de código, con commits que cuenten el trabajo y tu `DECISIONES.md` con sus dos apartados, hasta el **domingo 14 de febrero de 2027 a las 23:59**. La defensa es el **jueves 18 de febrero**, en clase: sin defensa, la actividad no puntúa. En ella explicarás lo que anuncia el apartado 12, con tu código delante. La rúbrica está en Classroom.

<div style="page-break-before: always;"></div>

## Apartado 14. Para ampliar

- [La clase PDO (Manual de PHP, en español)](https://www.php.net/manual/es/class.pdo.php) — todos sus métodos: `prepare()`, `query()`, `lastInsertId()`, `beginTransaction()` y los demás.
- [Consultas preparadas (Manual de PHP, en español)](https://www.php.net/manual/es/pdo.prepared-statements.php) — por qué separan la pregunta del dato, con ejemplos de marcadores con nombre.
- [Transacciones (Manual de PHP, en español)](https://www.php.net/manual/es/pdo.transactions.php) — `beginTransaction()`, `commit()` y `rollBack()`, y qué pasa con una transacción que nadie confirma.
- [El controlador de MySQL para PDO (Manual de PHP, en español)](https://www.php.net/manual/es/ref.pdo-mysql.php) — lo que es propio de MySQL: sus constantes y sus particularidades.
- [SQL Injection Prevention Cheat Sheet (OWASP, en inglés)](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — las defensas contra la inyección, por orden: las consultas con parámetros primero, y el mínimo privilegio como refuerzo. Es la referencia del sector.
