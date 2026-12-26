# UD7. Servicios web REST: diseño, consumo, prueba y documentación de la API

**Módulo 0613 — Desarrollo Web en Entorno Servidor · 2.º DAW · 20 horas · 2.ª evaluación**

**Vinculación con el resultado de aprendizaje.** Esta unidad trabaja completo el **RA7** (RD 686/2010 en la redacción dada por el RD 405/2023): *"Desarrolla servicios web reutilizables y accesibles mediante protocolos web, verificando su funcionamiento"*. El verbo es **desarrolla**, y lo que desarrollas ya no es una web para personas. Un **servicio web** es un programa que contesta datos a otros programas. **Reutilizable** quiere decir que lo puede usar cualquiera que conozca sus reglas: una página, una aplicación de móvil u otro servidor. **Accesible mediante protocolos web** quiere decir que se le habla con HTTP, el mismo protocolo que llevas usando todo el curso. Y **verificando su funcionamiento** quiere decir que no vale con que arranque: hay que demostrar que contesta lo que debe.

| CE | Qué exige (resumen) | Apartado donde se trabaja |
|---|---|---|
| RA7.a | Reconocer las características propias y el ámbito de aplicación de los servicios web | Apartado 1 |
| RA7.b | Reconocer las ventajas de utilizar servicios web para dar acceso a funcionalidades de la lógica de negocio de una aplicación | Apartado 1 |
| RA7.c | Identificar las tecnologías y los protocolos implicados en el consumo de servicios web | Apartados 2 y 8 |
| RA7.d | Utilizar los estándares y arquitecturas más difundidos en el desarrollo de servicios web | Apartado 2, y aplicado en el 4, el 5 y el 6 |
| RA7.e | Programar un servicio web | Apartados 3, 4, 5 y 6 |
| RA7.f | Verificar el funcionamiento del servicio web | Apartado 7 |
| RA7.g | Consumir el servicio web | Apartado 8 |
| RA7.h | Documentar un servicio web | Apartado 9 |

**Al terminar esta unidad sabrás:** explicar qué es un servicio web, para qué sirve y cuándo no compensa; leer una petición y una respuesta HTTP parte a parte, y diseñar el **contrato** de un servicio con sus direcciones, sus métodos y sus códigos de estado; **programar** una API con Node.js y Express que lee y escribe en la base de datos del club, con consultas preparadas; ordenar lo que pasa antes y después de cada ruta con **middlewares**; **verificar** el servicio a mano y con pruebas que se repiten solas; **consumirlo** desde una página, desde un guion y desde otra aplicación; y **documentarlo** con OpenAPI.

## Entorno de trabajo de la unidad

**Qué sigue igual.** Visual Studio Code, Chrome con sus herramientas (`F12`), el terminal, que en Windows es Git Bash, y la raíz de tu repositorio abierta en VS Code. MySQL sigue instalado y en marcha, con la base de datos `club` y su usuario `club`, como los dejaste en la UD6. PHP Server sigue en el **puerto 3000**, con tu web del club.

**Qué cambia.** El lenguaje. En esta unidad programas en **JavaScript**, y no en el navegador: lo ejecuta **Node.js**, el programa que la UD1 presentó como «JavaScript fuera del navegador». Lo instalas tú. Y cambia una costumbre: las órdenes de esta unidad se escriben **desde la carpeta `ud7/`**, no desde la raíz del repositorio. Son cinco pasos, se hacen una vez y cada uno termina con una comprobación. No pases al siguiente hasta que salga.

**Antes de empezar,** lee la guía [JavaScript para el servidor, desde cero](../recursos/javascript-servidor-desde-cero.md) si no has visto `import`, `async`/`await` o `fetch` en Entorno Cliente. Trae, con ejemplos que se ejecutan, el JavaScript que esta unidad usa. Aquí cada pieza se explica en dos o tres líneas la primera vez que aparece, con un enlace a su apartado de la guía.

**Cuatro palabras antes de empezar.**

- **Node.js** (o Node, a secas) es el programa que ejecuta JavaScript en tu equipo, sin navegador. Se usa como `php`: `node fichero.mjs` ejecuta ese fichero.
- **npm** es el gestor de paquetes de Node. Se instala con él. Un **paquete** es código que ha escrito otra gente y que tu programa usa. npm lo descarga de internet y lo deja en tu proyecto.
- Una **dependencia** es un paquete que tu proyecto necesita para funcionar. Esta unidad tiene tres: `express`, que sabe atender peticiones HTTP; `mysql2`, que sabe hablar con MySQL; y `swagger-ui-express`, que no hace falta hasta el apartado 9.
- Una **variable de entorno** es un dato que el programa recibe desde fuera, al arrancar, en vez de llevarlo escrito en su código. Ahí irán el puerto y la contraseña de la base de datos.

### Paso 1. Instala Node.js

Abre en el navegador la web oficial de Node.js (el enlace está en el apartado 13) y entra en su página de descargas. Tres cosas que tienes que saber antes de pulsar nada:

- **La versión.** La página ofrece varias. Elige la que lleva la marca **LTS**. Son las siglas de «soporte a largo plazo»: es la versión estable, la que se usa para trabajar. Las demás son de pruebas.
- **El instalador.** En Windows, descarga el **instalador de Windows**, un fichero que termina en `.msi`. Ábrelo y avanza con «Next» dejando marcado lo que venga. Si una pantalla te ofrece instalar además herramientas para compilar módulos, déjala sin marcar: no hacen falta.
- **El permiso de administrador.** El instalador pide la contraseña de administrador del equipo. En el aula te la da el docente.

En **macOS y Linux**, la misma página ofrece el instalador de tu sistema o la orden para su gestor de paquetes. Elige también la versión LTS. La comprobación es la misma.

Cuando termine, **cierra todas las ventanas de VS Code y de Git Bash** y vuelve a abrirlas. Un terminal que ya estaba abierto no se entera de que hay un programa nuevo.

**Tiene que salir**, en un Git Bash recién abierto:

```
$ node -e "console.log(typeof fetch, typeof process.loadEnvFile)"
function function
```

`node -e` ejecuta el código que va entre comillas, sin necesidad de un fichero, como `php -r`. Ese código pregunta por dos piezas que solo tienen las versiones actuales de Node. Si las dos contestan `function`, tu Node vale para la unidad. Comprueba también que `npm -v` escribe un número de versión.

**Si no sale:**

| Qué ves | Qué es | Qué hacer |
|---|---|---|
| `node: command not found` | El terminal es anterior a la instalación, o la instalación no terminó | Cierra todos los terminales y VS Code, y abre uno nuevo. Si sigue igual, repite la instalación |
| Alguna de las dos palabras es `undefined` | Hay un Node antiguo en el equipo | Instala la versión LTS encima |
| `npm` da un error que habla de «ejecución de scripts» | Lo has escrito en PowerShell, que bloquea esa orden | Usa Git Bash, que es el terminal del módulo |

### Paso 2. Copia los ficheros del entorno

En el repositorio de recursos (enlace en Classroom), la carpeta `ud7/entorno/` trae cinco ficheros. Crea una carpeta `ud7/` en la raíz de tu repositorio y cópialos dentro. Dos de ellos empiezan por punto. Si el Explorador de archivos no te los enseña, cópialos desde VS Code o desde el terminal.

Desde ahora, el terminal trabaja dentro de esa carpeta. Entra con `cd ud7`.

**Tiene que salir:**

```
$ ls -A
.env.ejemplo
.gitignore
comprobar-entorno.mjs
package-lock.json
package.json
```

`ls -A` lista la carpeta con los ficheros que empiezan por punto, que `ls` a secas esconde. Esto es cada uno:

| Fichero | Qué es |
|---|---|
| `package.json` | El carné del proyecto. Dice cómo se llama, qué dependencias tiene y qué órdenes cortas ofrece. Lo lee npm |
| `package-lock.json` | La lista exacta de lo que npm va a descargar. Se sube al repositorio y no se toca a mano |
| `.env.ejemplo` | El modelo de tu configuración local. En el paso 4 lo copias y rellenas la copia |
| `.gitignore` | Le dice a Git qué no se sube de esta carpeta: `node_modules/` y `.env` |
| `comprobar-entorno.mjs` | Dice si tu equipo está preparado, y qué paso falta |

### Paso 3. Instala las dependencias

Desde `ud7/`:

```
$ npm install
added 77 packages
```

Tu línea sigue con más datos, que cambian de un equipo a otro: cuántos paquetes ha revisado y cuánto ha tardado. `npm install` lee el `package.json`, descarga de internet los tres paquetes que nombra y los deja en una carpeta nueva, `node_modules/`. El número de paquetes es mayor que tres porque cada paquete trae los suyos: tus dependencias tienen dependencias. El número exacto puede cambiar con el tiempo. npm escribe además alguna línea sobre financiación y sobre avisos de seguridad: no hay que hacer nada con ellas.

`node_modules/` **no se sube nunca al repositorio.** Pesa mucho y se puede volver a crear con esta misma orden. Lo que sí se sube son los dos `package`, que dicen cómo crearla. Por eso el `.gitignore` la nombra.

**Si no sale**, mira en qué carpeta estás. Si npm contesta que no encuentra el `package.json`, el terminal no está en `ud7/`.

### Paso 4. Tu configuración local

Copia `.env.ejemplo` con el nombre `.env`. Es lo mismo que hiciste con `config.local.php` en la UD6: lo que cambia en tu equipo y no se sube. El ejemplo es este:

```
# .env.ejemplo — copia este fichero como .env y rellena lo que cambia en TU equipo. El .env no se sube: lo dice el .gitignore de esta carpeta.
PUERTO=3001
BD_HOST=127.0.0.1
BD_PUERTO=3306
BD_NOMBRE=club
BD_USUARIO=club
BD_CLAVE=ESCRIBE-AQUI-TU-CONTRASEÑA
API_TOKEN=ESCRIBE-AQUI-UN-TOKEN-INVENTADO
```

Cada línea es una variable de entorno: su nombre, un signo igual y su valor, sin espacios alrededor del igual y sin comillas. Las líneas que empiezan por `#` son comentarios. Rellena dos en tu `.env`:

- `BD_CLAVE`: la contraseña del usuario `club` de MySQL. Es la que elegiste en la UD6 y tienes escrita en `ud6/config/config.local.php`. No es la de `root`.
- `API_TOKEN`: invéntatelo. Un **token** es una contraseña que un programa le enseña a otro. Lo usarás desde el apartado 5. Sirve cualquier texto largo sin espacios.

Las demás líneas valen como están si tu MySQL está en este equipo y en su puerto de siempre.

Edita el `.env` **con VS Code, no con el Bloc de notas**. El Bloc de notas puede guardar el fichero con una marca invisible al principio, y entonces la primera variable no se lee.

**Tiene que salir**, con el `.env` todavía sin rellenar:

```
$ node comprobar-entorno.mjs
  bien   Node está al día
  bien   estás en la carpeta del proyecto
  bien   las dependencias están instaladas (express y mysql2)
  FALTA  al .env le falta rellenar: BD_CLAVE, API_TOKEN

Vuelve al paso 4.
```

Es el aviso que buscabas: el fichero existe y el guion sabe qué le falta. Rellénalo. Después comprueba, **desde la raíz del repositorio**, qué ve Git:

```
$ git status --short -uall
?? ud7/.env.ejemplo
?? ud7/.gitignore
?? ud7/comprobar-entorno.mjs
?? ud7/package-lock.json
?? ud7/package.json
```

Están los cinco ficheros del paso 2. **No están** ni `ud7/.env` ni nada de `ud7/node_modules/`. En tu repositorio puede haber más líneas: lo que importa es que esos dos no aparezcan.

### Paso 5. La comprobación final

Otra vez desde `ud7/`:

```
$ node comprobar-entorno.mjs
  bien   Node está al día
  bien   estás en la carpeta del proyecto
  bien   las dependencias están instaladas (express y mysql2)
  bien   .env existe y está relleno
  bien   Node entra en MySQL
  bien   como club@localhost
  bien   8 usuarios y 12 salidas
  bien   las eñes y las tildes han llegado enteras: Cañón de Añisclo
  bien   el puerto 3001 está libre

Entorno preparado.
```

`comprobar-entorno.mjs` repasa los pasos en orden, sin cambiar nada: Node (paso 1), la carpeta (paso 2), las dependencias (paso 3), el `.env` (paso 4) y la base de datos de la UD6. La última línea dice que el puerto 3001, el de tu API, está libre. El guion no está impreso aquí porque usa lo que aprendes en los apartados 3 y 4: ábrelo cuando los termines.

**Si no sale**, el guion se para en lo primero que falta y dice a qué paso volver. Así se ve cuando la contraseña del `.env` no es la del usuario `club`:

```
$ node comprobar-entorno.mjs
  bien   Node está al día
  bien   estás en la carpeta del proyecto
  bien   las dependencias están instaladas (express y mysql2)
  bien   .env existe y está relleno
  FALTA  Node no ha podido entrar en MySQL: ER_ACCESS_DENIED_ERROR Access denied for user 'club'@'localhost' (using password: YES)

El servidor contesta, pero no acepta ese usuario con esa contraseña. BD_CLAVE tiene que ser la del usuario club, la de tu ud6/config/config.local.php.
```

El mensaje en inglés es el de MySQL, el mismo `Access denied` que leíste en la UD6. Delante lleva el nombre que le da Node a ese error.

Guarda esta orden. Cuando algo no responda, empieza por ella.

### Para toda la unidad

**Desde dónde se escriben las órdenes.** Desde `ud7/`. `npm` y `node` buscan sus ficheros en la carpeta donde estás. Si lanzas una orden de la unidad desde la raíz del repositorio, lo normal es que conteste que no encuentra algo.

**Dos terminales.** Tu API es un programa que se queda en marcha, esperando peticiones. Mientras espera, ese terminal está ocupado. Necesitas otro para hacerle peticiones. En VS Code, el botón `+` del panel del terminal abre el segundo.

**Dos puertos.** PHP Server sigue sirviendo tu web del club en el 3000. Tu API escucha en el 3001. Pueden estar las dos en marcha a la vez, y más de una vez te hará falta.

**Tu punto de partida.** El caso hilo sigue siendo el **Club de Montaña Os Ibones** (ficticio), con la base de datos `club` de la UD6: tres tablas, doce salidas y ocho cuentas. Antes de empezar, cárgala de nuevo con `ud6/datos/crear-bd.sql`, como `root`, para que tus cifras coincidan con las de estos apuntes.

**Si trabajas también en casa.** Son los mismos cinco pasos, enteros: ni Node, ni `node_modules/`, ni el `.env` viajan con el repositorio. En macOS y en Linux solo cambia el instalador del paso 1. Y tu MySQL de casa tiene que tener la base `club` y su usuario, con los pasos de la UD6.

**Tres fronteras de alcance.**

- **JavaScript** no se enseña aquí desde cero: para eso está [la guía](../recursos/javascript-servidor-desde-cero.md). La unidad explica lo justo para leer cada código, y enlaza con ella. El JavaScript del navegador es materia del módulo de cliente.
- **No hay más paquetes** que los tres del entorno. Lo que en otros sitios verás hecho con un paquete, aquí se hace con lo que Node ya trae.
- **Las tablas no cambian.** La base de datos es la de la UD6, y el SQL de cada ruta ya lo conoces.

**Ejercicios del entorno.**

- **E1.** Monta el entorno en tu equipo, paso a paso. Entrega la salida de `node comprobar-entorno.mjs`, la de `git status --short -uall` y una nota con dos datos: cuántos minutos te ha llevado el paso 1 y qué pantallas del instalador de Node no coincidían con lo que dice este entorno.
- **E2.** Provoca tres fallos, uno cada vez, y deshaz cada uno antes de pasar al siguiente: (a) cambia una letra de `BD_CLAVE` en tu `.env`; (b) cambia el nombre de la carpeta `node_modules` por `node_modules_no`; (c) ejecuta la comprobación desde la raíz del repositorio, con `node ud7/comprobar-entorno.mjs`. Entrega, de cada fallo, la línea que empieza por `FALTA` y el paso al que te manda.

<div style="page-break-before: always;"></div>

## Apartado 1. La misma base de datos, otro que pregunta: qué es un servicio web y cuándo compensa

Tu web del club funciona. Una persona abre el calendario y lo lee. Ahora llega la junta con tres encargos. Quieren una aplicación de móvil para apuntarse desde el monte. Quieren que la web del ayuntamiento enseñe las próximas salidas en su agenda. Y la tesorera quiere una hoja de cálculo que se actualice sola con los inscritos de cada salida.

Ninguno de los tres es una persona leyendo una página. Son **programas** que necesitan los datos del club. Y tu web, a un programa, le da esto: una página entera, con su menú, su hoja de estilos y sus tarjetas. Para sacar de ahí la fecha de una salida habría que buscarla entre las etiquetas, y dejaría de funcionar el día que cambiaras el diseño.

**Un servicio web es una aplicación de servidor que contesta datos, no páginas, para que los use otro programa.** Al programa que pregunta se le llama **cliente** o **consumidor**. Al conjunto de preguntas que el servicio sabe contestar se le llama **API**, las siglas en inglés de «interfaz de programación de aplicaciones»: la ventanilla por la que otros programas piden cosas.

**Ejemplo trabajado: la misma salida, dos veces.** Esto contesta la API que vas a construir en esta unidad cuando un programa le pide la salida 3:

```
$ curl -s http://127.0.0.1:3001/api/salidas/3
{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

`curl -s` hace la petición y escribe solo el cuerpo de la respuesta. Lo que vuelve es una línea de texto con seis datos, cada uno con su nombre. Ese formato es **JSON**, y lo lees con calma en el apartado 2. Fíjate en lo que no hay: ni etiquetas, ni estilos, ni menú. Ahora abre tu web de la UD6 en `http://localhost:3000/salidas/3` y mira su código fuente. Los mismos seis datos están ahí, repartidos entre el HTML. Las dos respuestas salen de **la misma fila de la misma tabla**. La web la prepara para unos ojos; el servicio, para un programa.

**Las características propias de un servicio web** son cuatro, y las vas a ver todas en la unidad:

- **Lo consume un programa.** Por eso contesta datos con una forma fija, que otro programa puede leer sin adivinar.
- **Se le habla con un protocolo web.** Aquí, con HTTP: peticiones y respuestas, como en todo el curso. Por eso funciona a través de internet y lo entiende cualquier lenguaje.
- **Tiene un contrato.** Qué se le puede pedir, cómo y qué contesta está escrito y no cambia de un día para otro. Quien lo consume se fía de ese contrato.
- **No depende de quién lo consume.** No sabe si le pregunta un móvil, una página o un guion. A todos les contesta igual.

**Su ámbito de aplicación**, es decir, dónde se usan: las aplicaciones de móvil, que casi siempre son una pantalla que habla con un servicio; las páginas que cargan datos sin recargarse, como hiciste con `fetch` en la UD4; la comunicación entre sistemas de una misma empresa, como la web de ventas y el programa del almacén; y los servicios que una empresa ofrece a otras. De estos últimos usas varios cada día sin verlos: el mapa incrustado en una web, el pago con tarjeta en una tienda, el tiempo que enseña una aplicación. Detrás hay empresas que han publicado un servicio web, con su documentación, sus claves de acceso y, muchas veces, su precio por petición. En la UD8 consumirás alguno.

**Las ventajas**, con el club delante. La junta podría haber pedido otra cosa: «dadle a cada uno la contraseña de la base de datos, y que lea lo que quiera». Compara:

| | Cada consumidor entra en la base de datos | Todos pasan por el servicio |
|---|---|---|
| La regla de la última plaza (`inscritos < plazas`) | La tiene que programar cada uno, y basta que uno se la salte | Está escrita una vez, en el servicio |
| El lenguaje del consumidor | Necesita un controlador de MySQL y saber SQL | Le basta con saber hacer una petición HTTP |
| Cambias una tabla | Se rompen todos | Cambias el servicio por dentro y nadie lo nota |
| La contraseña de la base de datos | La tienen tres equipos distintos | Solo la tiene el servicio |
| Quién puede hacer qué | Lo que permita el usuario de MySQL | Lo decide el servicio, petición a petición |

La primera fila es la que nombra el criterio de evaluación: un servicio web da acceso a **funcionalidades de la lógica de negocio**. No expone tablas: expone lo que el club sabe hacer. Apuntar a alguien a una salida, con todas sus reglas, es una petición.

**Una base de datos, dos consumidores.** Tu web de PHP no desaparece. Sigue leyendo y escribiendo en `club`. La API hará lo mismo, sobre las mismas tablas. Lo que una escriba, lo verá la otra. Lo comprobarás en el apartado 6: te apuntas por la API y la web lo pinta.

**El error típico** es pensar que un servicio web es «otra web». No tiene páginas, ni formularios, ni sesión de navegador. Y la tentación contraria: montar un servicio para todo. Si la aplicación la usa un solo programa, que además es tuyo y vive en el mismo servidor, un servicio en medio solo añade un sitio más donde algo puede fallar. Compensa cuando hay **más de un consumidor**, cuando el consumidor **no es tuyo** o cuando está **en otra máquina**.

**Cómo se comprueba** que algo es un servicio web y no una página: pídelo con `curl` y mira si lo que vuelve lo podría leer un programa sin buscar entre etiquetas.

**Ejercicios del apartado 1.**

- **E3.** Abre tu web de la UD6 en `/salidas/3` y copia de su código fuente las líneas donde aparecen el nombre, la fecha y las plazas. Ponlas junto a la respuesta JSON de este apartado. Escribe dos cosas que tendría que hacer un programa para sacar la fecha de tu página y que no necesita con el JSON.
- **E4.** Para cada caso, di si montarías un servicio web y por qué, con las tres condiciones del final del apartado: (a) el panel de la junta para ver los inscritos, que es una página más de tu web; (b) la agenda del ayuntamiento, que quiere enseñar las próximas salidas del club; (c) un guion que tú mismo lanzas cada lunes en el servidor para hacer una copia de la tabla de salidas; (d) la aplicación de móvil para apuntarse.

<div style="page-break-before: always;"></div>

## Apartado 2. El contrato: recursos, métodos, códigos de estado y JSON

Antes de programar un servicio se decide **qué se le puede pedir y qué contesta**. Eso es su contrato. No se inventa desde cero: hay una forma de hacerlo que usa casi todo el mundo y que aprovecha lo que HTTP ya trae. Este apartado no tiene código. Tiene las piezas con las que vas a escribir el resto.

### 2.1 Una petición y una respuesta, enteras

Las **tecnologías y los protocolos** que hacen falta para consumir un servicio web son tres, y ya los conoces: **HTTP** para pedir y contestar, las **direcciones** (URL) para decir qué se pide, y **JSON** para escribir los datos. Míralos juntos. `curl -v` enseña la conversación completa:

```
$ curl -s -v http://127.0.0.1:3001/api/salidas/3
> GET /api/salidas/3 HTTP/1.1
> Host: 127.0.0.1:3001
> Accept: */*
> 
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
< 
{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

Hemos quitado las líneas que cambian de un equipo a otro, como la fecha. Las que empiezan por `>` son lo que `curl` **envía**. Las que empiezan por `<`, lo que el servicio **contesta**. La última es el cuerpo.

- `GET /api/salidas/3 HTTP/1.1` es la **línea de petición**. Tiene el **método** (`GET`), la **ruta** (`/api/salidas/3`) y la versión del protocolo.
- `Host` y `Accept` son **cabeceras** de la petición: datos sobre la petición. `Accept: */*` dice «acepto la respuesta en cualquier formato».
- `HTTP/1.1 200 OK` es la **línea de estado**. El número, `200`, es el **código de estado**: dice cómo ha ido. Lo de detrás es su nombre.
- `Content-Type: application/json; charset=utf-8` es una cabecera de la respuesta. Dice en qué formato viene el cuerpo. Sin ella, quien recibe no sabría si es JSON, HTML o una imagen.
- La línea en blanco separa las cabeceras del cuerpo.

Todo lo que diseñes en un servicio web se dice con esas cuatro cosas: **método, ruta, código de estado y cuerpo**.

### 2.2 El recurso y su dirección

Un **recurso** es cada cosa del negocio sobre la que el servicio deja preguntar: una salida, una inscripción. Cada recurso tiene **una dirección que lo nombra**.

| Dirección | Qué nombra |
|---|---|
| `/api/salidas` | La colección: todas las salidas |
| `/api/salidas/3` | Una salida, la de identificador 3 |
| `/api/salidas/3/inscripciones` | Las inscripciones de esa salida |
| `/api/salidas?dificultad=alta` | La misma colección, filtrada |

Las direcciones son **nombres, en plural**. Lo que va detrás de la interrogación no nombra otro recurso: afina la pregunta sobre el mismo. El `/api` de delante es una costumbre, para separar las direcciones del servicio de las de una web que viva en el mismo servidor.

**El error típico** es poner el verbo en la dirección: `/api/borrarSalida/3`, `/api/salidas/nueva`. La dirección dice **qué**. Lo que se hace con ello lo dice el método.

### 2.3 Los métodos: qué se quiere hacer

En la UD1 leíste que el repertorio completo de métodos llegaría con los servicios. Aquí está:

| Método | Qué pide | ¿Cambia datos? | Si se repite… |
|---|---|---|---|
| `GET` | Leer | No | Da lo mismo |
| `POST` | Crear algo nuevo dentro de una colección | Sí | Crea otro |
| `PUT` | Sustituir un recurso entero por el que se envía | Sí | Queda igual que la primera vez |
| `PATCH` | Cambiar una parte de un recurso | Sí | Depende del cambio |
| `DELETE` | Borrar | Sí | Queda igual que la primera vez: borrado |

Dos palabras que verás en cualquier documentación. Un método es **seguro** si no cambia nada: solo `GET`. Y es **idempotente** si hacerlo dos veces deja los datos igual que hacerlo una: `GET`, `PUT` y `DELETE` lo son; `POST`, no. Importa porque las redes fallan. Si un programa no recibe respuesta, ¿puede repetir la petición sin miedo? Con un `DELETE`, sí. Con un `POST`, puede acabar con dos salidas iguales.

**Ejemplo trabajado: crear y borrar.** Estas tres peticiones van contra la API terminada. Llevan una cabecera `Authorization` con un token, que explicamos en el apartado 5. La primera crea una salida:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}'
HTTP/1.1 201 Created
Location: /api/salidas/13
Content-Type: application/json; charset=utf-8

{"id":13,"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12,"inscritos":0}
```

`-X POST` elige el método. `-H` añade una cabecera, y `-d` pone el cuerpo. La cabecera `Content-Type` de la petición avisa de que ese cuerpo es JSON. La respuesta trae un `201 Created`, la salida tal como ha quedado guardada, con su `id`, y una cabecera `Location` con la dirección del recurso nuevo. Ahora se borra, dos veces seguidas:

```
$ curl -i -X DELETE http://127.0.0.1:3001/api/salidas/13 -H 'Authorization: Bearer un-token-inventado'
HTTP/1.1 204 No Content
```

```
$ curl -i -X DELETE http://127.0.0.1:3001/api/salidas/13 -H 'Authorization: Bearer un-token-inventado'
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

El primer `DELETE` contesta `204 No Content`: hecho, y no hay nada que enseñar. El segundo contesta `404`, porque esa salida ya no existe. Las respuestas son distintas, pero los datos han quedado igual tras la primera que tras la segunda: sin esa salida. Eso es ser idempotente. Se refiere a los datos, no a lo que se contesta.

**El error típico** es usar `GET` para todo porque se puede escribir en la barra del navegador. Un `GET` que borra lo dispara cualquier programa que siga enlaces, como viste en la UD6 con el enlace que borraba.

### 2.4 Los códigos de estado: cómo ha ido

El código de estado es lo primero que mira un programa. Con él decide qué hacer, antes de leer el cuerpo. La primera cifra dice la familia: los `2xx` son «ha ido bien»; los `4xx`, «la petición tiene un problema, y es cosa de quien pide»; los `5xx`, «ha fallado el servidor». Estos diez son los de la unidad:

| Código | Nombre | Cuándo se contesta |
|---|---|---|
| `200` | OK | Se ha leído o se ha cambiado, y el cuerpo trae el resultado |
| `201` | Created | Se ha creado algo. `Location` dice dónde está |
| `204` | No Content | Hecho, y no hay cuerpo. Lo normal al borrar |
| `400` | Bad Request | La petición está mal hecha: un filtro que no existe, un JSON a medias |
| `401` | Unauthorized | Hay que identificarse y no se ha hecho |
| `403` | Forbidden | Se ha identificado, y no tiene permiso |
| `404` | Not Found | Ese recurso no existe |
| `409` | Conflict | La petición es correcta, pero choca con cómo están los datos: la salida está completa |
| `422` | Unprocessable Entity | El JSON está bien escrito, pero sus datos no valen: una fecha imposible |
| `500` | Internal Server Error | Ha fallado el servidor. No es culpa de quien pide |

Así se ve un `404`:

```
$ curl -i http://127.0.0.1:3001/api/salidas/99
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

El cuerpo también es JSON, con una clave `error` y una frase para personas. Un servicio contesta JSON siempre, también cuando va mal: quien lo consume es un programa y no sabe leer una página de error.

**El error típico** es contestar siempre `200` y poner el problema dentro del cuerpo: `200 OK` con `{"error": "no existe"}`. El programa que consume ve un `200`, da la petición por buena y sigue adelante con datos que no tiene. El código de estado y el cuerpo tienen que decir lo mismo.

### 2.5 JSON: los datos, escritos

**JSON** es un formato de texto para escribir datos. Nació de la forma en que JavaScript escribe sus objetos, y hoy lo lee cualquier lenguaje: en PHP, con `json_decode()`. Tiene seis clases de valor:

| Valor | Ejemplo |
|---|---|
| Texto, siempre entre comillas dobles | `"Peña Oroel"` |
| Número, sin comillas | `25` |
| Verdadero o falso | `true`, `false` |
| Nada | `null` |
| Lista, entre corchetes | `["baja", "media", "alta"]` |
| Objeto, entre llaves: parejas de clave y valor | `{"id": 2, "nombre": "Peña Oroel"}` |

Las claves van siempre entre comillas dobles. No hay comentarios ni coma detrás del último elemento. Y **no hay fechas**: una fecha viaja como un texto, y el contrato dice con qué forma. En esta API, `"2026-10-18"`: año, mes y día.

**El error típico** es mandar los números como texto: `"plazas": "20"`. Para JSON, `20` y `"20"` son valores distintos, y un servicio bien hecho rechaza el segundo.

### 2.6 El nombre de todo esto: REST

Diseñar un servicio así, con recursos que tienen dirección, los métodos de HTTP con su significado, los códigos de estado y una representación de los datos, tiene nombre: **REST**. No es un programa ni una norma con número. Es un **estilo de arquitectura**: una manera de organizar un servicio sobre lo que HTTP ya ofrece. Es, con mucha diferencia, la más extendida. A un servicio que la sigue se le llama «API REST».

REST añade una condición que cambia cómo trabajas: el servicio es **sin estado**. No recuerda a quién le ha contestado. Cada petición lleva todo lo necesario para atenderla, y eso incluye quién la hace. Por eso en esta unidad no hay sesiones, y por eso el token viaja en cada petición.

Hay otras maneras. **SOAP** es anterior: los mensajes van en XML, dentro de un sobre con reglas estrictas, y todavía lo usan bancos y administraciones. **GraphQL** es posterior: hay una sola dirección, y es el cliente quien escribe qué campos quiere. Las reconocerás si te las cruzas. En esta unidad se trabaja REST.

### 2.7 El contrato de la API del club

Con todo lo anterior, este es el contrato del servicio que vas a programar. Léelo fila a fila: cada una es una promesa.

| Método | Ruta | Qué hace | Token | Parámetros de consulta | Códigos |
|---|---|---|---|---|---|
| `GET` | `/api/salidas` | La lista de salidas, por fecha y de cinco en cinco | no | `dificultad`, `buscar`, `pagina` | 200, 400 |
| `POST` | `/api/salidas` | Crea una salida | sí | — | 201, 400, 401, 403, 422 |
| `GET` | `/api/salidas/{id}` | Una salida | no | — | 200, 404 |
| `PATCH` | `/api/salidas/{id}` | Cambia las plazas de una salida | sí | — | 200, 401, 403, 404, 409, 422 |
| `DELETE` | `/api/salidas/{id}` | Borra una salida que no tiene inscripciones | sí | — | 204, 401, 403, 404, 409 |
| `GET` | `/api/salidas/{id}/inscripciones` | Quién está apuntado a una salida | no | — | 200, 404 |
| `POST` | `/api/salidas/{id}/inscripciones` | Apunta a una persona a una salida | sí | — | 201, 401, 403, 404, 409, 422 |
| `DELETE` | `/api/salidas/{id}/inscripciones/{usuario}` | Da de baja a una persona de una salida | sí | — | 204, 401, 403, 404 |

Las tres primeras filas de lectura las programas en los apartados 3 y 4. Las que piden token, en el 5 y el 6.

**Cómo se comprueba** un contrato antes de programar nada: tapa la columna «Qué hace» y lee solo el método y la ruta. Si no adivinas qué hace cada fila, la dirección o el método están mal elegidos.

**Ejercicios del apartado 2.**

- **E5.** Estas seis direcciones son de la primera versión de la API de otro club. Reescribe cada una como método y ruta, con las reglas del 2.2 y el 2.3: (a) `GET /api/listarSocios`; (b) `GET /api/socio?id=7`; (c) `POST /api/socios/borrar/7`; (d) `GET /api/darDeAltaSocio?nombre=Ana`; (e) `POST /api/socios/7/cambiarTelefono`; (f) `GET /api/cuotasDelSocio/7`.
- **E6.** Di qué código de estado debe contestar la API del club en cada caso, y por qué ese y no el más parecido: (a) se pide la salida 500, que no existe; (b) se crea una salida con `"plazas": -3`; (c) se intenta apuntar a alguien a una salida completa; (d) se intenta borrar una salida sin enviar el token; (e) se envía un cuerpo que empieza por `{"nombre":` y se corta ahí; (f) la base de datos está parada.
- **E7.** Un programa hace `POST /api/salidas` y la red se corta antes de que llegue la respuesta. No sabe si la salida se creó. Explica qué puede pasar si repite la petición, y qué tendría que hacer antes de repetirla. Después contesta lo mismo para un `DELETE /api/salidas/13`.

<div style="page-break-before: always;"></div>

## Apartado 3. Tu programa es el servidor: el primer servicio con Express

Con PHP, quien escuchaba en el puerto era PHP Server, y por cada petición ejecutaba uno de tus ficheros. Con Node cambia el reparto: **tu programa es el servidor**. Arranca, abre un puerto y se queda en marcha, atendiendo todas las peticiones que lleguen hasta que lo pares.

Escribir eso con lo que Node trae de serie es largo. **Express** es el paquete que lo deja en unas líneas. Es un **framework**, como los que la UD1 puso en su lista, pero muy pequeño: te da las rutas y poco más.

### 3.1 El primer servidor

Crea `ud7/hola.mjs`. La extensión `.mjs` le dice a Node que el fichero es un **módulo** de JavaScript, la clase de fichero que puede usar `import`.

```js
// hola.mjs — el primer servidor: una sola ruta
import express from 'express';

const app = express();

app.get('/hola', (req, res) => {
  res.json({ mensaje: 'Hola desde el club' });
});

app.listen(3001, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}`);
    process.exit(1);
  }
  console.log('Escuchando en http://127.0.0.1:3001');
});
```

Es poco código y casi todo es nuevo. Por partes:

- `import express from 'express';` trae a este fichero lo que ofrece el paquete `express`. Es el `require` de PHP. Un nombre a secas entre comillas es un paquete de `node_modules/` ([guía, apartado 6](../recursos/javascript-servidor-desde-cero.md#modulos)).
- `const app = express();` crea la aplicación: el objeto al que le cuentas qué rutas hay. `const` declara una variable que no se reasigna ([guía, apartado 3](../recursos/javascript-servidor-desde-cero.md#variables)).
- `app.get('/hola', …)` declara una ruta: «cuando llegue un `GET` a `/hola`, ejecuta esta función». Es una fila de la tabla de rutas de la UD5, escrita como una llamada.
- `(req, res) => { … }` es una **función flecha**: una función sin nombre, escrita donde se usa ([guía, apartado 4](../recursos/javascript-servidor-desde-cero.md#funciones)). Tú la entregas y Express la llama cada vez que llega esa petición. Le pasa dos objetos: `req`, la petición (lo que ha llegado), y `res`, la respuesta (lo que vas a contestar).
- `res.json({ mensaje: 'Hola desde el club' });` contesta. Convierte ese objeto en texto JSON, pone la cabecera `Content-Type` que corresponde y envía la respuesta.
- `app.listen(3001, '127.0.0.1', …)` abre el puerto 3001 y empieza a escuchar. `127.0.0.1` es la dirección de tu propio equipo: con ella, el servidor solo atiende peticiones que salgan de él. El tercer argumento es otra función. Express la llama cuando termina de intentarlo, y le pasa un `error` si no ha podido.
- `` `No arranca: ${error.code}` `` es un texto entre acentos graves: `${…}` se sustituye por su valor ([guía, apartado 3](../recursos/javascript-servidor-desde-cero.md#variables)). `process.exit(1)` termina el programa y avisa de que ha ido mal.

Arráncalo en un terminal, desde `ud7/`:

```
$ node hola.mjs
Escuchando en http://127.0.0.1:3001
```

El terminal se queda ahí, sin devolver el indicador. No está colgado: está escuchando. En el **otro** terminal:

```
$ curl -i http://127.0.0.1:3001/hola
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"mensaje":"Hola desde el club"}
```

`curl -i` enseña la línea de estado, las cabeceras y el cuerpo. No has escrito ni el `200` ni el `Content-Type`: los ha puesto `res.json()`. La cabecera `X-Powered-By` la añade Express para decir que es él; la quitarás en el apartado 5.

Pide ahora una ruta que no has declarado:

```
$ curl -i http://127.0.0.1:3001/adios
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Security-Policy: default-src 'none'
X-Content-Type-Options: nosniff
Content-Type: text/html; charset=utf-8

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Error</title>
</head>
<body>
<pre>Cannot GET /adios</pre>
</body>
</html>
```

Express contesta un `404` por su cuenta, y lo hace con una página HTML. Para una web valdría. Para un servicio es un defecto: tu contrato dice que todo se contesta en JSON. Lo arreglas en el apartado 5.

Para el servidor con `Ctrl+C` en su terminal. Después puedes borrar `hola.mjs`.

### 3.2 La API del club, con datos escritos a mano

Antes de tocar la base de datos, las dos primeras rutas del contrato con tres salidas escritas en el código. Así ves cómo se leen la ruta y los filtros sin nada más en medio. Crea `ud7/servidor.mjs`:

```js
// servidor.mjs — la API del club, primera versión: contesta con tres salidas escritas a mano
import express from 'express';

const DIFICULTADES = ['baja', 'media', 'alta'];
const salidas = [
  { id: 1, nombre: 'Ibón de Estanés', fecha: '2026-10-04', dificultad: 'media' },
  { id: 2, nombre: 'Peña Oroel', fecha: '2026-10-11', dificultad: 'baja' },
  { id: 3, nombre: 'Cañón de Añisclo', fecha: '2026-10-18', dificultad: 'alta' },
];

const app = express();

// GET /api/salidas   y   GET /api/salidas?dificultad=alta
app.get('/api/salidas', (req, res) => {
  const { dificultad } = req.query;
  if (dificultad === undefined) {
    return res.json(salidas);
  }
  if (!DIFICULTADES.includes(dificultad)) {
    return res.status(400).json({ error: 'dificultad tiene que ser una de: ' + DIFICULTADES.join(', ') });
  }
  res.json(salidas.filter((salida) => salida.dificultad === dificultad));
});

// GET /api/salidas/2
app.get('/api/salidas/:id', (req, res) => {
  const id = Number(req.params.id);
  const salida = salidas.find((candidata) => candidata.id === id);
  if (salida === undefined) {
    return res.status(404).json({ error: 'Esa salida no existe' });
  }
  res.json(salida);
});

const puerto = Number(process.env.PUERTO ?? 3001);
app.listen(puerto, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}. ¿Hay otro programa en el puerto ${puerto}?`);
    process.exit(1);
  }
  console.log(`API del club en http://127.0.0.1:${puerto}`);
});
```

Lo nuevo:

- `const salidas = [ … ];` es una lista de tres objetos, escritos en JavaScript, con las claves sin comillas ([guía, apartado 5](../recursos/javascript-servidor-desde-cero.md#objetos)). `res.json()` les pondrá las comillas al convertirlos.
- `const { dificultad } = req.query;` saca de `req.query` la propiedad `dificultad` a una variable con ese nombre. `req.query` es un objeto con lo que venía detrás de la interrogación. Si no venía, la variable vale `undefined`.
- `return res.json(salidas);` contesta y **sale de la función**. Sin el `return`, el código seguiría y llegaría a un segundo `res.json()`. Una petición solo se contesta una vez.
- `res.status(400).json({ error: … })` pone primero el código de estado y después contesta.
- `includes()`, `join()`, `filter()` y `find()` son métodos de las listas ([guía, apartado 5.1](../recursos/javascript-servidor-desde-cero.md#listas)): preguntar si un valor está, unir en un texto, quedarse con los que cumplen una condición y buscar el primero que la cumple. `find()` da `undefined` si no hay ninguno.
- `'/api/salidas/:id'` es una ruta con un **parámetro**. Los dos puntos dicen que ese trozo es variable, y Express lo deja en `req.params.id`. Llega **siempre como texto**. `Number()` lo convierte a número; si el texto no es un número, da `NaN`, un valor especial que no es igual a nada.
- `process.env.PUERTO ?? 3001` lee la variable de entorno `PUERTO`. `??` significa «y si no existe, esto otro».

Esta vez arráncalo con la orden corta que trae tu `package.json`:

```
$ npm start
> start
> node --env-file=.env --watch servidor.mjs
API del club en http://127.0.0.1:3001
```

`npm start` ejecuta lo que el `package.json` tiene apuntado con ese nombre, y te lo enseña antes de hacerlo. La orden de verdad tiene dos opciones. `--env-file=.env` le dice a Node que lea tu `.env` y convierta cada línea en una variable de entorno: de ahí sale `PUERTO`. `--watch` le dice que vigile los ficheros y **vuelva a arrancar solo cada vez que guardes** un cambio. No tendrás que parar y arrancar a mano.

En el otro terminal:

```
$ curl -i http://127.0.0.1:3001/api/salidas
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

[{"id":1,"nombre":"Ibón de Estanés","fecha":"2026-10-04","dificultad":"media"},{"id":2,"nombre":"Peña Oroel","fecha":"2026-10-11","dificultad":"baja"},{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta"}]
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/2
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"id":2,"nombre":"Peña Oroel","fecha":"2026-10-11","dificultad":"baja"}
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/99
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/abc
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

```
$ curl -i 'http://127.0.0.1:3001/api/salidas?dificultad=alta'
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

[{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta"}]
```

```
$ curl -i 'http://127.0.0.1:3001/api/salidas?dificultad=imposible'
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"error":"dificultad tiene que ser una de: baja, media, alta"}
```

Seis peticiones, y cada una contesta lo que dice el contrato. Mira dos. `/api/salidas/abc` da `404`: `Number('abc')` es `NaN`, ninguna salida tiene ese identificador y `find()` no encuentra nada. Y el filtro `imposible` da `400`, no una lista vacía. Una lista vacía diría «no hay salidas de esa dificultad». El `400` dice lo que pasa de verdad: esa dificultad no existe, y quien pregunta se ha equivocado.

### 3.3 Tres maneras de que no funcione

**El puerto ocupado.** Con tu API en marcha, lanza el mismo programa en el otro terminal:

```
$ node --env-file=.env servidor.mjs
No arranca: EADDRINUSE. ¿Hay otro programa en el puerto 3001?
```

`EADDRINUSE` es «dirección en uso»: en un puerto solo puede escuchar un programa. Ese mensaje lo escribe tu código, en el `if (error)` de `listen`. Mira qué pasa si no lo escribes. Este servidor es igual que el primero, pero su aviso no mira si ha habido un error:

```js
// sin-mirar.mjs — el aviso de arranque, escrito sin mirar si ha habido un error
import express from 'express';

const app = express();

app.listen(3001, '127.0.0.1', () => {
  console.log('Escuchando en http://127.0.0.1:3001');
});
```

```
$ node sin-mirar.mjs; echo "(código de salida: $?)"
Escuchando en http://127.0.0.1:3001
(código de salida: 0)
```

Dice que está escuchando, y es mentira: el puerto lo tiene tu API. El programa termina sin una sola queja. `echo $?` enseña el código de salida de la orden anterior, y es `0`, el de «todo ha ido bien». Express llama a esa función tanto si arranca como si no. Por eso el aviso de arranque mira siempre el `error`.

**La ruta que no contesta.** Esta hace su trabajo y se olvida de responder:

```js
// colgada.mjs — una ruta que hace su trabajo y se olvida de contestar
import express from 'express';

const app = express();

app.get('/api/salidas', (req, res) => {
  console.log('Ha llegado una petición');
});

app.listen(3001, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}`);
    process.exit(1);
  }
  console.log('Escuchando en http://127.0.0.1:3001');
});
```

```
$ curl -m 3 http://127.0.0.1:3001/api/salidas
curl: (28) Operation timed out after 3000 milliseconds with 0 bytes received
```

`-m 3` le dice a `curl` que espere tres segundos como mucho. Sin eso, se quedaría esperando sin fin. En el terminal del servidor se ve que la petición llegó:

```
$ node colgada.mjs
Escuchando en http://127.0.0.1:3001
Ha llegado una petición
```

El servidor no ha fallado. Sencillamente, nadie ha llamado a `res.json()`. En PHP esto no podía pasar: al acabar el fichero, la respuesta salía sola. En Express, **toda ruta tiene que acabar contestando, por todos sus caminos**.

**Cómo se comprueba** una ruta: con `curl -i`, y mirando las tres cosas, no solo el cuerpo. El código, el `Content-Type` y el JSON.

**Ejercicios del apartado 3.**

- **E8.** Añade a tu `servidor.mjs` una ruta `GET /api/dificultades` que conteste la lista cerrada de dificultades. Entrega la ruta y la salida de `curl -i`. Después cambia una letra en el código, guarda y mira el terminal del servidor: copia lo que escribe `--watch`.
- **E9.** En la ruta de la lista, quita el `return` de delante del `res.status(400)`. Pide la lista con `?dificultad=imposible` y con `?dificultad=alta`. Entrega lo que ve `curl` en cada caso y la primera línea del error que escribe el terminal del servidor. Explica con ello para qué sirve ese `return`, y por qué quien consume la API no se entera del fallo. Después devuelve el `return` a su sitio.

<div style="page-break-before: always;"></div>

## Apartado 4. Del servicio a la base de datos: conexión, consultas preparadas y lo que vuelve

Las tres salidas escritas a mano se quedan cortas. Los datos del club están en MySQL, y la API tiene que leerlos de ahí. En la UD6, PHP hablaba con MySQL a través de PDO y de un controlador. En Node es igual: hace falta un **controlador**, y es el paquete `mysql2`, que ya instalaste.

Las ideas son las de la UD6: una conexión en un solo sitio, el usuario de la aplicación y no `root`, la contraseña fuera del repositorio y consultas preparadas. Cambia cómo se escriben. Y aparece una idea nueva, que no es de bases de datos sino de JavaScript: **esperar**.

### 4.1 La conexión, en un solo sitio

Crea `ud7/bd.mjs`:

```js
// bd.mjs — el grupo de conexiones con la base de datos, creado en un solo sitio. Lo importa quien lo necesita.
import mysql from 'mysql2/promise';

export const bd = mysql.createPool({
  host: process.env.BD_HOST,
  port: Number(process.env.BD_PUERTO),
  database: process.env.BD_NOMBRE,
  user: process.env.BD_USUARIO,                // el usuario de la aplicación: nunca root
  password: process.env.BD_CLAVE,              // viene del .env, que no se sube
  allowPublicKeyRetrieval: true,               // el servidor está en este mismo equipo: apartado 4
  dateStrings: true,                           // las fechas llegan como texto: '2026-10-18'
  connectionLimit: 5,
});
```

- `import mysql from 'mysql2/promise';` trae el controlador. La parte `/promise` elige su versión moderna, la que se usa con `await`; lo entenderás en el 4.2.
- `mysql.createPool({ … })` no abre una conexión: crea un **grupo de conexiones** (*pool*). Tu servidor atiende muchas peticiones, y a veces varias a la vez. El grupo abre conexiones cuando hacen falta, las presta a quien pregunta y las recoge al terminar. `connectionLimit: 5` dice cuántas puede tener abiertas como mucho.
- `process.env.BD_HOST` y las demás son las variables de tu `.env`. La contraseña no está en este fichero: llega desde fuera. `Number()` hace falta en el puerto porque toda variable de entorno es un texto.
- `export const bd = …` ofrece `bd` a los demás ficheros. Lo que un módulo no exporta no se ve desde fuera ([guía, apartado 6](../recursos/javascript-servidor-desde-cero.md#modulos)).
- `dateStrings: true` y `allowPublicKeyRetrieval: true` tienen cada una su explicación, en el 4.4 y aquí debajo.

Quien necesite la base de datos escribirá `import { bd } from './bd.mjs';`: entre llaves, el nombre de lo que pide; y la ruta, con `./`, porque es un fichero tuyo. Node ejecuta `bd.mjs` una sola vez, la primera que alguien lo importa: todos reciben **el mismo grupo**. Es «una conexión, en un solo sitio», como en la UD6.

**`allowPublicKeyRetrieval`, o por qué ayer funcionaba.** MySQL no acepta la contraseña tal cual. Para comprobarla sin que viaje a la vista, le da al cliente una clave con la que cifrarla. `mysql2`, por prudencia, no pide esa clave si la conexión no va cifrada: alguien colocado en medio de la red podría dar la suya. Mira esta conexión, que es la de `bd.mjs` sin esa opción, lanzada nada más encender el equipo:

```
$ node --env-file=.env consultas/sin-opcion.mjs
No ha entrado: PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED
```

No entra. Ahora se lanza un programa que sí lleva la opción, y después otra vez el mismo de antes, sin tocarlo:

```
$ node --env-file=.env consultas/sin-opcion.mjs
Ha entrado
```

Ahora entra. No ha cambiado nada en el código. Ha cambiado el servidor: cuando alguien entra bien con un usuario, MySQL lo recuerda un tiempo y deja de pedir ese paso. Tu web de PHP también cuenta. Así que sin la opción tu API funciona los días que ya has abierto la web, y falla los que no. Es el peor tipo de error: el que va y viene.

Con `allowPublicKeyRetrieval: true` le dices a `mysql2` que pida la clave. Aquí es correcto, y la razón tiene que estar clara: **el servidor de MySQL está en tu mismo equipo**. La conexión no sale a ninguna red, y no hay nadie en medio. Cuando la base de datos está en otra máquina, la conexión se cifra y esta opción no se usa.

### 4.2 Preguntar y esperar: `async` y `await`

Una consulta a la base de datos **tarda**. Poco, pero tarda: el texto viaja a MySQL, MySQL busca y la respuesta vuelve. PHP, mientras tanto, se quedaba parado en esa línea. Node no puede: es un solo programa atendiendo a todo el mundo, y si se parara a esperar una consulta, nadie más recibiría respuesta.

Por eso en Node las operaciones que tardan no devuelven su resultado. Devuelven una **promesa**: un objeto que dice «el resultado llegará» ([guía, apartado 7](../recursos/javascript-servidor-desde-cero.md#promesas)). Crea `ud7/consultas/sin-await.mjs` y míralo:

```js
// consultas/sin-await.mjs — la misma pregunta, sin esperar a la respuesta
import { bd } from '../bd.mjs';

const resultado = bd.execute('SELECT id, nombre FROM salidas WHERE dificultad = ?', ['alta']);
console.log(resultado);
console.log(JSON.stringify(resultado));

await resultado;        // solo para poder cerrar el grupo al terminar
await bd.end();
```

```
$ node --env-file=.env consultas/sin-await.mjs
Promise { <pending> }
{}
```

`bd.execute()` no ha devuelto filas. Ha devuelto una promesa, y `pending` quiere decir «todavía no ha llegado». Convertida a JSON es un objeto vacío, `{}`. Es el fallo que más vas a ver en esta unidad: una ruta que contesta `{}` casi siempre es una promesa que nadie ha esperado.

Para tener el resultado hay que **esperarla**, con `await`. Crea `ud7/consultas/primera.mjs`:

```js
// consultas/primera.mjs — la primera pregunta a la base de datos desde Node
import { bd } from '../bd.mjs';

const [filas] = await bd.execute(
  'SELECT id, nombre, fecha, plazas FROM salidas WHERE dificultad = ? ORDER BY fecha',
  ['alta'],
);
console.log(filas);
console.log('Filas:', filas.length);

await bd.end();
```

```
$ node --env-file=.env consultas/primera.mjs
[
  {
    id: 3,
    nombre: 'Cañón de Añisclo',
    fecha: '2026-10-18',
    plazas: 15
  },
  {
    id: 5,
    nombre: 'Ibones de Anayet',
    fecha: '2026-11-08',
    plazas: 12
  },
  {
    id: 9,
    nombre: 'Moncayo por Agramonte',
    fecha: '2026-12-06',
    plazas: 14
  },
  { id: 11, nombre: 'Peña Foratata', fecha: '2026-12-20', plazas: 10 }
]
Filas: 4
```

- `await bd.execute(…)` espera a que la promesa se cumpla y entrega su resultado. Mientras espera, Node atiende otras cosas.
- `execute()` recibe dos argumentos: el SQL, con una interrogación donde va cada dato, y una lista con los datos, en el mismo orden. Es la consulta preparada de la UD6. La interrogación es el **marcador**.
- `const [filas] = …` hace falta porque `execute()` entrega una lista de dos cosas: las filas y la descripción de las columnas. Los corchetes sacan la primera y la llaman `filas` ([guía, apartado 5.1](../recursos/javascript-servidor-desde-cero.md#listas)).
- `filas` es una lista de objetos, uno por fila, con una propiedad por columna.
- `await bd.end();` cierra el grupo. En un guion suelto hace falta: si no, el programa no termina. En el servidor no se cierra nunca.

`await` solo se puede escribir en la parte de fuera de un módulo, como aquí, o dentro de una función marcada con `async`. Por eso las rutas que consultan la base de datos se escriben `async (req, res) => { … }`.

### 4.3 Que no te cambien la pregunta

La regla de la UD6 no cambia: **todo dato que venga de fuera llega a la base de datos por un marcador**. En JavaScript la tentación tiene otra cara, la de los acentos graves, que dejan meter una variable dentro de un texto con mucha comodidad. Crea `ud7/consultas/pegado.mjs`:

```js
// consultas/pegado.mjs — el mismo texto de búsqueda, pegado en el SQL y con marcador
import { bd } from '../bd.mjs';

const buscar = process.argv[2];

const [pegado] = await bd.query(`SELECT id FROM salidas WHERE nombre LIKE '%${buscar}%'`);
console.log('Pegado en el SQL:', pegado.length, 'filas');

const [conMarcador] = await bd.execute('SELECT id FROM salidas WHERE nombre LIKE ?', [`%${buscar}%`]);
console.log('Con marcador:    ', conMarcador.length, 'filas');

await bd.end();
```

`process.argv[2]` es lo que escribes detrás del nombre del fichero en el terminal. La primera consulta pega ese texto dentro del SQL; la segunda lo manda aparte. `bd.query()` envía el SQL tal cual, sin preparar. Los signos `%` del `LIKE` van en el dato, no en el SQL, igual que en la UD6. Con una búsqueda normal:

```
$ node --env-file=.env consultas/pegado.mjs oroel
Pegado en el SQL: 2 filas
Con marcador:     2 filas
```

Las dos encuentran lo mismo. Ahora, con un texto pensado para cambiar la pregunta:

```
$ node --env-file=.env consultas/pegado.mjs "' OR 1=1 -- "
Pegado en el SQL: 12 filas
Con marcador:     0 filas
```

Ninguna salida del club tiene ese texto en su nombre, y la consulta con marcador lo dice: cero. La pegada devuelve las doce. La comilla del texto ha cerrado la del SQL, `OR 1=1` ha hecho la condición verdadera para todas las filas, y los dos guiones han convertido el resto en un comentario. Quien escribió eso ha decidido qué pregunta se hace.

**Cómo se comprueba:** busca en tus ficheros un acento grave o un signo `+` dentro de un texto de SQL. Si lo que se pega ahí viene de `req`, es un agujero.

### 4.4 Lo que vuelve: el tipo de cada columna

MySQL tiene sus tipos y JavaScript los suyos. El controlador traduce, y hay dos traducciones que conviene mirar antes de fiarse. Crea `ud7/consultas/tipos.mjs`:

```js
// consultas/tipos.mjs — con qué tipo llega a JavaScript cada columna, con las fechas como texto y sin esa opción
import mysql from 'mysql2/promise';

const conexion = {
  host: process.env.BD_HOST,
  port: Number(process.env.BD_PUERTO),
  database: process.env.BD_NOMBRE,
  user: process.env.BD_USUARIO,
  password: process.env.BD_CLAVE,
  allowPublicKeyRetrieval: true,
};
const sql = 'SELECT id, nombre, fecha, plazas, plazas / 2 AS mitad, COUNT(*) OVER () AS cuantas FROM salidas WHERE id = 3';

for (const dateStrings of [false, true]) {
  const grupo = mysql.createPool({ ...conexion, dateStrings });
  const [[fila]] = await grupo.execute(sql);
  console.log(`dateStrings: ${dateStrings}`);
  for (const [columna, valor] of Object.entries(fila)) {
    console.log(`  ${columna.padEnd(8)} ${valor instanceof Date ? 'Date' : typeof valor}`);
  }
  console.log('  en JSON:', JSON.stringify(fila));
  await grupo.end();
}
```

No usa `bd.mjs`: crea dos grupos propios, uno con `dateStrings` apagado y otro encendido, para comparar. Los tres puntos, `Object.entries()` y `typeof` están en la guía ([apartado 5](../recursos/javascript-servidor-desde-cero.md#objetos)).

```
$ node --env-file=.env consultas/tipos.mjs
dateStrings: false
  id       number
  nombre   string
  fecha    Date
  plazas   number
  mitad    string
  cuantas  number
  en JSON: {"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-17T22:00:00.000Z","plazas":15,"mitad":"7.5000","cuantas":1}
dateStrings: true
  id       number
  nombre   string
  fecha    string
  plazas   number
  mitad    string
  cuantas  number
  en JSON: {"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","plazas":15,"mitad":"7.5000","cuantas":1}
```

- `id` y `plazas` llegan como **números**. También `cuantas`, que es una cuenta.
- `mitad` es una división, y MySQL la devuelve como un decimal exacto. El controlador lo entrega como **texto**: `"7.5000"`. Lo hace a propósito: los números con decimales de JavaScript no son exactos, y con dinero eso importa. En la tabla del club no hay columnas decimales. En otras bases de datos sí, y un precio te llegará así.
- `fecha`, sin la opción, llega como un objeto `Date`. Y mira el JSON: `2026-10-17T22:00:00.000Z`. La salida es el **18** de octubre. Ha salido el 17.

No es un fallo de MySQL. El controlador convierte la fecha en «las cero horas del día 18, en la hora de tu equipo». Al pasar a JSON, las fechas se escriben siempre en la hora universal, que en octubre va dos horas por detrás de la de España. Las cero horas del 18 son las diez de la noche del 17. Un programa que lea solo el principio, `2026-10-17`, apunta la excursión un día antes.

Con `dateStrings: true`, el controlador entrega la fecha como el texto que guarda MySQL, `"2026-10-18"`, y nadie la mueve. Por eso está en `bd.mjs`.

**Cómo se comprueba:** pide una fila y compara cada dato con el que ves en Workbench. Sobre todo, las fechas.

### 4.5 Las rutas, en su fichero y con datos de verdad

Con una API de dos rutas, `servidor.mjs` aguanta. Con ocho, no. Las rutas de cada recurso van a su fichero, y el servidor las monta. Crea `ud7/rutas/salidas.mjs`:

```js
// rutas/salidas.mjs — el recurso «salidas», leído de la base de datos
import { Router } from 'express';
import { bd } from '../bd.mjs';

export const salidas = Router();

const DIFICULTADES = ['baja', 'media', 'alta'];
const POR_PAGINA = 5;
const COLUMNAS = 'id, nombre, fecha, dificultad, plazas, inscritos';

// GET /api/salidas?dificultad=alta&buscar=oroel&pagina=2
salidas.get('/', async (req, res) => {
  const { dificultad, buscar, pagina = '1' } = req.query;
  if (dificultad !== undefined && !DIFICULTADES.includes(dificultad)) {
    return res.status(400).json({ error: 'dificultad tiene que ser una de: ' + DIFICULTADES.join(', ') });
  }
  if (buscar !== undefined && (typeof buscar !== 'string' || buscar.length > 40)) {
    return res.status(400).json({ error: 'buscar tiene que ser un texto de 40 letras como mucho' });
  }
  if (!/^[1-9][0-9]*$/.test(pagina)) {
    return res.status(400).json({ error: 'pagina tiene que ser un número entero desde 1' });
  }

  const condiciones = [];
  const filtro = [];                                   // los datos de fuera viajan aparte, uno por cada marcador
  if (dificultad) { condiciones.push('dificultad = ?'); filtro.push(dificultad); }
  if (buscar) { condiciones.push('nombre LIKE ?'); filtro.push(`%${buscar}%`); }
  const donde = condiciones.length > 0 ? 'WHERE ' + condiciones.join(' AND ') : '';

  const [[{ total }]] = await bd.execute(`SELECT COUNT(*) AS total FROM salidas ${donde}`, filtro);
  const salto = (Number(pagina) - 1) * POR_PAGINA;
  const [datos] = await bd.execute(
    `SELECT ${COLUMNAS} FROM salidas ${donde} ORDER BY fecha LIMIT ? OFFSET ?`,
    [...filtro, POR_PAGINA, salto],
  );
  res.json({ total, pagina: Number(pagina), por_pagina: POR_PAGINA, datos });
});

// GET /api/salidas/3
salidas.get('/:id', async (req, res) => {
  if (!/^[1-9][0-9]*$/.test(req.params.id)) {
    return res.status(404).json({ error: 'Esa salida no existe' });
  }
  const [filas] = await bd.execute(`SELECT ${COLUMNAS} FROM salidas WHERE id = ?`, [req.params.id]);
  if (filas.length === 0) {
    return res.status(404).json({ error: 'Esa salida no existe' });
  }
  res.json(filas[0]);
});
```

Lo nuevo:

- `Router()` crea un **enrutador**: un grupo de rutas que se declaran igual que en `app`, y que después se cuelga entero de una dirección. Este fichero lo exporta.
- Las rutas son `'/'` y `'/:id'`, sin el `/api/salidas` de delante. Ese trozo lo pondrá el servidor al montar el enrutador.
- `async (req, res) => { … }` marca la función para poder usar `await` dentro.
- `pagina = '1'`, en la primera línea de la ruta, es el valor que toma `pagina` si no viene.
- Las tres comprobaciones de arriba validan lo que llega **antes de tocar la base de datos**. `/^[1-9][0-9]*$/.test(pagina)` usa una expresión regular, como las de `preg_match` en PHP: un dígito del 1 al 9 seguido de más dígitos. Es decir, un entero desde 1.
- `condiciones` y `filtro` crecen juntas. Por cada filtro que venga, `push()` añade un trozo de SQL **con su interrogación** a una lista, y el dato a la otra. Lo que se pega en el SQL son trozos escritos por ti; lo que viene de fuera va siempre en `filtro`.
- `` `SELECT COUNT(*) AS total FROM salidas ${donde}` `` lleva una variable dentro del SQL, y no es un agujero: `donde` solo contiene textos de este fichero.
- `const [[{ total }]] = …` desmonta tres capas de una vez: la lista que entrega `execute()`, la primera fila y, de esa fila, la propiedad `total`.
- `[...filtro, POR_PAGINA, salto]` es una lista con los datos del filtro y, detrás, los del `LIMIT` y el `OFFSET`, que también van con marcador.
- La respuesta de la lista no es la lista a secas. Es un objeto con el `total`, la página y los `datos`. Quien consume necesita saber cuántas hay para pintar un paginador, y con cinco filas delante no lo puede saber.
- En la ruta de una salida, lo que no es un número entero ni se consulta: `404`. Y `filas[0]` es la primera fila, la única.

El servidor se queda en casi nada. Sustituye tu `servidor.mjs` por este:

```js
// servidor.mjs — la API del club, segunda versión: las rutas viven en su fichero y leen de la base de datos
import express from 'express';
import { salidas } from './rutas/salidas.mjs';

const app = express();

app.use('/api/salidas', salidas);

const puerto = Number(process.env.PUERTO ?? 3001);
app.listen(puerto, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}. ¿Hay otro programa en el puerto ${puerto}?`);
    process.exit(1);
  }
  console.log(`API del club en http://127.0.0.1:${puerto}`);
});
```

`app.use('/api/salidas', salidas);` monta el enrutador: todo lo que empiece por `/api/salidas` se lo pasa a él, ya sin ese principio. Guarda, y `--watch` reinicia el servidor. En el otro terminal:

```
$ curl -i http://127.0.0.1:3001/api/salidas
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"total":12,"pagina":1,"por_pagina":5,"datos":[{"id":1,"nombre":"Ibón de Estanés","fecha":"2026-10-04","dificultad":"media","plazas":20,"inscritos":17},{"id":2,"nombre":"Peña Oroel","fecha":"2026-10-11","dificultad":"baja","plazas":25,"inscritos":25},{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9},{"id":4,"nombre":"San Juan de la Peña","fecha":"2026-10-25","dificultad":"baja","plazas":30,"inscritos":12},{"id":5,"nombre":"Ibones de Anayet","fecha":"2026-11-08","dificultad":"alta","plazas":12,"inscritos":12}]}
```

Doce salidas en total, y en `datos` las cinco primeras por fecha. La página 3 trae las dos que quedan, y la 9, ninguna:

```
$ curl -i 'http://127.0.0.1:3001/api/salidas?pagina=3'
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"total":12,"pagina":3,"por_pagina":5,"datos":[{"id":11,"nombre":"Peña Foratata","fecha":"2026-12-20","dificultad":"alta","plazas":10,"inscritos":4},{"id":12,"nombre":"Belén montañero en Oroel","fecha":"2026-12-27","dificultad":"baja","plazas":35,"inscritos":8}]}
```

```
$ curl -i 'http://127.0.0.1:3001/api/salidas?pagina=9'
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"total":12,"pagina":9,"por_pagina":5,"datos":[]}
```

Una página sin datos contesta `200` con la lista vacía. No es un error de quien pide: la colección existe, y en esa página no hay nada. Los filtros, solos:

```
$ curl -i 'http://127.0.0.1:3001/api/salidas?dificultad=alta'
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"total":4,"pagina":1,"por_pagina":5,"datos":[{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9},{"id":5,"nombre":"Ibones de Anayet","fecha":"2026-11-08","dificultad":"alta","plazas":12,"inscritos":12},{"id":9,"nombre":"Moncayo por Agramonte","fecha":"2026-12-06","dificultad":"alta","plazas":14,"inscritos":3},{"id":11,"nombre":"Peña Foratata","fecha":"2026-12-20","dificultad":"alta","plazas":10,"inscritos":4}]}
```

```
$ curl -i 'http://127.0.0.1:3001/api/salidas?buscar=oroel'
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"total":2,"pagina":1,"por_pagina":5,"datos":[{"id":2,"nombre":"Peña Oroel","fecha":"2026-10-11","dificultad":"baja","plazas":25,"inscritos":25},{"id":12,"nombre":"Belén montañero en Oroel","fecha":"2026-12-27","dificultad":"baja","plazas":35,"inscritos":8}]}
```

El mismo ataque del 4.3, ahora contra la API. En una dirección no se pueden escribir espacios: `%20` es un espacio.

```
$ curl -i "http://127.0.0.1:3001/api/salidas?buscar='%20OR%201=1%20--%20"
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"total":0,"pagina":1,"por_pagina":5,"datos":[]}
```

Cero. El texto ha viajado por su marcador y MySQL lo ha buscado, tal cual, en los nombres. Y las tres respuestas que no son un `200`:

```
$ curl -i 'http://127.0.0.1:3001/api/salidas?pagina=dos'
HTTP/1.1 400 Bad Request
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"error":"pagina tiene que ser un número entero desde 1"}
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/99
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/abc
HTTP/1.1 404 Not Found
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

La ficha de la salida 3, ya desde la base de datos y con su fecha en su día:

```
$ curl -i http://127.0.0.1:3001/api/salidas/3
HTTP/1.1 200 OK
X-Powered-By: Express
Content-Type: application/json; charset=utf-8

{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

Tu carpeta, sin contar `node_modules/`, queda así:

```
$ find . -type f -not -path './node_modules/*' | sort
./.env
./.env.ejemplo
./.gitignore
./bd.mjs
./comprobar-entorno.mjs
./consultas/pegado.mjs
./consultas/primera.mjs
./consultas/sin-await.mjs
./consultas/sin-opcion.mjs
./consultas/tipos.mjs
./package-lock.json
./package.json
./rutas/salidas.mjs
./servidor.mjs
```

!!! note "Para leer: la misma ruta con MongoDB"
    **Esto no se instala, no se ejecuta y no entra ni en la actividad ni en el examen.** Es para que lo reconozcas.

    MySQL guarda filas en tablas. Hay bases de datos que guardan **documentos**: objetos como los de JSON, agrupados en colecciones, sin columnas fijas. La más conocida es MongoDB. Si las salidas del club estuvieran ahí, la ruta de la lista filtrada por dificultad se leería así:

    ```js
    import { MongoClient } from 'mongodb';

    const cliente = new MongoClient(process.env.MONGO_URI);
    const coleccion = cliente.db('club').collection('salidas');

    salidas.get('/', async (req, res) => {
      const cursor = coleccion.find({ dificultad: 'alta' }).sort({ fecha: 1 });
      const datos = [];
      for await (const salida of cursor) {
        datos.push(salida);
      }
      res.json(datos);
    });
    ```

    Compárala con la tuya. Donde tú escribes SQL en un texto, aquí la pregunta es un objeto: `{ dificultad: 'alta' }` hace de `WHERE`, y `sort({ fecha: 1 })`, de `ORDER BY`. No hay marcadores, porque no hay un texto en el que pegar nada. Lo demás es idéntico: el enrutador, `async`, `await` y `res.json()`. **El servicio web no cambia por cambiar el almacén.** Quien consume `/api/salidas` no sabría decir cuál de las dos hay detrás.

**El error típico** de este apartado tiene tres caras, y las has visto las tres ejecutadas: olvidar un `await` y contestar `{}`; pegar un dato en el SQL con acentos graves; y fiarse de una fecha sin mirarla.

**Ejercicios del apartado 4.**

- **E10.** Escribe `ud7/consultas/por-fecha.mjs`, que reciba dos fechas en el terminal y escriba las salidas que caen entre las dos, con dos marcadores. Entrega el guion y su salida para todo noviembre de 2026.
- **E11.** En `consultas/primera.mjs`, quita el `await` de delante de `bd.execute()` y ejecútalo. Entrega lo que sale y explica, con las palabras del 4.2, por qué el programa se para antes de escribir ninguna fila. Después devuelve el `await` a su sitio.
- **E12.** Añade a la ruta de la lista un filtro `?con_plazas=si`, que deje solo las salidas con alguna plaza libre. Decide qué contesta la API si llega `?con_plazas=quizas` y por qué. Entrega el trozo de código y la salida de `curl -i` sin filtro, con el filtro, con el filtro y `dificultad=alta` a la vez, y con el valor que no vale.
- **E13.** En tu `.env`, cambia `BD_CLAVE` por otra y pide `/api/salidas`. Copia lo que recibe `curl` y lo que escribe el terminal del servidor. Hay dos cosas en esa respuesta que el contrato no permite: di cuáles. Las arreglas en el apartado 5. Devuelve la contraseña a su sitio.

<div style="page-break-before: always;"></div>

## Apartado 5. Lo que pasa antes y después de cada ruta: middlewares

Tu API lee bien. Pero al terminar el apartado 4 le viste tres defectos. Una ruta que no existe contesta una página HTML. Un fallo de la base de datos también, y con una línea del código dentro. Y la comprobación de «esto no es un número» está repetida en cada ruta. Los tres tienen la misma forma: es trabajo que no es de ninguna ruta en concreto, sino **de todas**.

En la UD5 ese trabajo lo hacía la entrada única, antes de llamar al controlador. En Express tiene nombre propio: **middleware**.

### 5.1 La cadena

Un **middleware** es una función por la que pasa la petición antes de llegar a su ruta, o después. Recibe la petición, la respuesta y una función más, `next`. Con ellas puede hacer tres cosas: mirar o cambiar la petición, contestar él mismo, o llamar a `next()` para que la petición siga su camino.

El más sencillo solo mira. Crea `ud7/middlewares/registro.mjs`:

```js
// middlewares/registro.mjs — escribe una línea por petición, cuando la respuesta ya ha salido
export function registro(req, res, next) {
  res.on('finish', () => console.log(`${req.method} ${req.originalUrl} → ${res.statusCode}`));
  next();
}
```

- `res.on('finish', …)` deja apuntada una función para cuando la respuesta haya salido. Hasta entonces no se sabe qué código de estado lleva.
- `req.method` y `req.originalUrl` son el método y la dirección de la petición. `res.statusCode`, el código con el que se contestó.
- `next()` pasa la petición al siguiente. **Si un middleware ni contesta ni llama a `next()`, la petición se queda colgada**, como la ruta del apartado 3.3.

Se pone en marcha con `app.use(registro)`, y **el orden en que se escriben los `app.use()` es el orden en que se ejecutan**. Express recorre el fichero de arriba abajo: cada petición entra por el primero y va bajando hasta que alguien contesta. Tu `servidor.mjs` va a quedar como una lista numerada. Lo verás entero al final del apartado; antes, las piezas que faltan.

### 5.2 Lo que nadie contesta, y lo que falla

Crea `ud7/middlewares/errores.mjs`. Tiene tres piezas:

```js
// middlewares/errores.mjs — lo que no ha contestado ninguna ruta, y lo que ha fallado en cualquiera

// Un error con su código de estado: lo lanza una ruta y lo contesta manejarErrores
export class ErrorDeApi extends Error {
  constructor(estado, mensaje) {
    super(mensaje);
    this.estado = estado;
  }
}

export function noEncontrada(req, res) {
  res.status(404).json({ error: 'Esa ruta no existe' });
}

// Cuatro parámetros: así sabe Express que este middleware es el de los errores
export function manejarErrores(error, req, res, next) {
  if (error instanceof ErrorDeApi) {
    return res.status(error.estado).json({ error: error.message });
  }
  if (error.type === 'entity.parse.failed') {
    return res.status(400).json({ error: 'El cuerpo no es JSON válido' });
  }
  console.error('ERROR', error.code ?? error.name, error.message);     // la traza se queda en el servidor
  res.status(500).json({ error: 'Error interno' });
}
```

- `class ErrorDeApi extends Error` declara una clase de error propia, como cuando en PHP extendías `Exception` ([guía, apartado 8.1](../recursos/javascript-servidor-desde-cero.md#clases)). Su `constructor` recibe el código de estado y el mensaje, y guarda el código en `this.estado`. Con ella, una ruta puede decir «esto es un 404» lanzando un error, sin tocar la respuesta.
- `noEncontrada` es un middleware sin `next`: siempre contesta. Se coloca **detrás de todas las rutas**. Si una petición llega hasta él, es que ninguna la ha querido.
- `manejarErrores` tiene **cuatro parámetros**, con el error delante. Así distingue Express un middleware de errores de uno normal. Se coloca el último. Cuando una ruta lanza un error, Express se salta todo lo demás y viene aquí.
- Dentro, tres casos. `error instanceof ErrorDeApi` pregunta si el error es de tu clase: entonces contesta con su código y su mensaje. `error.type === 'entity.parse.failed'` es la marca que pone Express cuando el cuerpo no era JSON válido: `400`. Y todo lo demás es un fallo que no esperabas: se escribe en el terminal del servidor con `console.error()` y se contesta un `500` **sin dar detalles**. A quien consume la API no le sirve de nada el mensaje de MySQL, y a quien quiera atacarla, sí.

Lanzar y recoger errores está en la guía ([apartado 8](../recursos/javascript-servidor-desde-cero.md#errores)). Aquí hay una diferencia cómoda: el `try` y el `catch` no los escribes tú. Los pone Express alrededor de cada ruta, también de las `async`.

### 5.3 El token

Leer las salidas lo puede hacer cualquiera. Crear, cambiar y borrar, no. En una web lo resolvías con la sesión: el navegador guardaba una cookie y la enviaba sola. Un servicio REST no tiene estado, y quien lo consume no es un navegador. La identificación viaja **en cada petición**, en una cabecera:

```
Authorization: Bearer un-token-inventado
```

`Authorization` es la cabecera que HTTP reserva para esto. `Bearer` significa «al portador»: vale para quien lo presente, como una entrada de cine. Lo que sigue es el **token**. En la UD3 leíste que los tokens llegarían en esta unidad; este es el caso más sencillo, uno fijo que solo conocen el servicio y sus clientes de confianza. Es el `API_TOKEN` de tu `.env`.

Crea `ud7/middlewares/token.mjs`:

```js
// middlewares/token.mjs — deja pasar solo a quien trae el token en la cabecera Authorization
export function exigirToken(req, res, next) {
  const cabecera = req.get('Authorization') ?? '';
  if (!cabecera.startsWith('Bearer ')) {
    return res.status(401).set('WWW-Authenticate', 'Bearer').json({ error: 'Falta el token' });
  }
  if (cabecera.slice('Bearer '.length) !== process.env.API_TOKEN) {
    return res.status(403).json({ error: 'Ese token no vale' });
  }
  next();
}
```

- `req.get('Authorization')` lee una cabecera de la petición. Si no viene, da `undefined`, y `?? ''` lo cambia por un texto vacío.
- Si la cabecera no empieza por `Bearer `, nadie se ha identificado: **`401`**. La cabecera `WWW-Authenticate` de la respuesta le dice al cliente de qué manera tiene que hacerlo.
- `slice()` corta el texto desde donde acaba `Bearer `. Si lo que queda no es el token, se ha identificado con algo que no vale: **`403`**.
- Si todo va bien, `next()`.

Este middleware no va con `app.use()`, porque no es para todas las rutas. Se pone **en la ruta que lo necesita**, entre la dirección y la función: `salidas.post('/', exigirToken, async (req, res) => { … })`. Una ruta puede llevar varios, y se ejecutan en ese orden.

**El error típico** con un token es mandarlo donde se ve. En la dirección (`?token=…`) queda escrito en el registro del servidor y en el historial de quien la abre. Y en el código, acaba en el repositorio. Va en la cabecera, y se guarda en el `.env`.

### 5.4 Las rutas, sin repetirse, y el servidor entero

Con esas piezas, `rutas/salidas.mjs` se simplifica. Sustitúyelo por este:

```js
// rutas/salidas.mjs — el recurso «salidas»
import { Router } from 'express';
import { bd } from '../bd.mjs';
import { exigirToken } from '../middlewares/token.mjs';
import { ErrorDeApi } from '../middlewares/errores.mjs';

export const salidas = Router();

const DIFICULTADES = ['baja', 'media', 'alta'];
const POR_PAGINA = 5;
const COLUMNAS = 'id, nombre, fecha, dificultad, plazas, inscritos';

// Un identificador de la ruta es un entero positivo, o la salida no existe
function idDe(texto) {
  if (!/^[1-9][0-9]*$/.test(texto)) throw new ErrorDeApi(404, 'Esa salida no existe');
  return Number(texto);
}

// GET /api/salidas?dificultad=alta&buscar=oroel&pagina=2
salidas.get('/', async (req, res) => {
  const { dificultad, buscar, pagina = '1' } = req.query;
  if (dificultad !== undefined && !DIFICULTADES.includes(dificultad)) {
    throw new ErrorDeApi(400, 'dificultad tiene que ser una de: ' + DIFICULTADES.join(', '));
  }
  if (buscar !== undefined && (typeof buscar !== 'string' || buscar.length > 40)) {
    throw new ErrorDeApi(400, 'buscar tiene que ser un texto de 40 letras como mucho');
  }
  if (!/^[1-9][0-9]*$/.test(pagina)) {
    throw new ErrorDeApi(400, 'pagina tiene que ser un número entero desde 1');
  }

  const condiciones = [];
  const filtro = [];                                   // los datos de fuera viajan aparte, uno por cada marcador
  if (dificultad) { condiciones.push('dificultad = ?'); filtro.push(dificultad); }
  if (buscar) { condiciones.push('nombre LIKE ?'); filtro.push(`%${buscar}%`); }
  const donde = condiciones.length > 0 ? 'WHERE ' + condiciones.join(' AND ') : '';

  const [[{ total }]] = await bd.execute(`SELECT COUNT(*) AS total FROM salidas ${donde}`, filtro);
  const salto = (Number(pagina) - 1) * POR_PAGINA;
  const [datos] = await bd.execute(
    `SELECT ${COLUMNAS} FROM salidas ${donde} ORDER BY fecha LIMIT ? OFFSET ?`,
    [...filtro, POR_PAGINA, salto],
  );
  res.json({ total, pagina: Number(pagina), por_pagina: POR_PAGINA, datos });
});

// GET /api/salidas/3
salidas.get('/:id', async (req, res) => {
  const id = idDe(req.params.id);
  const [filas] = await bd.execute(`SELECT ${COLUMNAS} FROM salidas WHERE id = ?`, [id]);
  if (filas.length === 0) throw new ErrorDeApi(404, 'Esa salida no existe');
  res.json(filas[0]);
});

// POST /api/salidas — de momento solo enseña lo que ha recibido: en el apartado 6 guardará
salidas.post('/', exigirToken, async (req, res) => {
  res.json({ recibido: req.body ?? null });
});
```

Cambia poco, y todo en la misma dirección:

- Donde decía `return res.status(400).json({ error: … })` ahora dice `throw new ErrorDeApi(400, …)`. La ruta dice **qué pasa**; cómo se contesta un error está escrito una sola vez, en `manejarErrores`.
- `idDe()` reúne la comprobación del identificador, que estaba a punto de repetirse en cada ruta nueva. Devuelve el número o lanza el `404`.
- Hay una ruta nueva, `POST /`, con `exigirToken` delante. De momento no guarda: contesta lo que ha recibido en `req.body`, para que veas llegar el cuerpo. En el apartado 6 hará su trabajo.

Y `servidor.mjs`, entero:

```js
// servidor.mjs — la API del Club de Montaña Os Ibones. Se arranca desde ud7/ con: npm start
import express from 'express';
import { registro } from './middlewares/registro.mjs';
import { noEncontrada, manejarErrores } from './middlewares/errores.mjs';
import { salidas } from './rutas/salidas.mjs';

const app = express();
app.disable('x-powered-by');                                   // la respuesta no dice con qué está hecha

app.use(registro);                                             // 1. apunta cada petición
app.use(express.json());                                       // 2. si el cuerpo es JSON, lo deja en req.body

app.use('/api/salidas', salidas);                              // 3. las rutas

app.use(noEncontrada);                                         // 4. lo que nadie ha contestado
app.use(manejarErrores);                                       // 5. lo que ha fallado: siempre el último

const puerto = Number(process.env.PUERTO ?? 3001);
app.listen(puerto, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}. ¿Hay otro programa en el puerto ${puerto}?`);
    process.exit(1);
  }
  console.log(`API del club en http://127.0.0.1:${puerto}`);
});
```

Léelo como lo recorre una petición, de arriba abajo:

1. `registro` la apunta y la deja pasar.
2. **`express.json()`** es un middleware que trae Express. Si la petición dice `Content-Type: application/json`, lee el cuerpo, lo convierte en un valor de JavaScript y lo deja en `req.body`. Si el cuerpo está mal escrito, lanza el error que `manejarErrores` convierte en `400`.
3. Si la dirección empieza por `/api/salidas`, entra en el enrutador, y ahí alguna ruta contesta.
4. Si ninguna ha contestado, `noEncontrada`.
5. Si algo ha lanzado un error por el camino, `manejarErrores`.

`app.disable('x-powered-by')` quita la cabecera con la que Express se anunciaba. No es un secreto, pero tampoco hay por qué decirlo.

Guarda todo y pide, en el otro terminal:

```
$ curl -i http://127.0.0.1:3001/api/salidas/3
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

La cabecera `X-Powered-By` ya no está. Una ruta que no existe, y un identificador que no es un número:

```
$ curl -i http://127.0.0.1:3001/api/socios
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"error":"Esa ruta no existe"}
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/abc
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

Dos `404`, los dos en JSON y con mensajes distintos: el primero lo contesta `noEncontrada`, y el segundo, `manejarErrores` con el error que lanzó `idDe()`. Ahora la ruta que pide token. Sin él, con uno que no vale y con el bueno:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}'
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
Content-Type: application/json; charset=utf-8

{"error":"Falta el token"}
```

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer no-es-este' -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}'
HTTP/1.1 403 Forbidden
Content-Type: application/json; charset=utf-8

{"error":"Ese token no vale"}
```

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}'
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"recibido":{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}}
```

En la tercera, `recibido` es un objeto con sus cuatro propiedades, y `plazas` es un número: `express.json()` ha hecho su trabajo. Mira qué pasa si se envía el mismo cuerpo sin decir que es JSON:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -d '{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}'
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"recibido":null}
```

`null`. Sin la cabecera `Content-Type: application/json`, `express.json()` no toca el cuerpo y `req.body` no existe. El cuerpo ha llegado al servidor, pero nadie lo ha leído. **Es el fallo más frecuente al probar una API con `curl`**: si tu ruta dice que no le llega nada, mira primero esa cabecera. Y con un JSON a medias:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada",'
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8

{"error":"El cuerpo no es JSON válido"}
```

En el terminal del servidor, `registro` lo ha ido apuntando todo:

```
$ npm start
API del club en http://127.0.0.1:3001
GET /api/salidas/3 → 200
GET /api/socios → 404
GET /api/salidas/abc → 404
GET /api/salidas?dificultad=imposible → 400
POST /api/salidas → 401
POST /api/salidas → 403
POST /api/salidas → 200
POST /api/salidas → 200
POST /api/salidas → 400
```

### 5.5 Dos comprobaciones

**El fallo que no esperabas.** Repite el E13: pon una contraseña equivocada en `BD_CLAVE`, deja que el servidor se reinicie y pide la lista.

```
$ curl -i http://127.0.0.1:3001/api/salidas
HTTP/1.1 500 Internal Server Error
Content-Type: application/json; charset=utf-8

{"error":"Error interno"}
```

```
(en el terminal del servidor)
ERROR ER_ACCESS_DENIED_ERROR Access denied for user 'club'@'localhost' (using password: YES)
GET /api/salidas → 500
```

Quien consume recibe un `500` en JSON y nada más. Tú, en el terminal, tienes el nombre del error y el mensaje de MySQL. Es el reparto correcto. Devuelve la contraseña a su sitio.

**El orden importa.** Este servidor es el tuyo, con el paso 4 puesto delante del 3:

```js
app.use(noEncontrada);                                         // 3. lo que nadie ha contestado… puesto antes de las rutas
app.use('/api/salidas', salidas);                              // 4. las rutas
app.use(manejarErrores);                                       // 5. lo que ha fallado: siempre el último
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/3
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"error":"Esa ruta no existe"}
```

La salida 3 existe, y contesta `404`. `noEncontrada` va antes que las rutas y contesta siempre: las rutas no llegan a ejecutarse. Express no avisa de nada, porque no es un error: ha hecho lo que el fichero dice, en su orden.

**Cómo se comprueba** un middleware: con una petición que tenga que pasar y otra que no, y mirando en el registro que las dos han dejado su línea.

**Ejercicios del apartado 5.**

- **E14.** Escribe un middleware `sinCache`, en su fichero, que añada a todas las respuestas la cabecera `Cache-Control: no-store` y deje pasar la petición. `res.set(nombre, valor)` pone una cabecera. Decide en qué posición de `servidor.mjs` va y por qué. Entrega el fichero, la línea de `servidor.mjs` y un `curl -i` donde se vea la cabecera en un `200` y en un `404`.
- **E15.** En `token.mjs`, borra la línea `next();` del final. Haz una petición con el token bueno, con `curl -m 3`. Entrega lo que contesta `curl` y lo que aparece, o no aparece, en el registro del servidor, y explícalo con el 5.1. Devuelve la línea a su sitio.
- **E16.** Tu API contesta `404` a `DELETE /api/salidas`, porque esa dirección existe pero no admite ese método. HTTP tiene un código más preciso para eso: `405`. Sin programar nada, explica dónde lo contestarías, qué tendría que saber ese código para decidirlo y si crees que compensa. No hay una sola respuesta buena: se valora el razonamiento.

<div style="page-break-before: always;"></div>

## Apartado 6. Crear, cambiar y borrar por la API

Hasta aquí la API solo lee. Faltan cinco filas del contrato, las que escriben. Cada una es una decisión de la UD6 que ya tomaste, con otra envoltura: validar en el servidor, consultas preparadas, que la base de datos tenga la última palabra y que los cambios que van juntos vayan en una transacción. Lo nuevo es **cómo se cuenta el resultado**: con un código de estado.

Antes de empezar, carga otra vez `ud6/datos/crear-bd.sql` como `root`, para partir de las doce salidas.

### 6.1 Crear: `POST`, `201` y `Location`

Una API no tiene formulario que repoblar. Cuando los datos no valen, contesta `422` y dice **qué campo** falla y por qué, para que el programa que consume pueda enseñárselo a su usuario. Añade estas dos funciones a `rutas/salidas.mjs`, debajo de `idDe()`:

```js
// Una fecha del contrato: un texto AAAA-MM-DD que además exista en el calendario
function esFecha(texto) {
  if (typeof texto !== 'string' || !/^\d{4}-\d{2}-\d{2}$/.test(texto)) return false;
  const fecha = new Date(texto);
  return !Number.isNaN(fecha.getTime()) && fecha.toISOString().slice(0, 10) === texto;
}
```

```js
// Valida los datos de una salida que llegan en el cuerpo. Devuelve un objeto con el error de cada campo, vacío si todo va bien
function erroresDeSalida(datos) {
  const errores = {};
  if (typeof datos.nombre !== 'string' || datos.nombre.trim().length < 3 || datos.nombre.length > 80) {
    errores.nombre = 'Entre 3 y 80 letras';
  }
  if (!esFecha(datos.fecha)) {
    errores.fecha = 'Una fecha que exista, con la forma AAAA-MM-DD';
  }
  if (!DIFICULTADES.includes(datos.dificultad)) {
    errores.dificultad = 'Una de: ' + DIFICULTADES.join(', ');
  }
  if (!Number.isInteger(datos.plazas) || datos.plazas < 1 || datos.plazas > 60) {
    errores.plazas = 'Un número entero entre 1 y 60';
  }
  return errores;
}
```

- `erroresDeSalida()` recibe lo que llegó en el cuerpo y devuelve un objeto con un mensaje por cada campo que no vale. Si todo está bien, el objeto queda vacío.
- **Comprueba el tipo de cada dato, no solo su valor.** `typeof datos.nombre !== 'string'` y `Number.isInteger(datos.plazas)` rechazan un número donde va un texto y el texto `"12"` donde va un número. En un formulario todo llegaba como texto y lo convertías tú. En JSON los tipos viajan, y el contrato dice cuál es cada uno.
- `esFecha()` exige la forma del contrato **y que la fecha exista**. Lo segundo no es evidente: JavaScript acepta el 30 de febrero y, sin avisar, lo convierte en el 2 de marzo. Por eso la función crea la fecha con `new Date()`, la vuelve a escribir con `toISOString()` y comprueba que sale el mismo texto que entró. `slice(0, 10)` se queda con los diez primeros caracteres, los del día. Si el texto no es ninguna fecha, `getTime()` da `NaN`.

Y sustituye la ruta `POST` de prueba por la de verdad:

```js
// POST /api/salidas
salidas.post('/', exigirToken, async (req, res) => {
  const datos = req.body ?? {};
  const errores = erroresDeSalida(datos);
  if (Object.keys(errores).length > 0) {
    return res.status(422).json({ error: 'Datos no válidos', campos: errores });
  }
  const [resultado] = await bd.execute(
    'INSERT INTO salidas (nombre, fecha, dificultad, plazas) VALUES (?, ?, ?, ?)',
    [datos.nombre.trim(), datos.fecha, datos.dificultad, datos.plazas],
  );
  const [filas] = await bd.execute(`SELECT ${COLUMNAS} FROM salidas WHERE id = ?`, [resultado.insertId]);
  res.status(201).location(`/api/salidas/${resultado.insertId}`).json(filas[0]);
});
```

- `req.body ?? {}`: si no llegó cuerpo, se valida un objeto vacío, y fallan los cuatro campos.
- `Object.keys(errores).length` cuenta las propiedades del objeto. Si hay alguna, `422`, con el detalle en `campos`.
- El `INSERT` lleva cuatro marcadores. `inscritos` no se envía: la tabla le pone cero.
- `resultado.insertId` es el identificador que MySQL ha dado a la fila nueva. Es el `lastInsertId()` de PDO.
- La respuesta es `201`, con la cabecera `Location` (la dirección del recurso recién creado) y, en el cuerpo, **la salida tal como ha quedado**, leída de la base de datos. Quien la creó no tiene que hacer otra petición para saber su `id`.

Guarda, y prueba primero con unos datos que no valen:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"nombre":"Pi","fecha":"7 de marzo","dificultad":"extrema","plazas":"12"}'
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json; charset=utf-8

{"error":"Datos no válidos","campos":{"nombre":"Entre 3 y 80 letras","fecha":"Una fecha que exista, con la forma AAAA-MM-DD","dificultad":"Una de: baja, media, alta","plazas":"Un número entero entre 1 y 60"}}
```

Los cuatro campos, cada uno con su motivo. `"plazas":"12"` es un texto, y no pasa. Y una fecha con buena forma que no existe:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada","fecha":"2027-02-30","dificultad":"alta","plazas":12}'
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json; charset=utf-8

{"error":"Datos no válidos","campos":{"fecha":"Una fecha que exista, con la forma AAAA-MM-DD"}}
```

Ahora, bien:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}'
HTTP/1.1 201 Created
Location: /api/salidas/13
Content-Type: application/json; charset=utf-8

{"id":13,"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12,"inscritos":0}
```

Sigue la dirección de `Location`:

```
$ curl -i http://127.0.0.1:3001/api/salidas/13
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"id":13,"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12,"inscritos":0}
```

**El error típico** al crear es contestar `200` con un «creado» en el cuerpo. El programa que consume tendría que leer una frase para saber qué ha pasado. Con `201` y `Location` lo sabe sin leer nada.

### 6.2 Cambiar, y traducir lo que dice la base de datos

Para cambiar las plazas de una salida, `PATCH`: se envía solo lo que cambia.

```js
// PATCH /api/salidas/3   con   { "plazas": 18 }
salidas.patch('/:id', exigirToken, async (req, res) => {
  const id = idDe(req.params.id);
  const plazas = req.body?.plazas;
  if (!Number.isInteger(plazas) || plazas < 1 || plazas > 60) {
    return res.status(422).json({ error: 'Datos no válidos', campos: { plazas: 'Un número entero entre 1 y 60' } });
  }
  const [filas] = await bd.execute('SELECT id FROM salidas WHERE id = ?', [id]);
  if (filas.length === 0) throw new ErrorDeApi(404, 'Esa salida no existe');
  await bd.execute('UPDATE salidas SET plazas = ? WHERE id = ?', [plazas, id]);   // si baja de los inscritos, MySQL da el 3819
  const [despues] = await bd.execute(`SELECT ${COLUMNAS} FROM salidas WHERE id = ?`, [id]);
  res.json(despues[0]);
});
```

- `req.body?.plazas` lee `plazas` solo si hay cuerpo ([guía, apartado 5](../recursos/javascript-servidor-desde-cero.md#objetos)).
- Antes de cambiar nada se comprueba que la salida existe: si no, `404`.
- El `UPDATE` no comprueba que las plazas nuevas alcancen para los inscritos. No hace falta: la tabla tiene la restricción `ck_salidas_inscritos`, y si no se cumple, MySQL rechaza el cambio con el error 3819. Es la segunda línea de defensa de la UD6.

Ese error, tal como está `manejarErrores`, acabaría en un `500`. Pero no es un fallo del servidor: es una petición que choca con los datos, un `409`. Añade a `middlewares/errores.mjs`, encima de `manejarErrores`, esta tabla:

```js
// Los números de MySQL que esta API sabe traducir
const DE_MYSQL = {
  1062: [409, 'Ya existe'],
  1451: [409, 'No se puede borrar: hay datos que dependen de este'],
  3819: [409, 'Ese cambio rompe una regla de los datos'],
};
```

Y un caso más dentro de `manejarErrores`, que queda así:

```js
// Cuatro parámetros: así sabe Express que este middleware es el de los errores
export function manejarErrores(error, req, res, next) {
  if (error instanceof ErrorDeApi) {
    return res.status(error.estado).json({ error: error.message });
  }
  if (error.type === 'entity.parse.failed') {
    return res.status(400).json({ error: 'El cuerpo no es JSON válido' });
  }
  if (DE_MYSQL[error.errno]) {
    const [estado, mensaje] = DE_MYSQL[error.errno];
    return res.status(estado).json({ error: mensaje });
  }
  console.error('ERROR', error.code ?? error.name, error.message);     // la traza se queda en el servidor
  res.status(500).json({ error: 'Error interno' });
}
```

`error.errno` es el número del error de MySQL, el mismo que leías en `errorInfo[1]` con PDO. Si está en la tabla, se contesta con el código y la frase que le tocan. Los tres números los conoces de la UD6: 1062, una fila repetida; 1451, borrar algo que otros usan; 3819, una restricción que no se cumple.

```
$ curl -i -X PATCH http://127.0.0.1:3001/api/salidas/3 -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"plazas":18}'
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":18,"inscritos":9}
```

```
$ curl -i -X PATCH http://127.0.0.1:3001/api/salidas/3 -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"plazas":5}'
HTTP/1.1 409 Conflict
Content-Type: application/json; charset=utf-8

{"error":"Ese cambio rompe una regla de los datos"}
```

La salida 3 tiene 9 inscritos. Con 18 plazas, bien. Con 5, `409`: ha sido MySQL quien ha dicho que no, y tu API lo ha traducido. Las otras dos maneras de que no funcione:

```
$ curl -i -X PATCH http://127.0.0.1:3001/api/salidas/3 -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"plazas":"muchas"}'
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json; charset=utf-8

{"error":"Datos no válidos","campos":{"plazas":"Un número entero entre 1 y 60"}}
```

```
$ curl -i -X PATCH http://127.0.0.1:3001/api/salidas/99 -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"plazas":18}'
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

**El error típico** es contestar `500` a todo lo que venga de la base de datos. Un `500` le dice a quien consume «es culpa mía, vuelve a intentarlo». Si el problema es que la salida está llena, puede repetir mil veces y fallará mil.

### 6.3 Apuntarse: dos escrituras que van juntas

Apuntar a alguien a una salida son dos cambios: ocupar una plaza (`inscritos + 1`) y guardar la fila en `inscripciones`. En la UD6 viste qué pasa si se hacen sueltos. Aquí pasa igual. Crea `ud7/consultas/a-medias.mjs`:

```js
// consultas/a-medias.mjs — apuntar a alguien con dos escrituras sueltas, sin transacción
import { bd } from '../bd.mjs';

const [salida, usuario] = [Number(process.argv[2]), process.argv[3]];

const [plaza] = await bd.execute('UPDATE salidas SET inscritos = inscritos + 1 WHERE id = ? AND inscritos < plazas', [salida]);
console.log('Primera escritura:', plaza.affectedRows, 'plaza ocupada');

const [fila] = await bd.execute('INSERT INTO inscripciones (salida_id, usuario_id) SELECT ?, id FROM usuarios WHERE usuario = ?', [salida, usuario]);
console.log('Segunda escritura:', fila.affectedRows, 'filas en inscripciones');

const [[como]] = await bd.execute('SELECT inscritos, (SELECT COUNT(*) FROM inscripciones WHERE salida_id = ?) AS filas FROM salidas WHERE id = ?', [salida, salida]);
console.log('Queda así:', como);

await bd.end();
```

`affectedRows` es el número de filas que ha cambiado la sentencia: el `rowCount()` de PDO. Apunta a la salida 3 a alguien que no existe:

```
$ node --env-file=.env consultas/a-medias.mjs 3 nadie
Primera escritura: 1 plaza ocupada
Segunda escritura: 0 filas en inscripciones
Queda así: { inscritos: 10, filas: 0 }
```

La plaza está ocupada y no hay nadie apuntado: 10 inscritos y ninguna fila. Los datos han dejado de ser verdad. **Vuelve a cargar `crear-bd.sql`** antes de seguir; la salida que creaste en el 6.1 desaparece con ello.

La solución es la de la UD6, una **transacción**, con una diferencia que es de Node. `bd` es un grupo de conexiones, y cada `bd.execute()` puede salir por una conexión distinta. Una transacción vive en una sola. Hay que **pedirle una al grupo, usarla para todo y devolverla**. Añade a `rutas/salidas.mjs`:

```js
// GET /api/salidas/3/inscripciones
salidas.get('/:id/inscripciones', async (req, res) => {
  const id = idDe(req.params.id);
  const [filas] = await bd.execute('SELECT id FROM salidas WHERE id = ?', [id]);
  if (filas.length === 0) throw new ErrorDeApi(404, 'Esa salida no existe');
  const [datos] = await bd.execute(
    `SELECT u.usuario, u.nombre, i.apuntado_el
     FROM inscripciones i JOIN usuarios u ON u.id = i.usuario_id
     WHERE i.salida_id = ? ORDER BY i.apuntado_el, u.usuario`,
    [id],
  );
  res.json({ total: datos.length, datos });
});
```

```js
// POST /api/salidas/3/inscripciones   con   { "usuario": "lucia.ramos" }
// Dos escrituras que van juntas: ocupar la plaza y guardar la fila. O las dos, o ninguna.
salidas.post('/:id/inscripciones', exigirToken, async (req, res) => {
  const id = idDe(req.params.id);
  const usuario = req.body?.usuario;
  if (typeof usuario !== 'string' || usuario === '') {
    return res.status(422).json({ error: 'Datos no válidos', campos: { usuario: 'El nombre de la cuenta' } });
  }
  const [filas] = await bd.execute('SELECT id FROM salidas WHERE id = ?', [id]);
  if (filas.length === 0) throw new ErrorDeApi(404, 'Esa salida no existe');

  const conexion = await bd.getConnection();           // una conexión para las dos escrituras
  try {
    await conexion.beginTransaction();
    const [plaza] = await conexion.execute(
      'UPDATE salidas SET inscritos = inscritos + 1 WHERE id = ? AND inscritos < plazas', [id]);
    if (plaza.affectedRows === 0) throw new ErrorDeApi(409, 'La salida está completa');
    const [fila] = await conexion.execute(
      'INSERT INTO inscripciones (salida_id, usuario_id) SELECT ?, id FROM usuarios WHERE usuario = ?', [id, usuario]);
    if (fila.affectedRows === 0) throw new ErrorDeApi(422, 'No hay ninguna cuenta con ese nombre');
    await conexion.commit();
  } catch (error) {
    await conexion.rollback();
    if (error.errno === 1062) throw new ErrorDeApi(409, 'Esa persona ya está apuntada');
    throw error;
  } finally {
    conexion.release();                                // siempre vuelve al grupo
  }
  res.status(201).location(`/api/salidas/${id}/inscripciones/${usuario}`).json({ salida_id: id, usuario });
});
```

La primera ruta es una lectura con un `JOIN`, sin nada nuevo. La segunda:

- `await bd.getConnection()` pide una conexión al grupo. Desde ahí, las sentencias se lanzan con `conexion.execute()`, no con `bd.execute()`.
- `beginTransaction()`, `commit()` y `rollback()` son los de PDO, con `await` delante.
- Las dos sentencias son las del apartado 8 de la UD6. La primera ocupa la plaza **solo si queda alguna**: si no cambia ninguna fila, la salida está completa, `409`. La segunda guarda la fila buscando el usuario por su nombre: si no inserta ninguna, ese usuario no existe, `422`.
- Los dos `throw` saltan al `catch`, que **deshace** lo hecho y vuelve a lanzar el error para que lo conteste `manejarErrores`. Antes mira un caso: el 1062 significa aquí que esa persona ya estaba apuntada, y se cambia por un `409` con una frase más clara que «Ya existe».
- **`finally` devuelve la conexión al grupo, pase lo que pase** ([guía, apartado 8](../recursos/javascript-servidor-desde-cero.md#errores)). Si no se devuelve, el grupo se queda con una menos. A la quinta petición que falle, no quedará ninguna y la API dejará de contestar.

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas/3/inscripciones -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"usuario":"lucia.ramos"}'
HTTP/1.1 201 Created
Location: /api/salidas/3/inscripciones/lucia.ramos
Content-Type: application/json; charset=utf-8

{"salida_id":3,"usuario":"lucia.ramos"}
```

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas/3/inscripciones -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"usuario":"lucia.ramos"}'
HTTP/1.1 409 Conflict
Content-Type: application/json; charset=utf-8

{"error":"Esa persona ya está apuntada"}
```

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas/2/inscripciones -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"usuario":"lucia.ramos"}'
HTTP/1.1 409 Conflict
Content-Type: application/json; charset=utf-8

{"error":"La salida está completa"}
```

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas/3/inscripciones -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"usuario":"nadie"}'
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json; charset=utf-8

{"error":"No hay ninguna cuenta con ese nombre"}
```

Un `201` y tres maneras de que no: ya estaba, no quedan plazas y no existe. La última es la del guion de antes. Mira cómo ha quedado la salida:

```
$ curl -i http://127.0.0.1:3001/api/salidas/3
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":10}
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/3/inscripciones
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"total":1,"datos":[{"usuario":"lucia.ramos","nombre":"Lucía Ramos","apuntado_el":"(la fecha y la hora de tu petición)"}]}
```

Diez inscritos, y una persona apuntada. Los tres intentos fallidos no han dejado nada: la plaza que ocupó el de `nadie` se deshizo.

**Una base de datos, dos consumidores.** Abre ahora tu web de la UD6, en `http://localhost:3000/salidas/3`, y entra como `lucia.ramos`. La encontrarás apuntada, y con una plaza menos. Lo ha hecho la API, y lo pinta PHP: las dos trabajan sobre las mismas tablas.

### 6.4 Borrar

```js
// DELETE /api/salidas/3
salidas.delete('/:id', exigirToken, async (req, res) => {
  const id = idDe(req.params.id);
  const [resultado] = await bd.execute('DELETE FROM salidas WHERE id = ?', [id]);   // con inscripciones, MySQL da el 1451
  if (resultado.affectedRows === 0) throw new ErrorDeApi(404, 'Esa salida no existe');
  res.status(204).end();
});
```

- No se comprueba antes si la salida existe. Se borra, y `affectedRows` dice si había algo: si no ha borrado ninguna fila, `404`.
- `res.status(204).end()` contesta sin cuerpo. `end()` cierra la respuesta sin enviar nada.
- Si la salida tiene inscripciones, la clave ajena lo impide: MySQL da el 1451, y la tabla del 6.2 lo traduce.

La salida 3 tiene una inscripción:

```
$ curl -i -X DELETE http://127.0.0.1:3001/api/salidas/3 -H 'Authorization: Bearer un-token-inventado'
HTTP/1.1 409 Conflict
Content-Type: application/json; charset=utf-8

{"error":"No se puede borrar: hay datos que dependen de este"}
```

Crea otra vez la del 6.1, que no tiene ninguna, y bórrala dos veces:

```
$ curl -i -X POST http://127.0.0.1:3001/api/salidas -H 'Authorization: Bearer un-token-inventado' -H 'Content-Type: application/json' -d '{"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12}'
HTTP/1.1 201 Created
Location: /api/salidas/13
Content-Type: application/json; charset=utf-8

{"id":13,"nombre":"Pico Collarada","fecha":"2027-03-07","dificultad":"alta","plazas":12,"inscritos":0}
```

```
$ curl -i -X DELETE http://127.0.0.1:3001/api/salidas/13 -H 'Authorization: Bearer un-token-inventado'
HTTP/1.1 204 No Content
```

```
$ curl -i -X DELETE http://127.0.0.1:3001/api/salidas/13 -H 'Authorization: Bearer un-token-inventado'
HTTP/1.1 404 Not Found
Content-Type: application/json; charset=utf-8

{"error":"Esa salida no existe"}
```

Vuelve a ser la 13: al recargar la base de datos, la cuenta de identificadores empezó de nuevo. No te fíes de eso en un programa. El identificador de lo que creas se lee siempre de la respuesta, en `Location` o en el cuerpo; un `INSERT` que falla también gasta un número.

**Cómo se comprueba** una ruta que escribe: con la petición buena, con cada una de las que no deben pasar y, después de todas, **leyendo cómo han quedado los datos**. Que conteste `409` no basta: hay que ver que no ha cambiado nada.

**Ejercicios del apartado 6.**

- **E17.** Pide a tu API, una por una: crear una salida sin la cabecera `Content-Type`; crearla con fecha `2027-04-31`; cambiar las plazas de la salida 2 a 20; y borrar la salida 2. Antes de lanzar cada una, escribe qué código esperas y qué pieza del código lo decide. Entrega la predicción y la respuesta de cada una.
- **E18.** Añade al contrato y a la API `PUT /api/salidas/:id`, que sustituye la salida entera: recibe los cuatro campos, como al crear, y los valida igual. Decide qué pasa con `inscritos` y qué contesta si las plazas nuevas no alcanzan. Entrega la ruta y cuatro peticiones: una buena, una con un campo de menos, una contra una salida que no existe y una que choque con los inscritos.
- **E19.** Falta una fila del contrato: `DELETE /api/salidas/:id/inscripciones/:usuario`, la baja. Prográmala. Son dos escrituras que van juntas, y contesta `204` si esa persona estaba apuntada y `404` si no. Entrega la ruta y tres peticiones seguidas: la baja de `lucia.ramos` de la salida 3, la misma otra vez, y la ficha de la salida 3, donde se vea que ha recuperado su plaza.

<div style="page-break-before: always;"></div>

## Apartado 7. Verificar el servicio: a mano y con pruebas que se repiten

Llevas tres apartados verificando: cada `curl -i` de estos apuntes es una comprobación. El RA7 lo pide con todas las letras, «verificando su funcionamiento», y verificar un servicio tiene dos partes. Una la haces tú mirando. La otra la hace un programa, las veces que haga falta.

### 7.1 A mano: qué se mira

De cada respuesta se miran **tres cosas**, y por este orden: el código de estado, la cabecera `Content-Type` y el cuerpo. Quien solo mira el cuerpo da por buena una API que contesta `200` a todo.

Para una ruta que lee basta la petición. Para una que escribe hacen falta tres: cómo estaban los datos, la petición y cómo han quedado. Y de cada ruta se prueba el caso bueno **y todos los que el contrato dice que no deben pasar**: cada código de la columna «Códigos» es una petición que tienes que saber provocar.

Cuando ya sabes lo que buscas, `curl` puede enseñar solo eso:

```
$ curl -s -o /dev/null -w '%{http_code} %{content_type}\n' http://127.0.0.1:3001/api/salidas/99
404 application/json; charset=utf-8
```

`-s` calla el progreso, `-o /dev/null` tira el cuerpo y `-w` escribe lo que le pidas: aquí, el código y el tipo de contenido.

**El límite** de verificar a mano es que no se repite. Cambias una línea en `manejarErrores` y habría que volver a lanzar, una por una, las casi cuarenta peticiones de los apartados 4 a 6, y comparar cada respuesta de memoria. Nadie lo hace. Y lo que no se vuelve a probar es lo que se rompe sin que nadie lo vea.

### 7.2 Pruebas que se repiten solas

Una **prueba automática** es un programa que hace la petición por ti y comprueba la respuesta. Node trae lo necesario: un ejecutor de pruebas y una librería de comprobaciones. Y las peticiones se hacen con `fetch` ([guía, apartado 10](../recursos/javascript-servidor-desde-cero.md#fetch)). No hay que instalar nada.

Crea `ud7/pruebas/api.test.mjs`. El nombre importa: Node busca los ficheros que terminan en `.test.mjs`.

```js
// pruebas/api.test.mjs — verifica la API desde fuera, con peticiones de verdad. Se lanza con: npm test
// La API tiene que estar en marcha en otro terminal. No deja rastro: lo que crea, lo borra.
import { test } from 'node:test';
import assert from 'node:assert/strict';

const API = `http://127.0.0.1:${process.env.PUERTO ?? 3001}`;
const conToken = { 'Content-Type': 'application/json', Authorization: `Bearer ${process.env.API_TOKEN}` };

// Cómo están los datos: se pide antes y después de las pruebas que escriben
async function recuento() {
  const lista = await (await fetch(`${API}/api/salidas`)).json();
  const tercera = await (await fetch(`${API}/api/salidas/3`)).json();
  const apuntados = await (await fetch(`${API}/api/salidas/3/inscripciones`)).json();
  return { salidas: lista.total, inscritos: tercera.inscritos, apuntados: apuntados.total };
}

test('la lista contesta 200, en JSON y con su total', async () => {
  const respuesta = await fetch(`${API}/api/salidas`);
  assert.equal(respuesta.status, 200);
  assert.match(respuesta.headers.get('content-type'), /^application\/json/);
  const cuerpo = await respuesta.json();
  assert.equal(cuerpo.datos.length, Math.min(cuerpo.total, cuerpo.por_pagina));
});

test('el filtro solo trae lo que se pide', async () => {
  const cuerpo = await (await fetch(`${API}/api/salidas?dificultad=alta`)).json();
  assert.ok(cuerpo.datos.length > 0);
  assert.ok(cuerpo.datos.every((salida) => salida.dificultad === 'alta'));
});

test('la fecha llega como texto, con su día', async () => {
  const salida = await (await fetch(`${API}/api/salidas/3`)).json();
  assert.equal(salida.fecha, '2026-10-18');
});

test('lo que no existe contesta 404, en JSON', async () => {
  for (const ruta of ['/api/salidas/999999', '/api/salidas/abc', '/api/socios']) {
    const respuesta = await fetch(`${API}${ruta}`);
    assert.equal(respuesta.status, 404, ruta);
    assert.match(respuesta.headers.get('content-type'), /^application\/json/, ruta);
  }
});

test('un filtro que no existe contesta 400', async () => {
  assert.equal((await fetch(`${API}/api/salidas?dificultad=imposible`)).status, 400);
});

test('sin token no se crea nada', async () => {
  const antes = await recuento();
  const respuesta = await fetch(`${API}/api/salidas`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ nombre: 'Salida de las pruebas', fecha: '2027-03-07', dificultad: 'baja', plazas: 10 }),
  });
  assert.equal(respuesta.status, 401);
  assert.deepEqual(await recuento(), antes);
});

test('unos datos imposibles contestan 422 y dicen qué campo', async () => {
  const respuesta = await fetch(`${API}/api/salidas`, {
    method: 'POST', headers: conToken,
    body: JSON.stringify({ nombre: 'Salida de las pruebas', fecha: '2027-03-07', dificultad: 'extrema', plazas: 10 }),
  });
  assert.equal(respuesta.status, 422);
  assert.ok('dificultad' in (await respuesta.json()).campos);
});

test('no se apunta a quien no existe, ni a una salida completa', async () => {
  const antes = await recuento();
  const apuntar = (salida, usuario) => fetch(`${API}/api/salidas/${salida}/inscripciones`, {
    method: 'POST', headers: conToken, body: JSON.stringify({ usuario }),
  });
  assert.equal((await apuntar(3, 'nadie')).status, 422);
  assert.equal((await apuntar(2, 'lucia.ramos')).status, 409);
  assert.deepEqual(await recuento(), antes);
});

test('crear, cambiar y borrar: todo vuelve a su sitio', async () => {
  const antes = await recuento();
  const creada = await fetch(`${API}/api/salidas`, {
    method: 'POST', headers: conToken,
    body: JSON.stringify({ nombre: 'Salida de las pruebas', fecha: '2027-03-07', dificultad: 'baja', plazas: 10 }),
  });
  assert.equal(creada.status, 201);
  const direccion = creada.headers.get('location');
  assert.match(direccion, /^\/api\/salidas\/\d+$/);

  const cambiada = await fetch(`${API}${direccion}`, { method: 'PATCH', headers: conToken, body: JSON.stringify({ plazas: 12 }) });
  assert.equal(cambiada.status, 200);
  assert.equal((await cambiada.json()).plazas, 12);

  assert.equal((await fetch(`${API}${direccion}`, { method: 'DELETE', headers: conToken })).status, 204);
  assert.equal((await fetch(`${API}${direccion}`)).status, 404);
  assert.deepEqual(await recuento(), antes);
});
```

Es largo, y se lee por piezas que se repiten:

- `import { test } from 'node:test';` trae el ejecutor, e `import assert from 'node:assert/strict';`, las comprobaciones. Los dos vienen con Node.
- `test('nombre', async () => { … })` declara una prueba: una frase que dice **qué tiene que cumplirse** y una función que lo comprueba. Si la función termina sin errores, la prueba pasa. Si lanza uno, falla.
- Las funciones de `assert` lanzan ese error cuando algo no es lo esperado. `assert.equal(a, b)` exige que sean iguales. `assert.match(texto, expresión)`, que el texto encaje con una expresión regular. `assert.ok(valor)`, que sea verdadero. `assert.deepEqual(a, b)` compara dos objetos propiedad a propiedad.
- `conToken` son las cabeceras de una petición que escribe. El token no está en el fichero: se lee de `process.env`.
- `await (await fetch(…)).json()` son las dos esperas de `fetch` en una línea: la de la respuesta y la de su cuerpo.
- `every()` es un método de las listas: da verdadero si todos los elementos cumplen la condición.
- En el segundo argumento de `fetch` van el método, las cabeceras y el cuerpo, que hay que convertir a texto con `JSON.stringify()`.

Fíjate en lo que comprueban. Cinco pruebas son de lectura, y dos de ellas piden algo que no existe. Tres son de cosas que **no deben poder hacerse**: crear sin token, crear con datos imposibles y apuntar a quien no se puede. Y la última recorre un ciclo entero: crea una salida, la cambia, la borra y comprueba que ya no está.

Las pruebas hablan con la API como cualquier otro cliente. **Tiene que estar en marcha**, en su terminal. En el otro:

```
$ npm test
✔ la lista contesta 200, en JSON y con su total
✔ el filtro solo trae lo que se pide
✔ la fecha llega como texto, con su día
✔ lo que no existe contesta 404, en JSON
✔ un filtro que no existe contesta 400
✔ sin token no se crea nada
✔ unos datos imposibles contestan 422 y dicen qué campo
✔ no se apunta a quien no existe, ni a una salida completa
✔ crear, cambiar y borrar: todo vuelve a su sitio
ℹ tests 9
ℹ pass 9
ℹ fail 0
```

`npm test` lanza la orden que tu `package.json` tiene apuntada con ese nombre: `node --env-file=.env --test --test-reporter=spec`. `--test` busca los ficheros de pruebas y los ejecuta. `--test-reporter=spec` elige el formato de la salida, para que sea el mismo en cualquier versión de Node. Tu salida lleva, detrás de cada línea, lo que ha tardado, y algunas líneas más de resumen.

Nueve pruebas, nueve aciertos. Si el servidor está parado, no hay a quién preguntar, y fallan todas:

```
$ npm test
ℹ tests 9
ℹ pass 0
ℹ fail 9
ECONNREFUSED
```

Es el `ECONNREFUSED` de la guía. Antes de buscar un fallo en tu código, mira si la API está en marcha.

### 7.3 Pruebas que no dejan rastro

Una prueba que escribe en la base de datos **cambia los datos con los que se ejecutará la siguiente vez**. Si no lo cuidas, pasa hoy y falla mañana, sin que nadie haya tocado el código. Crea `ud7/contraejemplos/rastro.test.mjs`:

```js
// contraejemplos/rastro.test.mjs — una prueba que crea una salida y no la borra
import { test } from 'node:test';
import assert from 'node:assert/strict';

const API = `http://127.0.0.1:${process.env.PUERTO ?? 3001}`;
const conToken = { 'Content-Type': 'application/json', Authorization: `Bearer ${process.env.API_TOKEN}` };

test('al crear una salida, el club tiene trece', async () => {
  await fetch(`${API}/api/salidas`, {
    method: 'POST', headers: conToken,
    body: JSON.stringify({ nombre: 'Salida de las pruebas', fecha: '2027-03-07', dificultad: 'baja', plazas: 10 }),
  });
  const lista = await (await fetch(`${API}/api/salidas`)).json();
  assert.equal(lista.total, 13);
});
```

Parece razonable: el club tiene doce salidas, creo una y compruebo que hay trece. Ejecútala dos veces, ella sola:

```
$ node --env-file=.env --test --test-reporter=spec contraejemplos/rastro.test.mjs
✔ al crear una salida, el club tiene trece
ℹ tests 1
ℹ pass 1
ℹ fail 0
```

```
$ node --env-file=.env --test --test-reporter=spec contraejemplos/rastro.test.mjs
✖ al crear una salida, el club tiene trece
ℹ tests 1
ℹ pass 0
ℹ fail 1
✖ failing tests:
  14 !== 13
```

La primera vez pasa. La segunda falla: `14 !== 13`. La salida de la primera pasada sigue ahí. La prueba no comprueba la API: comprueba **cuántas veces se ha ejecutado**. Borra la carpeta `contraejemplos/` y vuelve a cargar `crear-bd.sql`.

Tu fichero de pruebas evita esto con dos costumbres, y las dos están en su última prueba:

- **Lo que crea, lo borra.** Y la dirección de lo que ha creado la lee de `Location`, no la supone.
- **No cuenta filas a ojo.** `recuento()` pide cómo están los datos antes de empezar, y al final se comprueba que están **igual que antes**, sea cual sea ese número. Por eso tus pruebas pasan aunque `lucia.ramos` siga apuntada a la salida 3 desde el apartado 6.

**Cómo se comprueba** que unas pruebas no dejan rastro: se lanzan dos veces seguidas y se mira que dan lo mismo.

**El error típico** con las pruebas automáticas es probar solo lo que funciona. Una API que contestara `200` a todo pasaría esas pruebas. Las que valen son las que piden algo que **no debe** pasar y comprueban que no pasa: de las nueve, cinco miran un código de error.

**Ejercicios del apartado 7.**

- **E20.** Añade dos pruebas a tu fichero: que la página 3 de la lista trae menos salidas que `por_pagina`, y que un token que no vale contesta `403` y no cambia nada. Entrega las dos pruebas y la salida de `npm test`, lanzado dos veces.
- **E21.** En `manejarErrores`, cambia el `400` del JSON mal escrito por un `200` y lanza las pruebas. Ninguna falla. Escribe la prueba que lo habría cazado, comprueba que falla con el cambio y que pasa al deshacerlo. Entrega la prueba y las dos salidas. Después explica, en dos líneas, qué te dice esto sobre unas pruebas que pasan todas.

<div style="page-break-before: always;"></div>

## Apartado 8. Consumir el servicio: una página, un guion y otra aplicación

Un servicio web existe para que lo use otro programa. Llevas toda la unidad consumiéndolo con `curl`, que es un cliente de pruebas. Este apartado lo consume como lo harán sus clientes de verdad: una página en el navegador, un programa de Node y una aplicación de PHP. Los tres hacen lo mismo, y es lo que pide el criterio: una petición HTTP, mirar el código de estado y convertir el JSON en datos de su lenguaje.

### 8.1 Una página que pinta lo que la API contesta

La página no la genera el servidor, como en PHP. Es un fichero HTML fijo, con un guion de JavaScript que **se ejecuta en el navegador**, pide los datos a la API y construye la lista. Crea la carpeta `ud7/publico/` con estos dos ficheros:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <title>Calendario del club, desde la API</title>
</head>
<body>
  <h1>Calendario del Club de Montaña Os Ibones</h1>
  <p>
    <label for="dificultad">Dificultad</label>
    <select id="dificultad">
      <option value="">Todas</option>
      <option value="baja">Baja</option>
      <option value="media">Media</option>
      <option value="alta">Alta</option>
    </select>
  </p>
  <p id="aviso" role="status"></p>
  <ul id="lista"></ul>
  <script type="module" src="calendario.js"></script>
</body>
</html>
```

```js
// publico/calendario.js — se ejecuta en el navegador: pide las salidas a la API y las pinta
const lista = document.querySelector('#lista');
const aviso = document.querySelector('#aviso');
const desplegable = document.querySelector('#dificultad');

async function pintar() {
  const filtro = desplegable.value ? `?dificultad=${encodeURIComponent(desplegable.value)}` : '';
  aviso.textContent = 'Cargando…';
  lista.replaceChildren();
  try {
    const respuesta = await fetch(`/api/salidas${filtro}`);
    const cuerpo = await respuesta.json();
    if (!respuesta.ok) {                                  // fetch no falla con un 400 o un 500: hay que mirarlo
      aviso.textContent = `La API ha contestado ${respuesta.status}: ${cuerpo.error}`;
      return;
    }
    for (const salida of cuerpo.datos) {
      const elemento = document.createElement('li');
      elemento.textContent = `${salida.fecha} · ${salida.nombre} · ${salida.plazas - salida.inscritos} plazas libres`;
      lista.append(elemento);                             // textContent: lo que llega se pinta como texto, nunca como HTML
    }
    aviso.textContent = `${cuerpo.datos.length} de ${cuerpo.total} salidas`;
  } catch (error) {
    aviso.textContent = 'No se ha podido hablar con la API. ¿Está en marcha?';
  }
}

desplegable.addEventListener('change', pintar);
pintar();
```

El HTML solo tiene los huecos: un desplegable, un párrafo para los avisos y una lista vacía. La línea `<link rel="icon" href="data:,">` dice que la página no tiene icono: sin ella, el navegador pediría `/favicon.ico` por su cuenta y verías un `404` de más en el registro y en la consola. El guion rellena los huecos:

- `document.querySelector('#lista')` busca en la página el elemento con ese identificador. `document` es la página: existe en el navegador, no en Node. Es lo único de este fichero que no has usado ya.
- `fetch('/api/salidas…')` es el mismo `fetch` de tus pruebas ([guía, apartado 10](../recursos/javascript-servidor-desde-cero.md#fetch)). La dirección no lleva servidor delante: el navegador la completa con el de la propia página.
- **`if (!respuesta.ok)`**: `fetch` no falla con un `400` ni con un `500`. Si no lo miras, el guion intentaría recorrer `cuerpo.datos`, que en un error no existe.
- `document.createElement('li')` crea un elemento, `textContent` le pone su texto y `append()` lo cuelga de la lista. `replaceChildren()`, sin argumentos, la vacía antes.
- El `catch` recoge el único caso en que `fetch` sí lanza un error: que nadie conteste.
- `addEventListener('change', pintar)` vuelve a pintar cada vez que cambia el desplegable. Y la última línea pinta al cargar.

Para que el navegador pueda pedir esos dos ficheros, alguien tiene que servirlos. Express trae un middleware para eso. Añade a `servidor.mjs`, detrás de `express.json()`:

```js
app.use(express.static('publico'));                            // la página que consume la API
```

`express.static('publico')` contesta con el fichero de esa carpeta que coincida con la dirección pedida, y con `index.html` si se pide `/`. Si no hay ninguno, llama a `next()` y la petición sigue hacia las rutas.

```
$ curl -s -o /dev/null -w '%{http_code} %{content_type}\n' http://127.0.0.1:3001/calendario.js
200 text/javascript; charset=utf-8
```

Abre `http://127.0.0.1:3001/` en Chrome. Verás las cinco primeras salidas y, al elegir una dificultad, solo las suyas. Abre las herramientas (`F12`), pestaña **Red**, y cambia el desplegable: cada cambio es una petición a `/api/salidas?dificultad=…`, con su `200` y su JSON. Es tu API, consumida por un programa que no es `curl`.

**El error típico** es pintar lo que llega de la API con `innerHTML`, que interpreta el texto como HTML. Si alguien crea una salida cuyo nombre lleva etiquetas, el navegador las ejecuta. Es el mismo problema que resolvías con `e()` en las vistas de PHP, y aquí la defensa se llama `textContent`: lo que recibe se pinta como texto, siempre.

### 8.2 Otro origen: por qué el navegador se niega

La página anterior la sirve la propia API. Pero el caso normal es otro: la página está en un sitio y la API en otro. Pruébalo con tu web del club. Crea en `ud6/publico/` este fichero, `desde-otro-origen.html`:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <link rel="icon" href="data:,">
  <title>La API, pedida desde otro origen</title>
</head>
<body>
  <h1>Salidas, pedidas desde la web del puerto 3000</h1>
  <p id="aviso">Pidiendo…</p>
  <script>
    fetch('http://127.0.0.1:3001/api/salidas')
      .then((respuesta) => respuesta.json())
      .then((cuerpo) => { document.querySelector('#aviso').textContent = `La API ha contestado ${cuerpo.total} salidas`; })
      .catch(() => { document.querySelector('#aviso').textContent = 'El navegador no me deja leer la respuesta'; });
  </script>
</body>
</html>
```

Ábrelo en `http://localhost:3000/desde-otro-origen.html`, con las dos aplicaciones en marcha. La página dice que el navegador no le deja leer la respuesta. En la consola de las herramientas hay un error que nombra la causa: **CORS**. Y en el registro de tu API, la petición está apuntada con su `200`. La API ha contestado. Quien se ha negado a entregar la respuesta es el navegador.

Un **origen** es la suma de protocolo, servidor y puerto. `http://localhost:3000` y `http://127.0.0.1:3001` son dos orígenes distintos. Los navegadores aplican una norma de seguridad: el JavaScript de una página **solo puede leer respuestas de su mismo origen**, salvo que el otro servidor diga expresamente que lo permite. Sin ella, cualquier página que visitaras podría pedir datos, con tus cookies, a tu banco o a tu correo.

El permiso se da con una cabecera en la respuesta. Hoy tu API no la pone. `curl` puede hacer de navegador enviando la cabecera `Origin`:

```
$ curl -i http://127.0.0.1:3001/api/salidas/3 -H 'Origin: http://localhost:3000'
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

La respuesta llega entera, porque `curl` no aplica esa norma: es cosa de los navegadores. Lo que falta es la cabecera que un navegador buscaría. La pone un middleware. Crea `ud7/middlewares/cors.mjs`:

```js
// middlewares/cors.mjs — deja que las páginas de los orígenes de la lista lean las respuestas de esta API
const PERMITIDOS = ['http://localhost:3000', 'http://127.0.0.1:3000'];

export function cors(req, res, next) {
  const origen = req.get('Origin');
  if (PERMITIDOS.includes(origen)) {
    res.set('Access-Control-Allow-Origin', origen);
    res.set('Access-Control-Allow-Methods', 'GET, POST, PATCH, DELETE');
    res.set('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  }
  if (req.method === 'OPTIONS') {
    return res.status(204).end();                     // la pregunta previa del navegador: se contesta sin cuerpo
  }
  next();
}
```

- `PERMITIDOS` es la lista de orígenes a los que dejas leer tu API: tu web del club, con sus dos nombres.
- Si la petición viene de uno de ellos, la respuesta lleva `Access-Control-Allow-Origin` con ese origen. Es el permiso. Las otras dos cabeceras dicen qué métodos y qué cabeceras puede usar esa página.
- Antes de un `POST` con JSON o con token, el navegador hace por su cuenta una **pregunta previa**: una petición `OPTIONS` a la misma dirección, para saber si le van a dejar. Se contesta con un `204` y las mismas cabeceras, sin llegar a las rutas.

Ponlo en `servidor.mjs`, el segundo, y el fichero queda así:

```js
// servidor.mjs — la API del Club de Montaña Os Ibones. Se arranca desde ud7/ con: npm start
import express from 'express';
import { registro } from './middlewares/registro.mjs';
import { cors } from './middlewares/cors.mjs';
import { noEncontrada, manejarErrores } from './middlewares/errores.mjs';
import { salidas } from './rutas/salidas.mjs';

const app = express();
app.disable('x-powered-by');                                   // la respuesta no dice con qué está hecha

app.use(registro);                                             // 1. apunta cada petición
app.use(cors);                                                 // 2. dice qué otras páginas pueden leer las respuestas
app.use(express.json());                                       // 3. si el cuerpo es JSON, lo deja en req.body
app.use(express.static('publico'));                            // 4. la página que consume la API

app.use('/api/salidas', salidas);                              // 5. las rutas

app.use(noEncontrada);                                         // 6. lo que nadie ha contestado
app.use(manejarErrores);                                       // 7. lo que ha fallado: siempre el último

const puerto = Number(process.env.PUERTO ?? 3001);
app.listen(puerto, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}. ¿Hay otro programa en el puerto ${puerto}?`);
    process.exit(1);
  }
  console.log(`API del club en http://127.0.0.1:${puerto}`);
});
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/3 -H 'Origin: http://localhost:3000'
HTTP/1.1 200 OK
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Content-Type: application/json; charset=utf-8

{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

```
$ curl -i http://127.0.0.1:3001/api/salidas/3 -H 'Origin: http://localhost:8080'
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

Al origen de la lista se le da el permiso. A otro, no: la respuesta sale igual, pero un navegador no se la entregaría a esa página. Y la pregunta previa:

```
$ curl -i -X OPTIONS http://127.0.0.1:3001/api/salidas -H 'Origin: http://localhost:3000' -H 'Access-Control-Request-Method: POST' -H 'Access-Control-Request-Headers: authorization,content-type'
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```

Recarga `desde-otro-origen.html`: ahora dice «La API ha contestado 12 salidas».

**CORS** son las siglas de esa norma y de sus cabeceras. Tres cosas que conviene tener claras, porque es de lo que más confunde al empezar:

- **No protege tu API.** `curl`, Node y PHP la consumen sin que CORS intervenga. Protege a los usuarios de los navegadores. Lo que protege tu API es el token.
- **Se arregla en el servidor**, nunca en la página ni en el navegador.
- **No se abre a todo el mundo sin pensarlo.** El valor `*` da permiso a cualquier página de internet. Para una API pública de solo lectura tiene sentido. Para la del club, la lista.

### 8.3 Los otros dos consumidores

Un programa de Node. Crea `ud7/consumidores/leer.mjs`:

```js
// consumidores/leer.mjs — otro programa de Node que consume la API: node consumidores/leer.mjs alta
const dificultad = process.argv[2] ?? 'baja';
const respuesta = await fetch(`http://127.0.0.1:3001/api/salidas?dificultad=${encodeURIComponent(dificultad)}`);
const cuerpo = await respuesta.json();
if (!respuesta.ok) {
  console.log(`La API ha contestado ${respuesta.status}: ${cuerpo.error}`);
  process.exit(1);
}
console.log(`${cuerpo.total} salidas de dificultad ${dificultad}`);
for (const salida of cuerpo.datos) {
  console.log(`  ${salida.fecha}  ${salida.nombre}`);
}
```

```
$ node consumidores/leer.mjs alta
4 salidas de dificultad alta
  2026-10-18  Cañón de Añisclo
  2026-11-08  Ibones de Anayet
  2026-12-06  Moncayo por Agramonte
  2026-12-20  Peña Foratata
```

```
$ node consumidores/leer.mjs imposible
La API ha contestado 400: dificultad tiene que ser una de: baja, media, alta
```

Es el mismo `fetch`, con la dirección completa porque aquí no hay página que la complete. Con una dificultad que no existe, el programa lee el `400`, enseña el mensaje de la API y termina con un código de error. Si la API está parada:

```
$ node consumidores/leer.mjs alta
TypeError: fetch failed
[cause]: Error: connect ECONNREFUSED 127.0.0.1:3001
```

Son las dos líneas que importan de un error más largo. El programa no lo recoge, y se para. Un consumidor serio lo envolvería en un `try`.

Y una aplicación de PHP. Tu web del club podría enseñar datos de otra API igual que ahora los lee de MySQL. Crea `ud7/consumidores/leer.php`:

```php
<?php
declare(strict_types=1);
// consumidores/leer.php — la misma API, consumida desde PHP: php consumidores/leer.php 3
$id = (int) ($argv[1] ?? 3);
$contexto = stream_context_create(['http' => ['ignore_errors' => true]]);     // que un 404 no sea un aviso de PHP: lo leemos nosotros
$cuerpo = file_get_contents("http://127.0.0.1:3001/api/salidas/$id", false, $contexto);
if ($cuerpo === false) {
    exit("No se ha podido hablar con la API. ¿Está en marcha?\n");
}
echo http_get_last_response_headers()[0], "\n";                                // la primera línea de la respuesta: el código de estado
$salida = json_decode($cuerpo, true);
echo isset($salida['error']) ? $salida['error'] : $salida['nombre'] . ' · ' . $salida['fecha'] . ' · ' . ($salida['plazas'] - $salida['inscritos']) . ' plazas libres', "\n";
```

```
$ php consumidores/leer.php 3
HTTP/1.1 200 OK
Cañón de Añisclo · 2026-10-18 · 6 plazas libres
```

```
$ php consumidores/leer.php 99
HTTP/1.1 404 Not Found
Esa salida no existe
```

- `file_get_contents()` con una dirección `http://` hace una petición `GET` y devuelve el cuerpo.
- Con `ignore_errors`, un `404` no es un aviso de PHP: el cuerpo llega igual, y lo lees tú.
- `http_get_last_response_headers()` devuelve las cabeceras de la última respuesta. La primera es la línea de estado. En código más antiguo verás la variable `$http_response_header`, que hace lo mismo y que PHP ya da por obsoleta. Si te dice que la función no existe, tu PHP es antiguo: actualízalo.
- `json_decode($cuerpo, true)` convierte el JSON en un array asociativo.

Los tres consumidores han hecho lo mismo: pedir, mirar el código y convertir el JSON. Ninguno sabe que detrás hay Node, ni MySQL. **Las tecnologías implicadas en el consumo** son solo las del contrato: HTTP y JSON. En cada lenguaje hay además librerías que lo hacen más cómodo; en JavaScript la más conocida es `axios`, que verás en muchos proyectos. Hace lo mismo que `fetch`, con otra forma de escribirlo.

**Cómo se comprueba** un consumidor: con la API contestando bien, contestando un error y parada. Los tres casos tienen que acabar en algo que una persona entienda.

**Ejercicios del apartado 8.**

- **E22.** Crea por la API una salida cuyo nombre sea `<b>Pico</b> Collarada`. Mira cómo la pinta tu página. Después cambia en `calendario.js` `textContent` por `innerHTML`, recarga y compara. Entrega las dos capturas, una frase que explique la diferencia y la orden con la que has borrado la salida. Devuelve `textContent` a su sitio.
- **E23.** Escribe `consumidores/apuntar.mjs`, que reciba en el terminal un identificador de salida y un nombre de usuario y lo apunte por la API. El token lo lee de `process.env`, así que se lanza con `--env-file=.env`. Tiene que decir, en una frase distinta para cada caso, si lo ha apuntado, si ya lo estaba, si la salida está completa o si algo no existe. Entrega el guion y su salida en los cuatro casos.

<div style="page-break-before: always;"></div>

## Apartado 9. Documentar el servicio: OpenAPI

Quien vaya a consumir tu API no tiene tu código, ni tiene por qué leerlo. Tiene el contrato. Hasta ahora ese contrato es la tabla del apartado 2.7: sirve para personas, pero un programa no la entiende. **OpenAPI** es un formato para escribir el contrato de una API REST **de manera que lo lean las dos**: es un documento JSON con una estructura fija. Es el estándar para esto. Durante años se llamó Swagger, y ese nombre sigue en muchas de sus herramientas.

Con el contrato en ese formato, hay programas que generan una página de documentación donde cada operación se puede probar, otros que generan el código de un cliente y otros que comprueban que la API cumple lo que dice.

### 9.1 El documento

Crea `ud7/openapi.json`. Este describe dos de las ocho operaciones, una de lectura y una con token:

```json
{
  "openapi": "3.0.3",
  "info": {
    "title": "API del Club de Montaña Os Ibones",
    "description": "Las salidas del club y sus inscripciones. Datos de aula, ficticios.",
    "version": "1"
  },
  "servers": [{ "url": "http://127.0.0.1:3001" }],
  "components": {
    "securitySchemes": {
      "token": { "type": "http", "scheme": "bearer" }
    },
    "schemas": {
      "Salida": {
        "type": "object",
        "properties": {
          "id": { "type": "integer" },
          "nombre": { "type": "string" },
          "fecha": { "type": "string", "format": "date" },
          "dificultad": { "type": "string", "enum": ["baja", "media", "alta"] },
          "plazas": { "type": "integer" },
          "inscritos": { "type": "integer" }
        }
      },
      "Error": {
        "type": "object",
        "properties": {
          "error": { "type": "string" }
        }
      }
    }
  },
  "paths": {
    "/api/salidas/{id}": {
      "get": {
        "summary": "Una salida",
        "parameters": [
          { "name": "id", "in": "path", "required": true, "description": "El identificador de la salida", "schema": { "type": "integer", "minimum": 1 } }
        ],
        "responses": {
          "200": { "description": "La salida", "content": { "application/json": { "schema": { "$ref": "#/components/schemas/Salida" } } } },
          "404": { "description": "No existe", "content": { "application/json": { "schema": { "$ref": "#/components/schemas/Error" } } } }
        }
      },
      "delete": {
        "summary": "Borra una salida que no tiene inscripciones",
        "security": [{ "token": [] }],
        "parameters": [
          { "name": "id", "in": "path", "required": true, "description": "El identificador de la salida", "schema": { "type": "integer", "minimum": 1 } }
        ],
        "responses": {
          "204": { "description": "Borrada. Sin cuerpo" },
          "401": { "description": "Falta el token", "content": { "application/json": { "schema": { "$ref": "#/components/schemas/Error" } } } },
          "403": { "description": "El token no vale", "content": { "application/json": { "schema": { "$ref": "#/components/schemas/Error" } } } },
          "404": { "description": "No existe", "content": { "application/json": { "schema": { "$ref": "#/components/schemas/Error" } } } },
          "409": { "description": "Tiene inscripciones", "content": { "application/json": { "schema": { "$ref": "#/components/schemas/Error" } } } }
        }
      }
    }
  }
}
```

Es largo y muy regular. Tiene cinco partes:

- **`openapi`** dice la versión del formato, e **`info`**, el título y la descripción de tu API.
- **`servers`** dice dónde está.
- **`components`** es el almacén de piezas que se usan más de una vez. `securitySchemes` declara una forma de identificarse, a la que aquí llamamos `token`: por HTTP, de tipo `bearer`. `schemas` describe la forma de los datos: `Salida`, con el tipo de cada propiedad, y `Error`.
- **`paths`** es el contrato en sí. Cada clave es una dirección, con el parámetro entre llaves: `{id}`, no `:id`. Dentro, una clave por método.
- Cada operación lleva un resumen (`summary`), sus parámetros y sus **`responses`**: una entrada por cada código de estado que puede contestar, con su descripción y la forma del cuerpo.

Tres detalles:

- `"$ref": "#/components/schemas/Salida"` es una referencia: «aquí va lo que está descrito allí». Evita repetir la forma de una salida en cada respuesta.
- Un parámetro dice **dónde** viaja con `in`: `path` si va en la dirección, `query` si va detrás de la interrogación.
- `"security": [{ "token": [] }]` marca que esa operación pide el token. La de lectura no lo lleva.

### 9.2 La documentación, servida

El tercer paquete del entorno, `swagger-ui-express`, convierte ese documento en una página. Añade a `servidor.mjs` dos líneas de `import`, arriba, y tres detrás de las rutas. Queda así:

```js
// servidor.mjs — la API del Club de Montaña Os Ibones. Se arranca desde ud7/ con: npm start
import express from 'express';
import { readFileSync } from 'node:fs';
import swaggerUi from 'swagger-ui-express';
import { registro } from './middlewares/registro.mjs';
import { cors } from './middlewares/cors.mjs';
import { noEncontrada, manejarErrores } from './middlewares/errores.mjs';
import { salidas } from './rutas/salidas.mjs';

const app = express();
app.disable('x-powered-by');                                   // la respuesta no dice con qué está hecha

app.use(registro);                                             // 1. apunta cada petición
app.use(cors);                                                 // 2. dice qué otras páginas pueden leer las respuestas
app.use(express.json());                                       // 3. si el cuerpo es JSON, lo deja en req.body
app.use(express.static('publico'));                            // 4. la página que consume la API

app.use('/api/salidas', salidas);                              // 5. las rutas

const contrato = JSON.parse(readFileSync('openapi.json', 'utf8'));
app.get('/openapi.json', (req, res) => res.json(contrato));    // 6. el contrato, tal cual
app.use('/docs', swaggerUi.serve, swaggerUi.setup(contrato));  //    y la documentación que se puede probar

app.use(noEncontrada);                                         // 7. lo que nadie ha contestado
app.use(manejarErrores);                                       // 8. lo que ha fallado: siempre el último

const puerto = Number(process.env.PUERTO ?? 3001);
app.listen(puerto, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}. ¿Hay otro programa en el puerto ${puerto}?`);
    process.exit(1);
  }
  console.log(`API del club en http://127.0.0.1:${puerto}`);
});
```

- `readFileSync('openapi.json', 'utf8')` lee el fichero entero como texto. Viene de `node:fs`, lo que Node trae para trabajar con ficheros. `JSON.parse()` lo convierte en un objeto.
- `/openapi.json` entrega el documento tal cual, para los programas.
- `/docs` entrega la página, para las personas. `swaggerUi.serve` y `swaggerUi.setup(contrato)` son dos middlewares del paquete: el primero sirve los ficheros de la página y el segundo la monta con tu documento.

```
$ curl -s http://127.0.0.1:3001/openapi.json | head -c 120; echo
{"openapi":"3.0.3","info":{"title":"API del Club de Montaña Os Ibones","description":"Las salidas del club y sus inscri
```

```
$ curl -s -o /dev/null -w '%{http_code} %{content_type}\n' http://127.0.0.1:3001/docs/
200 text/html; charset=utf-8
```

Abre `http://127.0.0.1:3001/docs/` en Chrome. Cada operación es una fila que se despliega, con sus parámetros y sus respuestas. El botón **Try it out** deja rellenar los parámetros y lanzar la petición desde la página. Para la que pide token, el botón **Authorize**, arriba, lo guarda y lo añade a cada petición.

Si el servidor no arranca y dice esto, el fichero no está donde lo busca:

```
$ npm start
Error: ENOENT: no such file or directory, open 'openapi.json'
```

`ENOENT` es «no existe». `servidor.mjs` lo lee al arrancar, y se arranca desde `ud7/`.

**El error típico** es que el documento y la API digan cosas distintas. Se cambia una ruta y nadie toca el `openapi.json`. Una documentación que miente es peor que no tener ninguna, porque quien la lee se fía. La regla: **una ruta no está terminada hasta que su entrada del documento dice lo mismo que su código**.

**Cómo se comprueba:** con la tabla del contrato delante, operación por operación. Para cada una, tres preguntas. ¿Está la dirección, con su método? ¿Están todos los códigos que esa ruta puede contestar, y ninguno de más? ¿Lleva `security` si, y solo si, la ruta lleva `exigirToken`? Y después, desde `/docs`, lanzarla y ver que contesta lo que el documento promete.

**Ejercicios del apartado 9.**

- **E24.** Añade a tu `openapi.json` las dos operaciones de `/api/salidas`: la lista, con sus tres parámetros de consulta y la forma de su respuesta, y la creación, con el cuerpo que recibe. Un cuerpo se describe con `requestBody`; busca su forma en la documentación del apartado 13. Entrega el fichero y una captura de `/docs` con las cuatro operaciones.
- **E25.** Revisa tu documento contra tu código con las tres preguntas de «Cómo se comprueba». Después cambia a propósito una cosa en el documento para que mienta, pásaselo a un compañero y que la encuentre. Entrega qué cambiaste, cuánto tardó en verlo y cómo lo encontró.

<div style="page-break-before: always;"></div>

## Apartado 10. Errores frecuentes

Cada uno con el mensaje tal como sale, su causa y su arreglo. Están ordenados por el momento en que suelen aparecer.

**1. Falta instalar.**

```
$ npm start
Error [ERR_MODULE_NOT_FOUND]: Cannot find package 'express'
```

No existe `node_modules/`, o estás en otra carpeta. `npm install`, desde `ud7/`. Pasa siempre al clonar el repositorio en otro equipo.

**2. Falta el `.env`.**

```
$ npm start
node: .env: not found
```

`.env` no se sube al repositorio: en cada equipo se crea copiando `.env.ejemplo`. Si existe y el error sigue, la orden no se ha lanzado desde `ud7/`.

**3. Código de otro sistema de módulos.**

```
$ node con-require.mjs
ReferenceError: require is not defined in ES module scope, you can use import instead
```

Has copiado un ejemplo que usa `require()`. En esta unidad se escribe `import` ([guía, apartado 6](../recursos/javascript-servidor-desde-cero.md#modulos)).

**4. El puerto ocupado.**

```
$ node --env-file=.env servidor.mjs
No arranca: EADDRINUSE. ¿Hay otro programa en el puerto 3001?
```

Ya hay un programa en el 3001. Casi siempre es tu propia API, en otro terminal que olvidaste.

**5. MySQL parado.**

```
(en el terminal del servidor)
ERROR ECONNREFUSED connect ECONNREFUSED 127.0.0.1:3306
```

La API arranca igual, porque no se conecta hasta la primera consulta. Falla al pedir. `ECONNREFUSED` con el puerto 3306 es que el servicio de MySQL no está en marcha: paso 2 del entorno de la UD6.

**6. Una respuesta `{}` donde debía haber datos.** No hay mensaje. Falta un `await` delante de una consulta o de un `fetch` (apartado 4.2).

**7. El cuerpo no llega.**

```
(en el terminal del servidor)
TypeError: Cannot read properties of undefined (reading 'nombre')
```

`req.body` no existe. O falta `app.use(express.json())` antes de las rutas, o la petición no lleva `Content-Type: application/json` (apartado 5.4).

**8. Contestar dos veces.**

```
(en el terminal del servidor)
Error [ERR_HTTP_HEADERS_SENT]: Cannot set headers after they are sent to the client
```

Una ruta ha llamado a `res.json()` después de haber contestado. Falta un `return` delante de la primera respuesta (apartado 3.2).

**9. Todo contesta `404`.** No hay mensaje. `noEncontrada` está antes que las rutas en `servidor.mjs` (apartado 5.5).

**10. La fecha con un día menos.** Falta `dateStrings: true` en `bd.mjs` (apartado 4.4).

**11. Funciona unos días y otros no,** con `PUBLIC_KEY_RETRIEVAL_NOT_ALLOWED`. Falta `allowPublicKeyRetrieval: true` en `bd.mjs` (apartado 4.1).

**12. La página no enseña nada y la consola nombra CORS.** La página y la API están en orígenes distintos, y ese origen no está en la lista de `cors.mjs` (apartado 8.2).

**Ejercicio del apartado 10.**

- **E26.** Caza de errores. Un compañero te pasa estos cinco síntomas de su API. Para cada uno, di la causa más probable y qué mirarías primero para confirmarla: (a) `POST /api/salidas` contesta `422` con los cuatro campos, y él jura que los envía; (b) al clonar su repositorio en casa, `npm start` escribe `Cannot find package 'express'`; (c) `GET /api/salidas/3` contesta `{}` con un `200`; (d) las pruebas pasaban ayer y hoy fallan nueve de nueve, sin haber tocado nada; (e) su página enseña «3 de 12 salidas» y la del 18 de octubre aparece como del 17.

<div style="page-break-before: always;"></div>

## Apartado 11. La IA en esta unidad

Puedes usar un asistente de IA en esta unidad con la regla del módulo: **el uso se declara en el `DECISIONES.md` de cada entrega**, y lo que entregas lo defiendes.

- **Usos razonables aquí**:
    - Pedir otra explicación de una idea que se resista: qué diferencia hay entre `401` y `403`, por qué hay que esperar una promesa o qué es exactamente un origen.
    - Que te ayude a leer un mensaje de error de Node.
    - Que te proponga casos para tus pruebas: qué peticiones no deberían pasar.
    - Que revise si tu `openapi.json` describe lo que hace tu código.
- **Lo que debes verificar siempre**:
    - **Ejecuta** todo lo que te dé, contra tu API, y pásale tus pruebas.
    - Mira qué **paquetes** usa. Un asistente añade con facilidad `cors`, `dotenv`, `nodemon`, `axios` o un validador. En esta unidad hay tres dependencias, y lo demás se hace con lo que Node trae.
    - Mira si escribe `require()` en lugar de `import`: es código de otro sistema de módulos, y en tus ficheros no arranca.
    - Busca en su código **acentos graves alrededor de un SQL** con una variable dentro. Lanza contra esa ruta el ataque del apartado 4.3.
    - Comprueba los **códigos de estado**. Es frecuente que conteste `200` a todo, o `500` a lo que es un `409`.
    - Mira dónde ha puesto el token y la contraseña. Si están escritos en el código, no vale.
    - Lo que afirme sobre Express, contrástalo con su documentación (apartado 13): hay mucho ejemplo antiguo que ya no se escribe así.
- **Lo que se te pedirá defender**: la actividad evaluativa se defiende. Tendrás que explicar cuatro cosas.
    - El camino de una petición por tu servidor, de la primera línea de `servidor.mjs` a la respuesta.
    - Por qué una de tus rutas contesta el código que contesta, y no el más parecido.
    - Qué comprueba una de tus pruebas, rompiéndola en directo.
    - Dónde está el token, quién lo comprueba y qué pasa sin él.

    Si las rutas las escribió un asistente y no sabes decir por dónde pasa una petición, la defensa lo descubre en la primera pregunta.

<div style="page-break-before: always;"></div>

## Apartado 12. Actividad evaluativa final

**Contexto — el obrador, segunda fase.** El *Obrador Farinetas* (negocio ficticio de aula) ya tiene su web, la de la actividad de la UD6. Ahora quiere que otros programas puedan usar sus pedidos: una tablet en la furgoneta del reparto, la hoja de cálculo de la oficina y, más adelante, lo que haga falta. Les vas a dar un **servicio web** sobre la misma base de datos `obrador`. Es la segunda fase de la **aplicación ancla** del módulo: una base de datos, dos consumidores.

Las normas de la casa no cambian. Un pedido está siempre en uno de cuatro estados, y solo cambia por estos caminos:

| Cambio | De qué estado a cuál | Quién |
|---|---|---|
| Preparar | `pendiente` → `preparado` | El perfil `obrador` |
| Entregar | `preparado` → `entregado` | El perfil `reparto` |
| Anular | `pendiente` o `preparado` → `anulado` | El perfil `oficina` |

Un pedido **entregado o anulado no se modifica**.

**Los datos** son los de la UD6, sin un solo cambio: `ud7/datos/crear-bd.sql` de la plantilla crea la base de datos `obrador`, con sus 12 productos, sus 329 pedidos y sus 949 líneas. **No cambies ese fichero**: quien corrige carga el suyo. Cárgalo antes de empezar y antes de recoger tus evidencias, para que tus cifras sean las de partida. Tu API entra con el usuario `obrador`, el mismo de la UD6.

**El contrato.** En esta actividad no lo diseñas: te lo dan, y lo cumples. Todo se contesta en JSON. Los errores, siempre con esta forma: `{ "error": "un texto tuyo" }`, y nunca con una página HTML ni con una traza.

| Petición | Qué contesta | Códigos |
|---|---|---|
| `GET /api/productos` | `total` y `datos`: los productos, por `id`. Cada uno, con `id`, `nombre`, `categoria` y `precio`. Con `?categoria=`, solo los de esa categoría: `pan`, `bolleria` o `salado` | `200`. `400` si la categoría no es una de las tres |
| `GET /api/pedidos` | `total`, `pagina`, `por_pagina` (siempre 10) y `datos`: los pedidos de esa página, del más reciente al más antiguo y, con la misma fecha, primero el de `id` mayor. Cada uno, con `id`, `fecha`, `estado`, `cliente` (su nombre) y `pueblo`. Con `?estado=`, solo los de ese estado. Con `?pagina=`, esa página. Una página que ya no existe llega con `datos` vacío | `200`. `400` si el estado no es uno de los cuatro o la página no es un número entero desde 1 |
| `GET /api/pedidos/:id` | El pedido: `id`, `fecha`, `estado`, `cliente`, `pueblo`, `lineas` y `total`. Cada línea, con `producto` (su nombre), `cantidad` y `precio_unitario`. `total` es la suma de cantidad por precio de sus líneas | `200`. `404` si no existe, o si `:id` no es un número entero positivo |
| `PATCH /api/pedidos/:id` | Con un token y el cuerpo `{ "estado": "preparado" }`, cambia el estado según las normas de la casa. Contesta el pedido entero, igual que el `GET`, ya cambiado | `200`. `400` si el cuerpo no es JSON. `401` sin token. `403` con un token que no es de ningún perfil, o de un perfil que no puede hacer ese cambio. `404` si no existe. `409` si el pedido no está en un estado desde el que se pueda. `422` si `estado` falta o no es uno de los cuatro |

Así contesta `GET /api/pedidos/329` con los datos de partida. Aquí va con saltos de línea, para que se lea; el servicio lo contesta en una sola:

```
$ curl -s http://127.0.0.1:3001/api/pedidos/329
{
  "id": 329,
  "fecha": "2027-01-30",
  "estado": "preparado",
  "cliente": "Bar del castillo",
  "pueblo": "Sádaba",
  "lineas": [
    {
      "producto": "Magdalenas (bolsa de doce)",
      "cantidad": 6,
      "precio_unitario": 4.2
    },
    {
      "producto": "Pan de cañada",
      "cantidad": 30,
      "precio_unitario": 1.8
    }
  ],
  "total": 79.2
}
```

Cinco precisiones, que son parte del contrato.

- Las **fechas** viajan como texto, `AAAA-MM-DD`, con el día que tiene la base de datos.
- `precio`, `precio_unitario` y `total` son **números** de JSON, no textos. Se comparan al céntimo.
- El **token** va en la cabecera `Authorization: Bearer …`. Hay tres, uno por perfil, y están en el `.env`: `TOKEN_OBRADOR`, `TOKEN_REPARTO` y `TOKEN_OFICINA`.
- El servicio **arranca con `npm start` desde `ud7/`**, en el puerto que diga `PUERTO` en el `.env`. No cambies los nombres de `.env.ejemplo`: quien corrige escribe su propio `.env` con esos nombres, su contraseña y sus tokens.
- Cuando una petición tiene **dos motivos para fallar**, vale el código de cualquiera de los dos.

**Instrucciones.** 10 ejercicios, 1 punto cada uno. Construyes **un solo servicio**, con Node.js y Express, y cada ejercicio le añade una parte o lo pone a prueba. Se responde **con código que se ejecuta** y, donde se pida, razonando la decisión. La plantilla trae el `package.json` con las tres dependencias de la unidad, la base de datos, `comprobar-entorno.mjs`, `comprobar-entrega.mjs` y un `servidor.mjs` que solo contesta que está en marcha. No trae conexión, ni rutas, ni consultas, ni pruebas, ni documentación. Puedes traer y adaptar lo que has escrito en la unidad. No hacen falta más paquetes: lo que añadas, justifícalo en `DECISIONES.md`.

Cinco condiciones valen para toda la actividad, y quien corrige las comprueba antes de mirar nada más.

- **Se reproduce.** En un clon limpio de tu repositorio, con `npm ci` y siguiendo tu README, el servicio arranca con la base de datos de `crear-bd.sql` recién cargada.
- **No entra como `root`.** El servicio usa el usuario `obrador`.
- **Ni la contraseña de la base de datos ni los tokens están en el repositorio**, ni en su historial.
- **Todo dato que venga de fuera llega a la base de datos por un marcador.**
- **`node_modules/` no se sube.**

Las evidencias van en `ud7/evidencias/`, un fichero por ejercicio (`ae2.md`… `ae10.md`): órdenes y salidas del terminal copiadas como texto, y capturas donde se pidan.

- **AE1** `[RA7.a, RA7.b]` En `DECISIONES.md`: (a) qué gana el obrador con un servicio web frente a las otras dos maneras de dar sus pedidos a otro programa, que lea las páginas de su web o que entre en su base de datos, y quién va a consumir este servicio; (b) un caso de este mismo negocio en el que montar un servicio no compensa, y por qué.
- **AE2** `[RA7.c, RA7.d]` Leer el contrato. En `ae2.md`: (a) un `PATCH` a tu servicio y su respuesta, enteros, como los enseña `curl -v`, con cada parte nombrada: la línea de petición, las cabeceras, el cuerpo y la línea de estado. Tapa el token antes de pegarlo: es un secreto, y tus evidencias se suben; (b) tres códigos de estado de la fila del `PATCH` y, de cada uno, por qué el contrato usa ese y no el que más se le parece.
- **AE3** `[RA7.e]` El servicio arranca y lee: la configuración en el `.env`, el grupo de conexiones creado en un solo sitio, y `GET /api/productos` con su filtro, leído contra una lista cerrada. Evidencias: lo que escribe `node comprobar-entorno.mjs`; el catálogo de una categoría y lo que contesta una categoría inventada, con `curl -i`; la búsqueda que demuestra que el grupo de conexiones se crea en un solo sitio; y `git status --short` con tu `.env` ya creado.
- **AE4** `[RA7.d, RA7.e]` `GET /api/pedidos`: el filtro por estado, contra una lista cerrada, y el paginado **hecho por la base de datos**, con una consulta que cuenta y otra que trae solo la página. Evidencias: el total sin filtro y con cada estado; las páginas de un estado, con la cuenta de que suman su total; lo que contesta una página que ya no existe; y lo que contestan un estado inventado y una página que no es un número.
- **AE5** `[RA7.d, RA7.e]` `GET /api/pedidos/:id`: el pedido con sus líneas y su total. Evidencias: la ficha de un pedido de tres líneas o más, con la cuenta de su total hecha a mano al lado; y lo que contestan un pedido que no existe y una dirección con letras en lugar del número.
- **AE6** `[RA7.e]` Lo que pasa antes y después de cada ruta, como middlewares: una línea de registro por petición, con el método, la dirección y el código; el cuerpo JSON; el `404` de lo que nadie contesta, y todos los errores en un solo sitio, siempre en JSON y sin enseñar nada de dentro. Evidencias: el registro de cinco peticiones seguidas; lo que contestan una ruta que no existe y un `PATCH` con el cuerpo mal escrito; y, con la contraseña del `.env` cambiada por otra, qué contesta tu servicio y qué escribe en su terminal.
- **AE7** `[RA7.d, RA7.e]` `PATCH /api/pedidos/:id`, con sus tres perfiles y todos los códigos del contrato. Evidencias: el recorrido de un pedido de `pendiente` a `entregado`, con el token de cada paso; una anulación; y cinco peticiones que no deben pasar (sin token, con un token inventado, con el perfil que no toca, sobre un pedido entregado y con un estado que no existe), cada una con lo que contesta y con el estado en que queda el pedido. Además, una decisión que es tuya: el contrato no dice qué contestar si alguien pide que un pedido vuelva a `pendiente`. Elige el código, que no puede ser un `200`, y justifícalo en `DECISIONES.md`.
- **AE8** `[RA7.f]` Verificar. `pruebas/api.test.mjs`, que se lanza con `npm test` con el servicio en marcha: al menos ocho pruebas, tres de ellas de cosas que **no deben poder hacerse**, y que **no dejen rastro**. El contrato no tiene camino de vuelta, porque un pedido preparado ya no vuelve a `pendiente`: por eso tus pruebas no cambian ningún pedido, y lo demuestran comparando cuántos hay en cada estado antes y después. El cambio que sí debe hacerse lo pruebas a mano, en la AE7. Evidencias: la salida de `npm test`; y la salida con una de tus pruebas rota a propósito, diciendo qué has cambiado para romperla.
- **AE9** `[RA7.g]` Consumir. En `ud7/publico/`, una página que sirve tu propio servicio y que pinta la lista de pedidos, con su filtro por estado, y la ficha del pedido que se elija. Todo lo que llega de la API se pinta como texto. Y en `ud7/consumidores/`, un segundo consumidor, en Node o en PHP, que pida algo al servicio y lo escriba en el terminal. Evidencias: una captura de la lista y otra de una ficha; cómo pinta la página el nombre de un cliente al que le has puesto marcas de HTML desde Workbench; y la salida de tu segundo consumidor, con el servicio en marcha y con el servicio parado.
- **AE10** `[RA7.h]` Documentar. `ud7/openapi.json`, con las cuatro peticiones del contrato, sus parámetros y todos sus códigos, servido en `/docs`. Y `ud7/README.md`, con la puesta en marcha paso a paso, las cuatro rutas y lo que puede hacer cada perfil, **probado en un clon limpio**. Evidencias: una captura de `/docs`; las órdenes que has seguido en el clon limpio, con la última línea de `node comprobar-entorno.mjs`; y lo que escribe `node comprobar-entrega.mjs`.

**Antes de entregar**, con tu servicio en marcha, lanza `node comprobar-entrega.mjs` desde `ud7/`. Dice «bien» o «FALTA» de lo que se puede mirar sin corregir. No pone nota: que no falte nada a la vista no quiere decir que esté bien hecho.

**Entrega.** En tu repositorio del aula de código, con commits que cuenten el trabajo y tu `DECISIONES.md` con sus dos apartados, hasta el **viernes 19 de febrero de 2027 a las 13:30**. La defensa es el **lunes 22 de febrero**, en clase: sin defensa, la actividad no puntúa. En ella explicarás lo que anuncia el apartado 11, con tu código delante. La rúbrica está en Classroom.

<div style="page-break-before: always;"></div>

## Apartado 13. Para ampliar

- [Node.js: descargas (web oficial, en español)](https://nodejs.org/es/download) — el instalador del paso 1 del entorno. Elige siempre la versión marcada como LTS.
- [Direccionamiento en Express (documentación oficial, en español)](https://expressjs.com/es/guide/routing.html) — las rutas, sus parámetros y los enrutadores, con más formas de las que usa la unidad.
- [MySQL2 (documentación del controlador, en inglés)](https://sidorares.github.io/node-mysql2/docs) — el grupo de conexiones, `execute()` y las opciones de la conexión.
- [Códigos de estado de respuesta HTTP (MDN, en español)](https://developer.mozilla.org/es/docs/Web/HTTP/Status) — todos los códigos, uno por uno, con el caso en que se usa cada uno.
- [Intercambio de recursos de origen cruzado, CORS (MDN, en español)](https://developer.mozilla.org/es/docs/Web/HTTP/CORS) — la norma del apartado 8.2, con la pregunta previa explicada paso a paso.
- [Estructura básica de un documento OpenAPI (Swagger, en inglés)](https://swagger.io/docs/specification/v3_0/basic-structure/) — las partes del documento, y desde ahí, parámetros, cuerpos y respuestas. La necesitas para el E24.
- [El ejecutor de pruebas de Node.js (documentación oficial, en inglés)](https://nodejs.org/api/test.html) — `test()`, y lo que se puede hacer además: agrupar pruebas y preparar datos antes de cada una.
