# UD8. Aplicaciones web híbridas (primera parte): consumir, limpiar y combinar información de terceros

**Módulo 0613 — Desarrollo Web en Entorno Servidor · 2.º DAW · 24 horas en toda la unidad · 3.ª evaluación**

Esta primera parte está pensada para **4 horas de clase** y se imparte antes de la formación en empresa. La segunda llega a la vuelta. **El entorno de trabajo se monta antes de la primera sesión**: la clase empieza en el apartado 1.

**Vinculación con el resultado de aprendizaje.** Esta unidad trabaja el **RA9** (RD 686/2010 en la redacción dada por el RD 405/2023): *"Desarrolla aplicaciones web híbridas seleccionando y utilizando tecnologías, frameworks servidor y repositorios heterogéneos de información"*. Una aplicación **híbrida** junta en una respuesta datos suyos y datos de otros. Un **repositorio de información** es cualquier sitio donde hay datos guardados: una base de datos, un servicio web o un fichero. **Heterogéneos** quiere decir que son de distinta clase, y que cada uno se lee a su manera.

| CE | Qué exige (resumen) | Apartado donde se trabaja |
|---|---|---|
| RA9.a | Reconocer las ventajas de reutilizar código y aprovechar información que ya existe | Apartado 1 |
| RA9.b | Identificar tecnologías y frameworks para crear aplicaciones híbridas | Apartado 1 |
| RA9.c | Crear una aplicación web que recupere y procese repositorios de información existentes | Apartados 2, 3 y 4 |
| RA9.d | Crear repositorios específicos a partir de información existente | Apartado 3 |
| RA9.e | Utilizar librerías de código y frameworks para añadir funcionalidades | Apartados 2 y 3 |
| RA9.f | Programar servicios y aplicaciones con información y código de terceros | Apartados 2 y 4 |
| RA9.g y RA9.h | Análisis de datos con librerías; probar, depurar y documentar | Segunda parte |

**Al terminar esta primera parte sabrás:** explicar qué se gana y qué se debe al usar lo que publican otros; **pedir** datos a un servicio ajeno desde tu servidor sin fiarte de lo que contesta; **leer y limpiar** un fichero de datos abiertos; y **juntar** tres fuentes en una respuesta que aguanta aunque una falle.

**Esta parte no tiene actividad evaluativa.** Es el método que usarás en la segunda, en el proyecto de la unidad.

## Entorno de trabajo de la unidad

**Cuándo se monta.** Antes de la primera sesión: en clase, si queda un hueco los días anteriores, o en casa. Son cinco pasos y cada uno termina con una comprobación. Si trabajas en dos equipos, se monta en los dos.

**Qué sigue igual.** VS Code, Chrome, Git Bash y Node.js, como en la UD7. MySQL, con la base de datos `club`. Y la API del club de la [UD7](ud7-servicios-web-rest.md), que ahora pasa a ser **una fuente más**: tu programa nuevo le pedirá los datos por HTTP, sin entrar en la base de datos.

**Qué cambia.** Trabajas en una carpeta nueva, `ud8/`, y hacen falta **tres programas en marcha a la vez**, cada uno en su terminal:

| Terminal | Programa | Carpeta | Orden | Puerto |
|---|---|---|---|---|
| 1 | La API del club | `ud7/` | `npm start` | 3001 |
| 2 | El servicio de pruebas | `ud8/` | `npm run tiempo` | 3004 |
| 3 | Tu aplicación híbrida, desde el apartado 4 | `ud8/` | `npm start` | 3003 |

**El servicio de pruebas** es un doble del servicio del tiempo que usarás en esta unidad: un programa que contesta con la misma forma, en tu equipo. Lo usas por tres motivos. No necesita internet. Se le puede mandar que falle, para ver qué hace tu programa. Y si te equivocas en un bucle, no molestas a nadie. **Sus cifras son inventadas**: solo las del servicio real son de verdad.

### Paso 1. La API del club, en marcha

Abre un terminal en `ud7/` y arráncala con `npm start`. Si la tuya no funciona, en el repositorio de recursos (enlace en Classroom) tienes una terminada, en `ud8/partida/api-club/`. Cópiala fuera de `ud8/` y móntala como en la UD7: `npm install`, su `.env` y `npm start`. No pueden estar las dos en marcha, porque usan el mismo puerto.

**Tiene que salir**, desde otro terminal:

```
$ curl -s http://127.0.0.1:3001/api/salidas/3
{"id":3,"nombre":"Cañón de Añisclo","fecha":"2026-10-18","dificultad":"alta","plazas":15,"inscritos":9}
```

### Paso 2. Copia los ficheros

Crea `ud8/` en la raíz de tu repositorio y copia dentro lo que trae `ud8/entorno/` en el de recursos. Entra con `cd ud8`. **Tiene que salir:**

```
$ ls -A
.env.ejemplo
.gitattributes
.gitignore
comprobar-entorno.mjs
datos
ejemplos
fuentes
package-lock.json
package.json
publico
servicio-de-pruebas.mjs
```

Ya conoces los que se llaman igual que en la UD7. Los nuevos:

| Qué | Para qué |
|---|---|
| `servicio-de-pruebas.mjs` | El doble del servicio del tiempo |
| `.gitattributes` | Le dice a Git que guarde el fichero de municipios tal como viene |
| `datos/` | El fichero de municipios, su ficha y de qué municipio parte cada salida |
| `fuentes/` | Tres módulos **ya escritos**, que leerás y usarás: `pedir.mjs`, `club.mjs` y `lugares.mjs` |
| `ejemplos/` | Los guiones que se ejecutan en estos apuntes. Se dan hechos |
| `publico/` | La página que enseñará el resultado. Es JavaScript del navegador, y también se da hecha |

**Lo que escribes tú son tres ficheros**, uno por apartado: `fuentes/tiempo.mjs` en el 2, `construir-lugares.mjs` en el 3 y `servidor.mjs` en el 4.

### Paso 3. Instala las dependencias

```
$ npm install
added 78 packages
```

Son tres paquetes y los que ellos necesitan: `express`, que ya conoces; `axios`, que pide datos por HTTP; y `csv-parse`, que lee ficheros CSV. La UD7 avisaba de que un asistente añade `axios` sin que haga falta. Aquí está porque la unidad enseña a usar librerías ajenas. El número puede cambiar con el tiempo.

### Paso 4. Tu configuración

Copia `.env.ejemplo` como `.env`:

```
# .env.ejemplo — copia este fichero como .env y rellena lo que falta. El .env no se sube: lo dice el .gitignore de esta carpeta.
PUERTO=3003
CLUB_URL=http://127.0.0.1:3001
TIEMPO_URL=http://127.0.0.1:3004
TIEMPO_CLAVE=ESCRIBE-AQUI-UNA-CLAVE-INVENTADA
TIEMPO_ESPERA=1500
TIEMPO_ATRIBUCION=Servicio de pruebas de la unidad: cifras inventadas
```

Rellena una línea, `TIEMPO_CLAVE`: invéntate una clave larga y sin espacios. Muchos servicios de internet piden una para saber quién pregunta. Esta solo la mira el servicio de pruebas. `TIEMPO_ESPERA` son los milisegundos que tu programa esperará una respuesta, y `TIEMPO_ATRIBUCION`, cómo se cita la fuente.

### Paso 5. El servicio de pruebas y la comprobación final

En otro terminal, desde `ud8/`, arranca el servicio con `npm run tiempo` y déjalo en marcha. En un tercero, **tiene que salir:**

```
$ node comprobar-entorno.mjs
  bien   Node está al día
  bien   estás en la carpeta del proyecto
  bien   las dependencias están instaladas (express, axios y csv-parse)
  bien   .env existe y está relleno
  bien   están las cuatro carpetas que se dan hechas
  bien   la API del club contesta: 12 salidas
  bien   las eñes y las tildes llegan enteras: Ibón de Estanés
  bien   el servicio de pruebas contesta
  bien   el puerto 3003 está libre

Entorno preparado.
```

**Si no sale**, el guion se para en lo primero que falta. Lo más frecuente es olvidar uno de los programas:

```
$ node comprobar-entorno.mjs
  bien   Node está al día
  bien   estás en la carpeta del proyecto
  bien   las dependencias están instaladas (express, axios y csv-parse)
  bien   .env existe y está relleno
  bien   están las cuatro carpetas que se dan hechas
  FALTA  la API del club no contesta en http://127.0.0.1:3001

Arráncala en otro terminal: la tuya, desde ud7/, o la de partida. Con cualquiera de las dos: npm start
```

**Los mandos.** El servicio de pruebas hace lo que le digas. Así se le manda tardar dos segundos, y así vuelve a la normalidad:

```
$ curl -s 'http://127.0.0.1:3004/_mando?modo=lento&ms=2000'
{"modo":"lento"}
$ curl -s 'http://127.0.0.1:3004/_mando?modo=normal'
{"modo":"normal"}
```

Los demás modos salen en el apartado 2, y están todos al principio de `servicio-de-pruebas.mjs`. **El error típico** es dejar un mando puesto y buscar el fallo en tu código. **Cómo se comprueba:** ante la duda, `modo=normal` y otra vez.

**Fronteras de alcance.** No te registras en ninguna web ni usas claves reales. No se instala ningún framework nuevo. Y el servicio real se consulta a mano, con una petición suelta, nunca desde un bucle.

**En clase o en casa.** Cada ejercicio lleva su marca. El E1 es **[antes de empezar]**: sin el entorno en marcha no se puede seguir la clase. Los de **[clase]** se hacen en la sesión. Los de **[casa]** amplían lo visto, y ninguno hace falta para seguir: puedes empezar el apartado siguiente sin ellos. El que lleva **[a la vuelta]** se guarda para cuando termine la formación en empresa: sirve para volver a entrar en la unidad. Los apartados 5, 6 y 7 son para leer en casa.

**Ejercicio del entorno.**

- **E1. [antes de empezar]** Monta el entorno. Después provoca dos faltas, una cada vez: (a) el servicio de pruebas parado; (b) la clave sin rellenar. Entrega la salida buena de `node comprobar-entorno.mjs` y, de cada falta, la línea que empieza por `FALTA`.

<div style="page-break-before: always;"></div>

## Apartado 1. Hecha con piezas de otros: qué es una aplicación híbrida, qué se gana y qué se debe

La junta del Club de Montaña Os Ibones prepara la **memoria de la temporada**. De cada salida quiere cuatro cosas: el nombre y la fecha, de dónde partió, a qué altitud está ese sitio y qué tiempo hizo aquel día. El club solo sabe las dos primeras y el municipio. La altitud la publica el Instituto Geográfico Nacional. El tiempo de un día pasado lo guarda un servicio meteorológico.

Podrías medirlo todo tú. O podrías aprovechar que ya está medido.

### 1.1 Datos tuyos y datos de otros, en una respuesta

**Una aplicación web híbrida combina en una sola respuesta información de varias fuentes, propias y ajenas.** Esto contestará la que construyes en esta unidad:

```
$ curl -s http://127.0.0.1:3003/api/salidas/3/tiempo
{"id":3,"salida":"Cañón de Añisclo","fecha":"2026-10-18","lugar":"Fanlo","altitud_m":1355,"tiempo":{"maxima":18.5,"minima":9.6,"lluvia_mm":0},"fuentes":["Obra derivada de NGMEP 2026 CC-BY 4.0 ign.es","Servicio de pruebas de la unidad: cifras inventadas"]}
```

Quien la recibe ve una cosa. Tú sabes que son tres:

| Dato | Fuente | Clase de repositorio |
|---|---|---|
| `id`, `salida`, `fecha` | La API del club | Un servicio web tuyo |
| `lugar`, `altitud_m` | El fichero de municipios | Un fichero de datos abiertos |
| `tiempo` | El servicio del tiempo | Un servicio web de otro |

Mira el campo `fuentes`: la respuesta dice de quién es lo que no es tuyo. Y avisa de que el tiempo de este ejemplo es inventado, porque salió del servicio de pruebas.

**El error típico** es copiar los datos ajenos a mano en tu base de datos. Funciona el primer día. Después nadie sabe de dónde salieron ni si siguen siendo ciertos. **Cómo se comprueba:** haz la tabla de arriba para tu aplicación. Un dato sin fuente está copiado, o sobra.

### 1.2 Qué se gana y qué se debe

**Se gana** lo que no tienes que hacer. Con la información, no mides altitudes ni pones termómetros. Con el código pasa igual: `express` lleva años corregido por mucha gente, y tú lo usas con una línea. Además, si el otro mejora lo suyo, mejora lo tuyo.

**Se debe** otra cosa a cambio, y conviene escribirla antes de empezar. La **ficha de una fuente** contesta cinco preguntas:

| | Servicio del tiempo (Open-Meteo, archivo histórico) | Fichero de municipios (Nomenclátor del IGN) |
|---|---|---|
| ¿Quién lo publica? | Open-Meteo | El Instituto Geográfico Nacional |
| ¿Con qué licencia? | CC-BY 4.0: se puede usar, citando la fuente | Compatible con CC-BY 4.0: igual |
| ¿Cuánto deja pedir? | Gratis si no es comercial; el uso educativo entra. Menos de 600 peticiones por minuto, 5.000 por hora y 10.000 al día | Se descarga una vez |
| ¿Trae datos de personas? | No | No |
| ¿Qué pasa si desaparece? | La memoria sale sin el tiempo | Nada: tienes tu copia |

Una **licencia** es el permiso que da el autor, con sus condiciones. **CC-BY** es una de las más abiertas: deja usar y cambiar la obra si dices de quién es. Citarla se llama **atribución**. La **cuota** es cuántas peticiones te aceptan. Y la última fila es la **dependencia**: tu aplicación pasa a necesitar algo que no controlas.

La ficha del fichero de municipios viaja con él, en `datos/ficha-municipios.json`. De ahí sale la línea de atribución que has visto en la respuesta.

**El error típico** es usar una fuente porque está en internet. Que se pueda leer no significa que se pueda usar. **Cómo se comprueba:** la ficha está completa, y la atribución aparece en lo que publicas.

### 1.3 Quién pide: la página o el servidor

La petición al servicio del tiempo la podría hacer el JavaScript de una página. En la UD7 viste que el navegador solo entrega la respuesta si el otro servidor lo permite, con la cabecera de CORS. Este servicio la manda. Lo sabemos por una petición real, con el origen de otra web:

```
access-control-allow-origin: *
```

El asterisco da permiso a cualquier página. Compruébalo con el doble, que hace lo mismo. Abre `http://127.0.0.1:3001/`, pulsa `F12`, entra en **Consola** y pega el contenido de `ejemplos/desde-la-pagina.js`. Si Chrome no te deja pegar, escribe antes lo que él mismo te pide.

```js
// ejemplos/desde-la-pagina.js — para pegar en la consola del navegador (F12): la petición, hecha por una página
fetch('http://127.0.0.1:3004/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=temperature_2m_max&apikey=UNA-CLAVE-INVENTADA')
  .then((respuesta) => respuesta.json())
  .then((cuerpo) => console.log('La página lo ha leído:', cuerpo.daily.time[0]))
  .catch((error) => console.log('El navegador no lo entrega:', error.name));
```

**Tiene que salir** en la consola:

```
La página lo ha leído: 2026-10-18
```

Funciona. Y aun así, la memoria la va a pedir **el servidor**. Abre la pestaña **Red** y pulsa sobre esa petición: en su dirección está la clave, a la vista de cualquiera que abra tu página. Estos son los motivos, y ninguno es CORS:

- **La clave** se queda en tu servidor, en el `.env`.
- **La cuota** la gastas una vez. Si pide la página, cada visita repite las mismas peticiones.
- **Lo ya pedido se guarda** y sirve para el siguiente que pregunte.
- **La mezcla** se hace en un sitio. La página recibe una respuesta, no tres que tenga que casar.

Hay un quinto motivo que depende del otro: no todos los servicios mandan esa cabecera, y el que hoy la manda puede dejar de hacerlo. Entre servidores, CORS no interviene.

**El error típico** es poner la clave en el JavaScript de la página «porque no se ve». Se ve. **Cómo se comprueba:** en la pestaña Red de tu aplicación solo tiene que haber peticiones a tu propio servidor.

### 1.4 Con qué se construye

| Necesidad | Aquí | Otras que existen |
|---|---|---|
| Pedir por HTTP | `fetch`, que trae Node, y `axios` | cURL en PHP; `requests` en Python |
| Leer lo que llega | JSON, con lo que trae Node; CSV, con `csv-parse` | XML, RSS o GeoJSON, con su librería |
| Atender peticiones | Express | Laravel y Symfony, en PHP; Django, en Python; Spring, en Java |

Express es un framework **pequeño**: atiende rutas y poco más, y tú eliges el resto. Los de la última columna son **completos**.

**Laravel, por lectura.** Es uno de los frameworks de PHP más usados. Trae hecho lo que en las UD5 y UD6 montaste a mano: las rutas, los controladores, las plantillas, la validación y un ORM para la base de datos. También trae un cliente HTTP, con el que haría lo mismo que tú con `axios`. Compensa en aplicaciones grandes, donde ahorra decisiones. A cambio hay que aprender sus normas e instalarlo con Composer, el gestor de paquetes de PHP. En este curso no se instala. Para reconocerlo te basta con lo que ya sabes: sus piezas son las de tu MVC, con otros nombres.

Cada librería que añades también es una fuente ajena. Esto trae cada una de las tuyas:

```
$ node ejemplos/dependencias.mjs
axios · paquetes que instala, con él: 26 · licencia MIT
csv-parse · paquetes que instala, con él: 1 · licencia MIT
express · paquetes que instala, con él: 65 · licencia MIT
```

Con una línea en `package.json` puedes estar trayendo decenas de paquetes que no has leído. **MIT** es una licencia de código que permite usarlo conservando su aviso.

**El error típico** es añadir una librería por costumbre, para algo que Node ya hace. **Cómo se comprueba:** escribe al lado de cada dependencia para qué está. Si no te sale la frase, sobra.

**Ejercicios del apartado 1.**

- **E2. [clase]** La respuesta de 1.1 junta tres fuentes. Para cada una, escribe qué dejaría de aparecer si mañana desaparece y qué podría seguir contestando la aplicación. Di también cuál de las tres puedes arreglar tú.
- **E3. [casa]** El club quiere enseñar algo más en su memoria. Busca en `datos.gob.es` un conjunto de datos que le sirva y rellena su ficha con las cinco preguntas de 1.2. Añade en qué formato está y con qué lo leerías desde Node. Si trae datos de personas, dilo y busca otro.

<div style="page-break-before: always;"></div>

## Apartado 2. Pedir a un tercero desde el servidor

En la UD7 consumiste tu propia API. Sabías qué contestaba porque la habías escrito tú, y estaba en tu equipo. Este servicio lo ha escrito otro, está lejos y puede fallar de maneras que tu API no tenía. El apartado las recorre una a una. Al final escribes `fuentes/tiempo.mjs`, que las tiene en cuenta todas.

### 2.1 Leer la documentación antes que el código

Un servicio ajeno tiene su contrato, como el tuyo, y está en su documentación. Hay que sacar cuatro cosas: la dirección, los parámetros, la forma de la respuesta y la forma del error. Esta es la **ficha técnica** del archivo histórico de Open-Meteo:

| | |
|---|---|
| Dirección | `https://archive-api.open-meteo.com/v1/archive`, con `GET` |
| Obligatorios | `latitude`, `longitude`, `start_date` y `end_date` (`AAAA-MM-DD`) |
| Qué datos | `daily`, con las variables separadas por comas |
| Zona horaria | `timezone`. Su documentación la exige con `daily` |
| Error | Código `400`, con `error` y `reason` |

Las variables tienen nombres fijos. Usarás `temperature_2m_max` y `temperature_2m_min`, las temperaturas a dos metros del suelo, y `precipitation_sum`, la lluvia del día. Esta es una petición **real**, hecha el 26 de diciembre de 2026, para un punto cercano al cañón de Añisclo el día de la salida 3:

```
$ curl -s 'https://archive-api.open-meteo.com/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=temperature_2m_max,temperature_2m_min,precipitation_sum&timezone=Europe%2FMadrid'
{"latitude":42.565903,"longitude":0.13254787,"generationtime_ms":0.09775161743164062,"utc_offset_seconds":3600,"timezone":"Europe/Madrid","timezone_abbreviation":"GMT+1","elevation":1269.0,"daily_units":{"time":"iso8601","temperature_2m_max":"°C","temperature_2m_min":"°C","precipitation_sum":"mm"},"daily":{"time":["2026-10-18"],"temperature_2m_max":[11.4],"temperature_2m_min":[7.6],"precipitation_sum":[4.00]}}
```

Léela por partes. `daily` trae **una lista por variable**, y todas van a la par: la primera cifra de cada una es del primer día de `time`. Has pedido un día, así que cada lista tiene un dato: 11,4 grados de máxima, 7,6 de mínima y 4 litros por metro cuadrado. `daily_units` dice las unidades. Y `latitude` y `longitude` **no son las que pediste**: el servicio divide el mapa en celdas y contesta con el centro de la tuya.

Ahora, la misma petición al servicio de pruebas:

```
$ curl -s 'http://127.0.0.1:3004/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=temperature_2m_max,temperature_2m_min,precipitation_sum&timezone=Europe%2FMadrid'
{"latitude":42.6,"longitude":0.1,"generationtime_ms":0.1,"utc_offset_seconds":3600,"timezone":"Europe/Madrid","timezone_abbreviation":"GMT+1","elevation":300,"daily_units":{"time":"iso8601","temperature_2m_max":"°C","temperature_2m_min":"°C","precipitation_sum":"mm"},"daily":{"time":["2026-10-18"],"temperature_2m_max":[12.9],"temperature_2m_min":[7.2],"precipitation_sum":[0]}}
```

Los mismos nombres, en el mismo orden, con otras cifras. Por eso lo que programes contra uno vale para el otro: solo cambia la dirección.

**La documentación también se comprueba.** Dice que con `daily` hace falta `timezone`. Pero al pedir sin ella, el servicio real no protesta: contesta `200` y usa `GMT`, la hora de Londres en invierno. Sus días empiezan a otra hora que los tuyos, y nada te avisa. Ponla siempre.

**El error típico** es adivinar. Esto contesta el servicio real a una variable inventada:

```
$ curl -s 'https://archive-api.open-meteo.com/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=temperatura_maxima&timezone=Europe%2FMadrid'
{"error":true,"reason":"Invalid value: Cannot initialize ForecastVariableDaily from invalid String value temperatura_maxima"}
```

**Cómo se comprueba** que has entendido un servicio: con una petición suelta de `curl`, antes de escribir código.

### 2.2 La consulta, escrita por programa

Lo que va detrás del `?` se llama **consulta**. No la pegues a mano: `URLSearchParams` la construye a partir de un objeto y **codifica** lo que haga falta, es decir, cambia los signos que en una dirección significan otra cosa.

```js
// ejemplos/consulta.mjs — la consulta, escrita por programa
const params = new URLSearchParams({
  latitude: 42.57, longitude: 0.06, start_date: '2026-10-18', end_date: '2026-10-18',
  daily: 'temperature_2m_max,temperature_2m_min,precipitation_sum', timezone: 'Europe/Madrid',
});
console.log(`${process.env.TIEMPO_URL}/v1/archive?${params}`);

// Lo que pasa al pegar un valor a mano: el signo + de una dirección es un espacio
const base = `${process.env.TIEMPO_URL}/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=precipitation_sum`;
const zona = 'Etc/GMT+1';
const pegada = await fetch(`${base}&timezone=${zona}`);
const escrita = await fetch(`${base}&${new URLSearchParams({ timezone: zona })}`);
console.log('pegada a mano:', pegada.status, '· escrita por programa:', escrita.status);
```

```
$ node --env-file=.env ejemplos/consulta.mjs
http://127.0.0.1:3004/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=temperature_2m_max%2Ctemperature_2m_min%2Cprecipitation_sum&timezone=Europe%2FMadrid
pegada a mano: 400 · escrita por programa: 200
```

En la primera línea, las comas son `%2C` y la barra es `%2F`. Es lo mismo que hacía `encodeURIComponent()` en la UD7, para todos los datos a la vez.

**El error típico** está en la segunda línea. `Etc/GMT+1` es una zona horaria que existe. Pero en una dirección el signo `+` significa espacio, así que pegada a mano llega como `Etc/GMT 1`, que no existe. **Cómo se comprueba:** imprime la dirección y léela, o pégala en `curl`.

### 2.3 El código de estado, y lo que hay dentro

`fetch` no lanza un error con un `400`. Ya lo sabes de tu API. Con un servicio ajeno olvidarlo sale más caro:

```js
// ejemplos/sin-mirar.mjs — dar por buena la respuesta, y mirarla
const direccion = `${process.env.TIEMPO_URL}/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=temperatura_maxima&timezone=Europe%2FMadrid`;
const respuesta = await fetch(direccion);
const cuerpo = await respuesta.json();
console.log('fetch no ha lanzado nada. ok:', respuesta.ok, '· código:', respuesta.status, '· motivo:', cuerpo.reason);
try {
  console.log(cuerpo.daily.temperature_2m_max[0]);
} catch (error) {
  console.log('Sin mirarlo:', error.name, '·', error.message);
}
```

```
$ node --env-file=.env ejemplos/sin-mirar.mjs
fetch no ha lanzado nada. ok: false · código: 400 · motivo: No existe la variable temperatura_maxima
Sin mirarlo: TypeError · Cannot read properties of undefined (reading 'temperature_2m_max')
```

El servicio explicó el problema: esa variable no existe. Pero quien no mira `ok` recibe la segunda línea, un `TypeError` que habla de `undefined` y no nombra ni el servicio ni la variable.

**Un `200` tampoco basta.** Puede venir bien y no traer lo que ibas a usar:

```js
// ejemplos/falta-una-variable.mjs — un 200 al que le falta lo que ibas a usar
const pedir = async (variables) => {
  const params = new URLSearchParams({ latitude: 42.57, longitude: 0.06, start_date: '2026-10-18', end_date: '2026-10-18', daily: variables, timezone: 'Europe/Madrid' });
  const respuesta = await fetch(`${process.env.TIEMPO_URL}/v1/archive?${params}`);
  return { codigo: respuesta.status, daily: (await respuesta.json()).daily };
};
for (const variables of ['temperature_2m_max,precipitation_sum', 'precipitation_sum']) {
  const { codigo, daily } = await pedir(variables);
  const maxima = daily.temperature_2m_max?.[0];
  console.log(`${codigo} · sin mirar: «Máxima: ${maxima} °C» · ¿es del día pedido? ${daily.time[0] === '2026-10-18'} · ¿es un número? ${Number.isFinite(maxima)}`);
}
```

```
$ node --env-file=.env ejemplos/falta-una-variable.mjs
200 · sin mirar: «Máxima: 12.9 °C» · ¿es del día pedido? true · ¿es un número? true
200 · sin mirar: «Máxima: undefined °C» · ¿es del día pedido? true · ¿es un número? false
```

En la segunda petición nadie pidió la máxima. No hay error: hay un «undefined °C» camino de tu página. De ahí la regla del apartado: **lo que llega de fuera se mira antes de usarlo.** Dos preguntas bastan aquí: ¿es del día que pedí? ¿Son números? `Number.isFinite()` contesta la segunda: da `false` con `undefined`, con `null` y con un texto.

**El error típico** es escribir `daily.temperature_2m_max[0]` y seguir. **Cómo se comprueba:** con dos mandos. `modo=vacio` contesta `200` sin ningún dato, y `modo=nulos`, con `null` en vez de cifras.

### 2.4 Cuando tarda, y cuando no es JSON

**Lo que tarda el otro lo espera quien te pregunta a ti.** Sin un límite, `fetch` puede aguantar minutos. `AbortSignal.timeout(500)` crea una señal que salta a los 500 milisegundos; se la pasas a `fetch` y la petición se corta. Con el servicio en `modo=lento&ms=2000`:

```js
// ejemplos/espera.mjs — con el servicio en modo lento (2 segundos): sin tiempo de espera y con él
const direccion = `${process.env.TIEMPO_URL}/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18`;
async function cronometrar(rotulo, opciones) {
  const inicio = Date.now();
  let final;
  try {
    final = `código ${(await fetch(direccion, opciones)).status}`;
  } catch (error) {
    final = error.name;
  }
  console.log(`${rotulo}: ${final}, en torno a ${Math.round((Date.now() - inicio) / 500) / 2} s`);
}
await cronometrar('sin tiempo de espera', {});
await cronometrar('con AbortSignal.timeout(500)', { signal: AbortSignal.timeout(500) });
```

```
$ node --env-file=.env ejemplos/espera.mjs
sin tiempo de espera: código 200, en torno a 2 s
con AbortSignal.timeout(500): TimeoutError, en torno a 0.5 s
```

El `TimeoutError` se recoge con `catch`, como cualquier otro.

**Y entre tu servidor y el otro hay intermediarios.** Cuando uno falla, contesta una página pensada para personas. Con `modo=html`:

```js
// ejemplos/no-es-json.mjs — con el servicio en modo html
const respuesta = await fetch(`${process.env.TIEMPO_URL}/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18`);
console.log(respuesta.status, respuesta.headers.get('content-type'));
try {
  await respuesta.json();
} catch (error) {
  console.log(error.name, '·', error.message);
}
```

```
$ node --env-file=.env ejemplos/no-es-json.mjs
502 text/html; charset=utf-8
SyntaxError · Unexpected token '<', "<html><bod"... is not valid JSON
```

`respuesta.json()` esperaba una llave y encontró el `<` de una etiqueta. Cuando veas ese mensaje, no busques en tu JSON: ha llegado HTML.

**El error típico** es dejar `respuesta.json()` fuera del `try`. **Cómo se comprueba:** con esos dos mandos.

### 2.5 La cuota

El servicio dice en sus cabeceras cuánto te queda. Estas son reales:

```
X-RateLimit-Limit: 600.0
X-RateLimit-Remaining: 599.0
X-RateLimit-Window: 60
```

`Limit` es el máximo; `Window`, los segundos de la ventana; `Remaining`, lo que queda en ella. Son 600 peticiones por minuto, como decía la ficha. Al pasarte, un servicio contesta `429`, «demasiadas peticiones», y puede decir cuánto esperar en la cabecera `Retry-After`. Eso lo vemos **solo con el doble**: provocarlo en un servicio ajeno es abusar de él. Con `modo=429&deja=3`:

```js
// ejemplos/cuota.mjs — cinco peticiones seguidas a un servicio que solo deja tres
for (let i = 1; i <= 5; i += 1) {
  const respuesta = await fetch(`${process.env.TIEMPO_URL}/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18`);
  const quedan = Number(respuesta.headers.get('x-ratelimit-remaining'));
  const espera = respuesta.headers.get('retry-after');
  console.log(`petición ${i}: ${respuesta.status} · quedan ${quedan}${espera ? ` · espera ${espera} segundos` : ''}`);
}
```

```
$ node --env-file=.env ejemplos/cuota.mjs
petición 1: 200 · quedan 2
petición 2: 200 · quedan 1
petición 3: 200 · quedan 0
petición 4: 429 · quedan 0 · espera 60 segundos
petición 5: 429 · quedan 0 · espera 60 segundos
```

**El error típico** es un bucle mal cerrado. Y no lo pagas tú solo: el aula sale a internet con la misma dirección, y la cuota que gasta un equipo la pierden todos. **Cómo se comprueba:** `curl -s http://127.0.0.1:3004/_contador` dice cuántas peticiones ha recibido el servicio de pruebas. Con `?cero=1` vuelve a contar desde cero.

### 2.6 La misma petición con una librería: `axios`

`axios` hace lo que `fetch`, con parte del trabajo resuelto. Creas un **cliente** con lo que se repite, la dirección y el tiempo de espera, y le pasas los parámetros en un objeto. El JSON llega convertido, en `data`.

```js
// ejemplos/con-axios.mjs — la misma petición, buena y mala, con fetch y con axios
import axios from 'axios';

const cliente = axios.create({ baseURL: process.env.TIEMPO_URL, timeout: 1500 });
const params = { latitude: 42.57, longitude: 0.06, start_date: '2026-10-18', end_date: '2026-10-18', daily: 'precipitation_sum', timezone: 'Europe/Madrid' };

const buena = await cliente.get('/v1/archive', { params });
console.log('axios, bien:', buena.status, '· los datos ya convertidos, en data:', buena.data.daily.time[0]);

const mala = await fetch(`${process.env.TIEMPO_URL}/v1/archive?${new URLSearchParams({ ...params, daily: 'lluvia' })}`);
console.log('fetch, con un 400: no lanza. ok:', mala.ok);
try {
  await cliente.get('/v1/archive', { params: { ...params, daily: 'lluvia' } });
} catch (error) {
  console.log('axios, con un 400: lanza', error.name, '· error.response.status:', error.response.status, '· error.response.data.reason:', error.response.data.reason);
}
```

```
$ node --env-file=.env ejemplos/con-axios.mjs
axios, bien: 200 · los datos ya convertidos, en data: 2026-10-18
fetch, con un 400: no lanza. ok: false
axios, con un 400: lanza AxiosError · error.response.status: 400 · error.response.data.reason: No existe la variable lluvia
```

`{ ...params, daily: 'lluvia' }` es una copia de `params` con un dato cambiado. La diferencia importante es la última línea: **con un `400`, `axios` sí lanza un error**. Lo que contestó el otro va dentro, en `error.response`. Si no llegó a contestar, `error.response` no existe, y `error.code` dice por qué.

| | `fetch` | `axios` |
|---|---|---|
| Un `400` o un `500` | No lanza: miras `ok` | Lanza: `error.response.status` |
| Se agota el tiempo | `TimeoutError` | `error.code` vale `ECONNABORTED` |
| Nadie contesta | `TypeError`, con la causa dentro | `error.code` vale `ECONNREFUSED` |
| Llega HTML con un `200` | `json()` lanza | **No lanza:** `data` es el texto |

**El error típico** es tratarlos igual: buscar `ok` en una respuesta de `axios`, o esperar que `fetch` lance. La última fila tiene trampa: con `axios` también hay que mirar lo que llega. **Cómo se comprueba:** haz fallar los dos y compara, como en el ejemplo.

### 2.7 Qué contestas tú cuando falla el otro

Tu aplicación también es un servicio, y quien la usa merece saber de quién es el fallo. Un `500` dice «he fallado yo». Hay tres códigos para decir «ha fallado otro»:

| Código | Qué dice | Cuándo |
|---|---|---|
| `502` Bad Gateway | He preguntado a otro y no me ha dado nada que sirva | No contesta, contesta un error o contesta algo raro |
| `503` Service Unavailable | Ahora no puedo; prueba más tarde | Se ha agotado la cuota. Lleva `Retry-After` |
| `504` Gateway Timeout | He preguntado a otro y tarda demasiado | Ha saltado el tiempo de espera |

El módulo `fuentes/pedir.mjs`, que se te da hecho, ya trabaja así para la API del club. Es el `fetch` de la [guía](../recursos/javascript-servidor-desde-cero.md#fetch), con cada precaución puesta. Ábrelo:

```js
// fuentes/pedir.mjs — pedir JSON a otra máquina sin fiarse de ella. Lo usan las demás fuentes

// Un fallo que no es nuestro: lleva el código con el que contestará nuestra aplicación
export class ErrorDeFuente extends Error {
  constructor(estado, mensaje, cabeceras = {}) {
    super(mensaje);
    this.estado = estado;
    this.cabeceras = cabeceras;
  }
}

// Devuelve los datos, o null si la otra máquina dice que eso no existe. Con cualquier otro fallo, lanza un ErrorDeFuente
export async function pedirJson(direccion, quien, espera = 1500) {
  let respuesta;
  try {
    respuesta = await fetch(direccion, { signal: AbortSignal.timeout(espera) });
  } catch (error) {
    if (error.name === 'TimeoutError') throw new ErrorDeFuente(504, `${quien} tarda demasiado`);
    throw new ErrorDeFuente(502, `${quien} no contesta`);
  }
  if (respuesta.status === 404) return null;
  if (!respuesta.ok) throw new ErrorDeFuente(502, `${quien} ha contestado un error`);
  try {
    return await respuesta.json();
  } catch (error) {
    if (error.name === 'TimeoutError') throw new ErrorDeFuente(504, `${quien} tarda demasiado`);
    throw new ErrorDeFuente(502, `${quien} ha contestado algo que no es JSON`);
  }
}
```

Dos cosas importan. **`ErrorDeFuente`** es una [clase de error propia](../recursos/javascript-servidor-desde-cero.md#clases), como el `ErrorDeApi` de la UD7: lleva el código con el que contestará tu aplicación. Y **`pedirJson()`** convierte cada fallo de los que has visto en uno de esos errores, así que quien la usa no tiene que recordarlos. Un `404` no es un fallo de la fuente: es su manera de decir que eso no existe, y la función devuelve `null`.

**El error típico** es reenviar lo que dijo el otro. Si el servicio te contesta `401` porque tu clave está mal y tú devuelves ese `401`, quien te pregunta creerá que la clave que falta es la suya. **Cómo se comprueba:** provoca cada fallo con su mando y mira el código que sale.

### 2.8 Tu fichero: `fuentes/tiempo.mjs`

Con todo lo anterior, escribe el módulo que pide el tiempo de un lugar y un día. Usa `axios`:

```js
// fuentes/tiempo.mjs — la fuente de un tercero: el tiempo que hizo en un lugar y un día
import axios from 'axios';
import { ErrorDeFuente } from './pedir.mjs';

const QUIEN = 'El servicio del tiempo';
const VARIABLES = ['temperature_2m_max', 'temperature_2m_min', 'precipitation_sum'];

const cliente = axios.create({
  baseURL: process.env.TIEMPO_URL,
  timeout: Number(process.env.TIEMPO_ESPERA ?? 1500),
});

// axios lanza un error si el código no es de la familia del 200. Aquí se traduce al código con el que contestaremos nosotros
function traducir(error) {
  if (error.code === 'ECONNABORTED' || error.code === 'ETIMEDOUT') return new ErrorDeFuente(504, `${QUIEN} tarda demasiado`);
  if (!error.response) return new ErrorDeFuente(502, `${QUIEN} no contesta`);
  if (error.response.status === 429) {
    return new ErrorDeFuente(503, `${QUIEN} ha cortado por exceso de peticiones`, { 'Retry-After': error.response.headers['retry-after'] ?? '60' });
  }
  return new ErrorDeFuente(502, `${QUIEN} ha contestado un error`);
}

const guardado = new Map();                                 // lo que ya se ha pedido, mientras el programa esté en marcha

export async function tiempoDe(lugar, fecha) {
  const llave = `${lugar.codigo}|${fecha}`;
  if (guardado.has(llave)) return guardado.get(llave);

  const params = {
    latitude: lugar.latitud, longitude: lugar.longitud, start_date: fecha, end_date: fecha,
    daily: VARIABLES.join(','), timezone: 'Europe/Madrid',
  };
  if (process.env.TIEMPO_CLAVE) params.apikey = process.env.TIEMPO_CLAVE;      // la clave la pone el servidor

  let datos;
  try {
    ({ data: datos } = await cliente.get('/v1/archive', { params }));
  } catch (error) {
    throw traducir(error);
  }

  // Lo que llega de fuera se mira antes de usarlo: que sea del día pedido y que traiga las tres cifras
  const cifras = VARIABLES.map((variable) => datos?.daily?.[variable]?.[0]);
  if (datos?.daily?.time?.[0] !== fecha || !cifras.every(Number.isFinite)) {
    throw new ErrorDeFuente(502, `${QUIEN} no trae los datos de ese día`);
  }
  const [maxima, minima, lluvia_mm] = cifras;
  const tiempo = { maxima, minima, lluvia_mm };
  guardado.set(llave, tiempo);
  return tiempo;
}
```

- **`cliente`** lee la dirección y la espera del `.env`. Para hablar con el servicio real no se toca el código.
- **`traducir()`** hace con los errores de `axios` lo que `pedirJson()` hace con los de `fetch`. Mira primero si se agotó el tiempo, después si hubo respuesta y después su código.
- **`guardado`** es un `Map`, una colección de parejas llave y valor. Lo que pasó un día ya no cambia: la segunda vez se contesta de ahí. La llave junta el lugar y la fecha.
- **La clave** la añade el servidor, y solo si existe. El servicio real no la necesita.
- **`({ data: datos } = await …)`** saca `data` de la respuesta y lo guarda en `datos`, que ya estaba declarada. Por eso lleva paréntesis.
- **`datos?.daily?.[variable]?.[0]`** lee paso a paso. Donde falte algo, el resultado es `undefined`, sin lanzar nada. La comprobación viene en la línea siguiente.
- **`guardado.set()` está al final.** Solo se guarda lo que ha pasado todas las comprobaciones: un fallo nunca se queda guardado.

Pruébalo con `ejemplos/probar-tiempo.mjs`, que pide el tiempo de Fanlo, el municipio del que parte la salida 3:

```
$ node --env-file=.env ejemplos/probar-tiempo.mjs
{ maxima: 18.5, minima: 9.6, lluvia_mm: 0 }
```

Y ahora, un fallo detrás de otro:

```
$ curl -s -o /dev/null 'http://127.0.0.1:3004/_mando?modo=500'
$ node --env-file=.env ejemplos/probar-tiempo.mjs
Contestaríamos 502: El servicio del tiempo ha contestado un error
$ curl -s -o /dev/null 'http://127.0.0.1:3004/_mando?modo=429'
$ node --env-file=.env ejemplos/probar-tiempo.mjs
Contestaríamos 503: El servicio del tiempo ha cortado por exceso de peticiones · Retry-After: 60
$ curl -s -o /dev/null 'http://127.0.0.1:3004/_mando?modo=vacio'
$ node --env-file=.env ejemplos/probar-tiempo.mjs
Contestaríamos 502: El servicio del tiempo no trae los datos de ese día
$ curl -s -o /dev/null 'http://127.0.0.1:3004/_mando?modo=lento&ms=3000'
$ node --env-file=.env ejemplos/probar-tiempo.mjs
Contestaríamos 504: El servicio del tiempo tarda demasiado
$ TIEMPO_URL=http://127.0.0.1:3999 node --env-file=.env ejemplos/probar-tiempo.mjs
Contestaríamos 502: El servicio del tiempo no contesta
```

Cinco problemas distintos, y en cada uno una frase que se entiende y un código que dice de quién es la culpa. Fíjate en `modo=vacio`: el servicio contestó `200`, y lo cazó tu comprobación. Al terminar, devuelve el servicio a `modo=normal`.

**Una vez, contra el servicio real.** Una variable escrita delante de la orden manda sobre la del `.env`. Hazlo una sola vez. Si la red en la que estás no llega, te lo dirá con un `502` o un `504`, y puedes seguir sin él:

```
$ TIEMPO_URL=https://archive-api.open-meteo.com TIEMPO_CLAVE= node --env-file=.env ejemplos/probar-tiempo.mjs
```

Aquí las cifras ya son las que hubo. No tienen por qué coincidir con las de 2.1: aquella petición era para otro punto.

**Ejercicios del apartado 2.**

- **E4. [casa]** Escribe `consumidores/luz.mjs`, que enseñe el viento máximo y las horas de luz del día de la salida 5. La salida se la pides a la API del club con `unaSalida()`, de `fuentes/club.mjs`, y el tiempo, al servicio de pruebas con `pedirJson()` y `URLSearchParams`. El lugar es Sallent de Gállego (latitud 42.77188419, longitud -0.331946326). Las variables son `wind_speed_10m_max` y `daylight_duration`; la segunda viene en segundos y hay que enseñarla en horas y minutos. Entrega el guion y su salida.
- **E5. [clase]** Haz una tabla con los modos `400`, `html`, `vacio` y `lento`. Para cada uno, qué pasa si pides con `fetch` sin ninguna precaución (¿lanza?, ¿en qué línea?, ¿qué mensaje?) y qué hace `tiempoDe()`. Señala el modo en que `ok` es `true` y aun así el dato no sirve. Provócalos: no vale copiarlos de los apuntes.
- **E6. [casa]** Escribe `consumidores/semana.mjs` con un cliente de `axios`. Pide de una vez los siete días que acaban en la fecha de la salida 9, en Tarazona (latitud 41.90518967, longitud -1.727294628), y enseña la lluvia total y el día que más llovió. Si el servicio tarda, corta por cuota o falla de otra manera, tiene que decirlo con una frase distinta en cada caso. Entrega el guion y sus cuatro salidas.

<div style="page-break-before: always;"></div>

## Apartado 3. Un fichero de datos abiertos: leerlo, limpiarlo y quedarse con lo que hace falta

`tiempoDe()` necesita unas coordenadas, y la memoria, una altitud. Las dos están en `datos/municipios.csv`. Este apartado convierte ese fichero, que no está hecho para ti, en uno pequeño que sí lo está. Al final escribes `construir-lugares.mjs`.

### 3.1 Qué son los datos abiertos, y qué trae este fichero

**Los datos abiertos son ficheros que publica una administración para que cualquiera los reutilice**, con una licencia que dice cómo. El Nomenclátor trae todos los municipios de España. El tuyo es un **extracto**: los 731 de Aragón y ocho de sus columnas, con los valores como vienen. Eso también lo dice su ficha, porque quien publica un recorte tiene que avisar. Sus primeras líneas:

```
$ node -e "console.log(new TextDecoder('windows-1252').decode(fs.readFileSync('datos/municipios.csv')).split('\r\n').slice(0, 4).join('\n'))"
COD_INE;PROVINCIA;NOMBRE_ACTUAL;POBLACION_MUNI;SUPERFICIE;LONGITUD_ETRS89_REGCAN95;LATITUD_ETRS89_REGCAN95;ALTITUD
22001000000;Huesca;Abiego;259;3819,1585;-0,070944052;42,1219257;539
22002000000;Huesca;Abizanda;161;4483,8534;0,197401505;42,24241051;624
22003000000;Huesca;Adahuesca;196;5246,8787;-0,008354713;42,14692006;616
```

`COD_INE` es el código oficial de cada municipio. `ALTITUD` viene en metros; `SUPERFICIE`, en hectáreas; y las coordenadas, en grados, con nombres de columna muy largos.

**El error típico** es abrir el fichero con una hoja de cálculo para echarle un vistazo y guardarlo. El programa lo escribe a su manera, y el fichero ya no es el que publicaron. **Cómo se comprueba:** ábrelo solo con VS Code y, con la carpeta ya confirmada en un commit, mira `git status`: `datos/municipios.csv` no tiene que salir como modificado.

### 3.2 Un CSV de verdad, y la librería que lo lee

Un **CSV** es una tabla escrita como texto: una fila por línea y un separador entre columnas. Las siglas hablan de comas, pero aquí el separador es el punto y coma, porque la coma ya se usa en los decimales. Parece fácil partirlo a mano:

```js
// ejemplos/csv-a-mano.mjs — partir el fichero a mano, y con la librería
import { readFileSync } from 'node:fs';
import { parse } from 'csv-parse/sync';

const texto = new TextDecoder('windows-1252').decode(readFileSync('datos/municipios.csv'));
const lineas = texto.trimEnd().split('\n').map((linea) => linea.split(';'));
console.log('a mano · filas:', lineas.length - 1, '· columnas de cada una:', [...new Set(lineas.map((linea) => linea.length))].join(' y '));
console.log('a mano · la última columna se llama', JSON.stringify(lineas[0].at(-1)));

const filas = parse(texto, { delimiter: ';', columns: true });
console.log('con csv-parse · filas:', filas.length, '· la última columna se llama', JSON.stringify(Object.keys(filas[0]).at(-1)));
console.log(filas.find((fila) => fila.COD_INE === '22107000000'));
```

```
$ node ejemplos/csv-a-mano.mjs
a mano · filas: 731 · columnas de cada una: 8
a mano · la última columna se llama "ALTITUD\r"
con csv-parse · filas: 731 · la última columna se llama "ALTITUD"
{
  COD_INE: '22107000000',
  PROVINCIA: 'Huesca',
  NOMBRE_ACTUAL: 'Fanlo',
  POBLACION_MUNI: '113',
  SUPERFICIE: '18705,7',
  LONGITUD_ETRS89_REGCAN95: '-0,021242787',
  LATITUD_ETRS89_REGCAN95: '42,58707013',
  ALTITUD: '1355'
}
```

A mano salen 731 filas de ocho columnas. Todo bien, salvo una letra: la última columna se llama `ALTITUD\r`. Windows termina las líneas con dos caracteres, `\r\n`, y al partir por `\n` el otro se queda pegado. `fila.ALTITUD` no existe, y en pantalla no se ve por qué.

`parse()`, de `csv-parse`, sabe de finales de línea. `delimiter` es el separador, y `columns: true` usa la primera línea como nombres: cada fila llega como un objeto. Mira los valores: **todos son texto**, también `'1355'`. La librería parte la tabla; entender lo que hay dentro sigue siendo cosa tuya.

**El error típico** es fiarse de `split(';')` porque hoy funciona. En otros ficheros, no en este, hay textos entre comillas con un separador dentro, y esas filas se rompen. **Cómo se comprueba:** cuenta las columnas de cada fila y enseña la cabecera con `JSON.stringify()`, que hace visible lo que no se ve.

### 3.3 La codificación, y una letra invisible

Un fichero guarda bytes, no letras. La **codificación** es la tabla que dice qué letra es cada byte. Tú escribes en UTF-8. Muchos ficheros españoles vienen en otra más antigua, `windows-1252`:

```js
// ejemplos/codificacion.mjs — los mismos bytes, leídos de dos maneras
import { readFileSync } from 'node:fs';

const bytes = readFileSync('datos/municipios.csv');
for (const codificacion of ['utf-8', 'windows-1252']) {
  const texto = new TextDecoder(codificacion).decode(bytes);
  const linea = texto.split('\r\n').find((una) => una.startsWith('22024000000'));
  console.log(codificacion.padEnd(12), '·', linea.split(';')[2], '· letras rotas en todo el fichero:', texto.split('\ufffd').length - 1);
}
```

```
$ node ejemplos/codificacion.mjs
utf-8        · Alqu�zar · letras rotas en todo el fichero: 235
windows-1252 · Alquézar · letras rotas en todo el fichero: 0
```

`readFileSync()` sin segundo argumento devuelve los bytes, y `TextDecoder` los convierte con la tabla que le digas. Con la equivocada no salta ningún error: donde no entiende un byte pone `�`, y la letra original se pierde.

La otra sorpresa es la **marca de orden de bytes**, o BOM. Es la misma que estropeaba el `.env`: una letra invisible al principio, que añaden algunos programas al guardar en UTF-8. Tu fichero no la trae. Así quedaría si alguien lo volviera a guardar con una hoja de cálculo:

```js
// ejemplos/marca-invisible.mjs — lo que pasa si alguien vuelve a guardar el fichero como «CSV UTF-8» con una hoja de cálculo
import { readFileSync } from 'node:fs';
import { parse } from 'csv-parse/sync';

const guardado = '\ufeff' + new TextDecoder('windows-1252').decode(readFileSync('datos/municipios.csv'));
for (const bom of [false, true]) {
  const [fila] = parse(guardado, { delimiter: ';', columns: true, bom });
  const primera = Object.keys(fila)[0];
  console.log(`bom: ${bom} · primera columna: ${primera.replace('\ufeff', '<marca>')} · letras: ${primera.length} · fila.COD_INE: ${fila.COD_INE}`);
}
```

```
$ node ejemplos/marca-invisible.mjs
bom: false · primera columna: <marca>COD_INE · letras: 8 · fila.COD_INE: undefined
bom: true · primera columna: COD_INE · letras: 7 · fila.COD_INE: 22001000000
```

El nombre de la primera columna tiene ocho letras en vez de siete. `bom: true` le dice a la librería que la quite.

**El error típico** es leer con `readFileSync(fichero, 'utf8')`, por costumbre. **Cómo se comprueba:** busca un nombre con tilde o eñe y cuenta cuántos `�` hay en todo el texto. Tiene que haber cero.

### 3.4 Los números que parecen números

```js
// ejemplos/numeros.mjs — los números, escritos con coma decimal
import { readFileSync } from 'node:fs';
import { parse } from 'csv-parse/sync';

const filas = parse(new TextDecoder('windows-1252').decode(readFileSync('datos/municipios.csv')), { delimiter: ';', columns: true });
const aNumero = (texto) => Number(texto.replace(',', '.'));
const { NOMBRE_ACTUAL: nombre, LATITUD_ETRS89_REGCAN95: latitud } = filas.find((fila) => fila.COD_INE === '22107000000');
console.log(nombre, '· en el fichero:', latitud, '· Number():', Number(latitud), '· parseFloat():', parseFloat(latitud), '· aNumero():', aNumero(latitud));
const suma = (convertir) => filas.reduce((total, fila) => total + convertir(fila.SUPERFICIE), 0);
console.log('suma de superficies (ha) · Number():', suma(Number), '· parseFloat():', suma(parseFloat), '· aNumero():', suma(aNumero).toFixed(2));

// Avisos generales: nuestro fichero no trae ni puntos de millares ni códigos que empiecen por cero, pero otros sí
console.log("Number('1.234'):", Number('1.234'), "· Number('01001000000'):", Number('01001000000'));
```

```
$ node ejemplos/numeros.mjs
Fanlo · en el fichero: 42,58707013 · Number(): NaN · parseFloat(): 42 · aNumero(): 42.58707013
suma de superficies (ha) · Number(): NaN · parseFloat(): 4771353 · aNumero(): 4771726.15
Number('1.234'): 1.234 · Number('01001000000'): 1001000000
```

`Number()` solo entiende el punto decimal. Con `42,58707013` da `NaN`, «no es un número», y se ve enseguida. **`parseFloat()` es peor, porque parece que lo arregla:** lee hasta la coma y se calla. Fanlo se queda en la latitud 42, a unos 65 kilómetros de donde está, y el servicio del tiempo te contestará tan tranquilo con el tiempo de otro sitio. La función `aNumero()` cambia la coma por un punto antes de convertir.

La última línea son dos **avisos generales**. En este fichero no pasa ninguno de los dos, pero los encontrarás en otros:

- Si los miles llevan punto, `Number('1.234')` da 1,234 sin avisar.
- **Un código no es un número**, aunque esté hecho de cifras. Los de Álava empiezan por `01`: convertidos, pierden el cero y ya no casan con nada. Los códigos se dejan como texto.

**El error típico** es convertir y no volver a mirar. **Cómo se comprueba:** suma una columna y compara con la misma suma hecha en una hoja de cálculo, sobre una copia. Es la segunda línea de la salida.

### 3.5 Tu fichero: `construir-lugares.mjs`

De 731 municipios necesitas diez, y de ocho columnas, cinco. Guardar solo eso, limpio y con tus nombres, es crear un **repositorio propio** a partir de uno ajeno. Lo escribe un guion:

```js
// construir-lugares.mjs — lee el fichero de datos abiertos y escribe datos/lugares.json. Se lanza desde ud8/ con: npm run lugares
// Se puede lanzar las veces que haga falta: con los mismos datos, escribe siempre lo mismo.
import { readFileSync, writeFileSync } from 'node:fs';
import { parse } from 'csv-parse/sync';

// Cómo se llaman en el fichero las cinco columnas que hacen falta. Las demás no se guardan
const COLUMNAS = { codigo: 'COD_INE', nombre: 'NOMBRE_ACTUAL', altitud: 'ALTITUD', latitud: 'LATITUD_ETRS89_REGCAN95', longitud: 'LONGITUD_ETRS89_REGCAN95' };

// '-0,62' → -0.62. Si el texto no es un número con coma decimal, se para
function aNumero(texto) {
  if (!/^-?\d+(,\d+)?$/.test(texto)) throw new Error(`«${texto}» no es un número con coma decimal`);
  return Number(texto.replace(',', '.'));
}

const texto = new TextDecoder('windows-1252').decode(readFileSync('datos/municipios.csv'));
const filas = parse(texto, { delimiter: ';', columns: true });
const sinColumna = Object.values(COLUMNAS).filter((columna) => !(columna in (filas[0] ?? {})));
if (sinColumna.length > 0) throw new Error('El fichero no trae estas columnas: ' + sinColumna.join(', '));

const usados = new Set(Object.values(JSON.parse(readFileSync('datos/salidas-municipios.json', 'utf8'))));
const lugares = filas
  .filter((fila) => usados.has(fila[COLUMNAS.codigo]))
  .map((fila) => ({
    codigo: fila[COLUMNAS.codigo],
    nombre: fila[COLUMNAS.nombre],
    altitud_m: aNumero(fila[COLUMNAS.altitud]),
    latitud: aNumero(fila[COLUMNAS.latitud]),
    longitud: aNumero(fila[COLUMNAS.longitud]),
  }))
  .sort((a, b) => a.codigo.localeCompare(b.codigo));

writeFileSync('datos/lugares.json', JSON.stringify(lugares, null, 2) + '\n');
console.log(`${filas.length} municipios leídos, ${lugares.length} guardados en datos/lugares.json`);
const perdidos = [...usados].filter((codigo) => !lugares.some((lugar) => lugar.codigo === codigo));
if (perdidos.length > 0) console.log('Códigos que no están en el fichero: ' + perdidos.join(', '));
```

- **`COLUMNAS`** junta en un sitio los nombres del fichero ajeno. Si el año que viene cambian, se corrige una línea.
- **`aNumero()`** es la de antes, con un control: si el texto no es un número con coma decimal, se para. La expresión pide un signo opcional, cifras y, si acaso, una coma con más cifras. Con `1.234` lanzaría un error en vez de equivocarse.
- **`sinColumna`** comprueba que las cinco columnas están antes de tocar nada. Es lo mismo que hacías con el servicio del tiempo: mirar lo que llega.
- **`usados`** es un `Set`, una colección sin repetidos. Son los códigos de `datos/salidas-municipios.json`, la lista que dice de dónde parte cada salida. Eso solo lo sabe el club.
- **`.sort()`** ordena por código. Así dos pasadas escriben lo mismo, y Git no ve cambios donde no los hay.

Lánzalo dos veces. `cksum` calcula una **huella** del fichero, un número que cambia si cambia una letra:

```
$ npm run --silent lugares; cksum datos/lugares.json; npm run --silent lugares; cksum datos/lugares.json; head -n 8 datos/lugares.json
731 municipios leídos, 10 guardados en datos/lugares.json
2770197193 1456 datos/lugares.json
731 municipios leídos, 10 guardados en datos/lugares.json
2770197193 1456 datos/lugares.json
[
  {
    "codigo": "22006000000",
    "nombre": "Aisa",
    "altitud_m": 1036,
    "latitud": 42.67917094,
    "longitud": -0.620980715
  },
```

Once salidas tienen municipio apuntado, y hay diez lugares porque dos parten de Sallent de Gállego.

**Los errores típicos** son dos. Guardarlo todo «por si acaso»: pesa más, y si el original trajera datos de personas, ahora los tendrías tú. Y corregir `lugares.json` a mano: la próxima pasada borra tu cambio. Se corrige el guion o el dato de origen. **Cómo se comprueba:** las dos huellas son iguales, y cada lugar tiene cinco datos.

**Ejercicios del apartado 3.**

- **E7. [casa]** Escribe `consumidores/altitudes.mjs`, que lea `datos/municipios.csv` con `csv-parse` y conteste: (a) qué municipio está a más altitud, y a cuánta; (b) cuál saldría si compararas las altitudes como texto, sin convertirlas, y por qué; (c) cuántos municipios se quedarían en la latitud 42 justa con `parseFloat()`. Entrega el guion y su salida.
- **E8. [casa]** El club quiere también la superficie del municipio. Añádela a `lugares.json` con el nombre `superficie_ha`, como número, sin tocar el JSON a mano. Entrega el cambio de `construir-lugares.mjs`, tal como lo enseña `git diff`, y el lugar de Jaca antes y después.

<div style="page-break-before: always;"></div>

## Apartado 4. Tres fuentes, una respuesta: la aplicación híbrida

Tienes las tres fuentes preparadas: la API del club, tu fichero de lugares y el servicio del tiempo. Falta juntarlas. Al final de este apartado escribes `servidor.mjs`, y la memoria de la temporada funciona.

### 4.1 Todas las salidas: pasar las páginas

La API del club contesta de cinco en cinco, porque así la hiciste. Ahora estás al otro lado:

```js
// ejemplos/paginas.mjs — una página, y todas
import { todasLasSalidas } from '../fuentes/club.mjs';

const primera = await (await fetch(`${process.env.CLUB_URL}/api/salidas`)).json();
console.log(`la primera página trae ${primera.datos.length}, y total dice ${primera.total}`);
console.log('pasando las páginas:', (await todasLasSalidas()).length);
```

```
$ node --env-file=.env ejemplos/paginas.mjs
la primera página trae 5, y total dice 12
pasando las páginas: 12
```

`todasLasSalidas()` está en `fuentes/club.mjs`, que se te da hecho. Ábrelo y busca su bucle: pide una página, añade sus salidas a la lista y sigue mientras tenga menos de las que dice `total`. Si una página llega vacía, para. Sin esa salida, un `total` equivocado lo dejaría pidiendo para siempre.

**El error típico** es quedarse con la primera página. No falla nada: la memoria sale con cinco salidas y parece completa. **Cómo se comprueba:** compara cuántas tienes con `total`.

### 4.2 Casar dos fuentes: la llave

Para unir una salida con su municipio hace falta un dato que esté en los dos lados y no se repita. Ese dato se llama **llave**. El nombre parece una buena llave:

```js
// ejemplos/llave.mjs — casar las salidas con su municipio: por el nombre y por el código
import { readFileSync } from 'node:fs';
import { parse } from 'csv-parse/sync';

const filas = parse(new TextDecoder('windows-1252').decode(readFileSync('datos/municipios.csv')), { delimiter: ';', columns: true });
const nombres = JSON.parse(readFileSync('ejemplos/salidas-por-nombre.json', 'utf8'));          // como lo escribiría una persona
const codigos = JSON.parse(readFileSync('datos/salidas-municipios.json', 'utf8'));
const perdidos = nombres.filter((nombre) => !filas.some((fila) => fila.NOMBRE_ACTUAL === nombre));
console.log(`por el nombre: ${nombres.length - perdidos.length} de ${nombres.length} · se pierden: ${perdidos.join(' · ') || 'ninguno'}`);
const casados = Object.values(codigos).filter((codigo) => filas.some((fila) => fila.COD_INE === codigo));
console.log(`por el código: ${casados.length} de ${Object.keys(codigos).length}`);
```

```
$ node ejemplos/llave.mjs
por el nombre: 10 de 11 · se pierden: Aísa
por el código: 11 de 11
```

El club escribe «Aísa». El fichero oficial, `Aisa`, sin tilde. Para un programa son dos textos distintos, y esa salida se pierde sin avisar. **Se casa por código, y el nombre solo se enseña.** Es lo que hace `fuentes/lugares.mjs`, también dado:

```js
// fuentes/lugares.mjs — el repositorio propio: de dónde parte cada salida
import { readFileSync } from 'node:fs';

const leer = (fichero) => JSON.parse(readFileSync(fichero, 'utf8'));

const municipioDe = leer('datos/salidas-municipios.json');                     // { "1": "código del municipio", … }: lo sabe el club
const lugares = new Map(leer('datos/lugares.json').map((lugar) => [lugar.codigo, lugar]));

export const atribucionLugares = leer('datos/ficha-municipios.json').atribucion;

// Devuelve el lugar de una salida, o null si no se sabe
export function lugarDe(salidaId) {
  return lugares.get(municipioDe[salidaId]) ?? null;
}
```

`lugarDe(3)` busca primero el código del municipio de la salida 3 y, con él, su lugar. Si falta cualquiera de los dos pasos, devuelve `null`. Lee los ficheros una vez, al arrancar: si los cambias, reinicia la aplicación.

**El error típico** es arreglar la tilde y seguir casando por nombre: el siguiente fichero traerá otra diferencia. **Cómo se comprueba:** cuenta las que se quedan sin pareja, y que ninguna te sorprenda. Aquí es una, la salida 12, que nadie ha apuntado todavía.

### 4.3 Varias a la vez, y contestar con lo que se tiene

La memoria necesita once respuestas del servicio del tiempo. De una en una, los tiempos se suman. Se pueden lanzar todas juntas, y hay dos maneras de esperarlas. Con el servicio dejando pasar solo dos de tres:

```js
// ejemplos/varias-a-la-vez.mjs — tres peticiones a la vez a un servicio que solo contesta a dos
async function pedir(dia) {
  const respuesta = await fetch(`${process.env.TIEMPO_URL}/v1/archive?latitude=42.57&longitude=0.06&start_date=${dia}&end_date=${dia}`);
  if (!respuesta.ok) throw new Error(`código ${respuesta.status}`);
  return dia;
}
const mando = () => fetch(`${process.env.TIEMPO_URL}/_mando?modo=429&deja=2`);
const dias = ['2026-10-18', '2026-10-25', '2026-11-08'];

await mando();
try {
  console.log('Promise.all:', await Promise.all(dias.map(pedir)));
} catch (error) {
  console.log('Promise.all: lanza «' + error.message + '» y no da ninguna');
}
await mando();
const resultados = await Promise.allSettled(dias.map(pedir));
console.log('Promise.allSettled:', resultados.map((resultado) => resultado.status).sort().join(' · '));
```

```
$ node --env-file=.env ejemplos/varias-a-la-vez.mjs
Promise.all: lanza «código 429» y no da ninguna
Promise.allSettled: fulfilled · fulfilled · rejected
```

- **`Promise.all()`** espera a todas, pero si una falla lanza su error y pierdes también las buenas.
- **`Promise.allSettled()`** espera a que todas acaben, bien o mal, y nunca lanza. Devuelve un objeto por promesa, en el mismo orden: `status` vale `fulfilled` y trae `value`, o vale `rejected` y trae `reason`.

¿Cuál usar? Depende de si la respuesta sirve incompleta. Una memoria con once salidas y diez temperaturas sirve. Así que se contesta con lo que se tiene **y se dice cuánto falta**.

**El error típico** es todo o nada. Y el contrario: contestar a medias y callárselo. **Cómo se comprueba:** la respuesta lleva dos recuentos, `con_tiempo` y `sin_tiempo`, que suman `total`. Este ejemplo deja un mando puesto: vuelve a `modo=normal` antes de seguir.

### 4.4 Tu fichero: `servidor.mjs`

```js
// servidor.mjs — «La memoria de la temporada»: una aplicación híbrida. Se arranca desde ud8/ con: npm start
// Junta tres fuentes: la API del club, el repositorio propio de lugares y el servicio del tiempo.
import express from 'express';
import { ErrorDeFuente } from './fuentes/pedir.mjs';
import { todasLasSalidas, unaSalida } from './fuentes/club.mjs';
import { atribucionLugares, lugarDe } from './fuentes/lugares.mjs';
import { tiempoDe } from './fuentes/tiempo.mjs';

const app = express();
app.disable('x-powered-by');
app.use(express.static('publico'));                         // la página que enseña la memoria

const fuentes = [atribucionLugares, process.env.TIEMPO_ATRIBUCION];            // quien usa datos de otros, lo dice

// GET /api/salidas/3/tiempo — una salida, con el lugar del que partió y el tiempo que hizo
app.get('/api/salidas/:id/tiempo', async (req, res) => {
  const salida = /^[1-9][0-9]*$/.test(req.params.id) ? await unaSalida(req.params.id) : null;
  if (salida === null) return res.status(404).json({ error: 'Esa salida no existe' });
  const lugar = lugarDe(salida.id);
  const tiempo = lugar ? await tiempoDe(lugar, salida.fecha) : null;
  res.json({ ...resumen(salida, lugar), tiempo, fuentes });
});

// GET /api/memoria — todas las salidas. Si falta el tiempo de alguna, se contesta con lo que hay y se dice
app.get('/api/memoria', async (req, res) => {
  const salidas = await todasLasSalidas();
  const resultados = await Promise.allSettled(salidas.map((salida) => {
    const lugar = lugarDe(salida.id);
    return lugar ? tiempoDe(lugar, salida.fecha) : null;
  }));
  const datos = salidas.map((salida, i) => ({ ...resumen(salida, lugarDe(salida.id)), tiempo: resultados[i].value ?? null }));
  const con_tiempo = datos.filter((fila) => fila.tiempo !== null).length;
  res.json({ total: datos.length, con_tiempo, sin_tiempo: datos.length - con_tiempo, datos, fuentes });
});

function resumen(salida, lugar) {
  return { id: salida.id, salida: salida.nombre, fecha: salida.fecha, lugar: lugar?.nombre ?? null, altitud_m: lugar?.altitud_m ?? null };
}

app.use((req, res) => res.status(404).json({ error: 'Esa ruta no existe' }));

// Lo que ha fallado. Si la culpa es de una fuente, se contesta su código; lo que ella haya dicho no sale de aquí
app.use((error, req, res, next) => {
  if (error instanceof ErrorDeFuente) return res.status(error.estado).set(error.cabeceras).json({ error: error.message });
  console.error('ERROR', error.name, error.message);
  res.status(500).json({ error: 'Error interno' });
});

const puerto = Number(process.env.PUERTO ?? 3003);
app.listen(puerto, '127.0.0.1', (error) => {
  if (error) {
    console.error(`No arranca: ${error.code}. ¿Hay otro programa en el puerto ${puerto}?`);
    process.exit(1);
  }
  console.log(`La memoria de la temporada, en http://127.0.0.1:${puerto}`);
});
```

- **Dos rutas, dos maneras de fallar.** La de una salida, si falla el tiempo, deja pasar el error: quien pregunta por el tiempo de una salida no quiere una respuesta sin él. La memoria usa `allSettled()` y sigue.
- **`.map()` con dos parámetros.** El segundo, `i`, es la posición. Sirve para buscar el resultado de cada salida, porque `resultados` está en el mismo orden que `salidas`.
- **`resultados[i].value ?? null`** cubre tres casos con una expresión: el tiempo llegó, la petición falló o la salida no tenía lugar.
- **`resumen()`** junta las dos primeras fuentes. Como la usan las dos rutas, los campos se llaman igual en ambas.
- **`app.use(express.static('publico'))`** sirve la página, como en la UD7.
- **El último middleware** convierte un `ErrorDeFuente` en su código. De lo que dijo la otra máquina no sale nada: podría llevar datos que no son para quien pregunta.

Arráncalo en el tercer terminal, con `npm start` desde `ud8/`. Abre un cuarto para las peticiones y pide la salida 3. Es la respuesta que viste en 1.1:

```
$ curl -s http://127.0.0.1:3003/api/salidas/3/tiempo
{"id":3,"salida":"Cañón de Añisclo","fecha":"2026-10-18","lugar":"Fanlo","altitud_m":1355,"tiempo":{"maxima":18.5,"minima":9.6,"lluvia_mm":0},"fuentes":["Obra derivada de NGMEP 2026 CC-BY 4.0 ign.es","Servicio de pruebas de la unidad: cifras inventadas"]}
```

Abre también `http://127.0.0.1:3003/`: la página pinta la memoria entera y, debajo, sus fuentes.

**El error típico** es envolver cada ruta en su propio `try`. Express ya lleva al último middleware lo que falle dentro de una función `async`. **Cómo se comprueba:** en el fichero no hay ningún `try`, y aun así ningún fallo contesta una traza.

### 4.5 Ponerla a prueba

**En clase, dos fallos:** el servicio del tiempo que corta y la API del club parada.

**Con el servicio del tiempo cortando** a la quinta petición, `modo=429&deja=4`:

```
$ node --env-file=.env ejemplos/recuento.mjs
código 200 · total 12 · con tiempo 4 · sin tiempo 8 · peticiones recibidas por el servicio del tiempo: 11
```

Un `200`, las doce salidas y cuatro con su tiempo. Reinicia la aplicación antes de cada prueba de fallos: lo que ya tiene guardado los taparía.

**Con la API del club parada:**

```
$ curl -s -i http://127.0.0.1:3003/api/salidas/3/tiempo
HTTP/1.1 502 Bad Gateway
Content-Type: application/json; charset=utf-8

{"error":"La API del club no contesta"}
```

Sin salidas no hay memoria, ni entera ni a medias. No todas las fuentes pesan lo mismo: sin el tiempo la aplicación contesta peor, y sin el club no contesta.

**En casa, otras dos pruebas.** No son fallos: son dos cosas que tu aplicación ya hace y que conviene ver.

**Pidiéndola dos veces seguidas**, con el servicio en `modo=normal`, la aplicación reiniciada y el contador a cero:

```
$ node --env-file=.env ejemplos/recuento.mjs; node --env-file=.env ejemplos/recuento.mjs
código 200 · total 12 · con tiempo 11 · sin tiempo 1 · peticiones recibidas por el servicio del tiempo: 11
código 200 · total 12 · con tiempo 11 · sin tiempo 1 · peticiones recibidas por el servicio del tiempo: 11
```

La segunda vez el servicio no ha recibido ninguna petición más. Eso es lo que hacía `guardado` en `tiempo.mjs`. Dura lo que dure el programa en marcha.

**Con el servicio pidiendo clave**, `modo=401`. Primero sin ella y después a través de tu aplicación:

```
$ curl -s -w '\ncódigo %{http_code}\n' 'http://127.0.0.1:3004/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18&daily=temperature_2m_max,temperature_2m_min,precipitation_sum&timezone=Europe%2FMadrid'
{"error":true,"reason":"Falta la clave o no vale"}
código 401
```

```
$ curl -s -i http://127.0.0.1:3003/api/salidas/3/tiempo
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"id":3,"salida":"Cañón de Añisclo","fecha":"2026-10-18","lugar":"Fanlo","altitud_m":1355,"tiempo":{"maxima":18.5,"minima":9.6,"lluvia_mm":0},"fuentes":["Obra derivada de NGMEP 2026 CC-BY 4.0 ign.es","Servicio de pruebas de la unidad: cifras inventadas"]}
```

La clave la ha puesto el servidor. Búscala en la respuesta: no está.

**El error típico** es probar solo cuando todo va bien. **Cómo se comprueba** una aplicación híbrida: apagando sus fuentes una a una y leyendo lo que contesta. Si la conectas al servicio real, cambia también `TIEMPO_ATRIBUCION` en el `.env`, para citar a quien da los datos: `Datos del tiempo: Open-Meteo.com, CC-BY`.

**Ejercicios del apartado 4.**

- **E9. [a la vuelta]** La memoria crece. (a) La salida 12 parte de Jaca: apúntalo en `datos/salidas-municipios.json`. ¿Hace falta volver a lanzar `npm run lugares`? ¿Por qué? (b) Crea por la API del club, con tu token, una salida para dentro de siete días que parta de Ansó, y apunta su municipio. Contesta lo mismo que en (a). (c) ¿Qué contestan la memoria y la ruta `/api/salidas/:id/tiempo` sobre la salida nueva, y por qué no contestan igual? Entrega las respuestas y las órdenes. Después borra la salida con un `DELETE` y quita su línea del fichero.
- **E10. [casa]** Añade la ruta `GET /api/dificultad/:nivel/tiempo`. Contesta las salidas de esa dificultad con su lugar y su tiempo, y con los mismos recuentos que la memoria. Si el servicio del tiempo falla, contesta con lo que tenga. Si `:nivel` no es `baja`, `media` ni `alta`, un `400`. Entrega el código y sus respuestas en tres casos: bien, con `modo=500` y con un nivel inventado.

<div style="page-break-before: always;"></div>

## Apartado 5. Errores frecuentes

De los que tienen mensaje van las líneas que importan. Según tu Node, alguna puede salir entre corchetes. Los demás son peores, porque no avisan.

**1. Falta el `.env` en la orden.**

```
$ node ejemplos/cuota.mjs
TypeError: Failed to parse URL from undefined/v1/archive?latitude=42.57&longitude=0.06&start_date=2026-10-18&end_date=2026-10-18
```

La dirección empieza por `undefined`: el programa no ha leído `TIEMPO_URL`. Falta `--env-file=.env`.

**2. Nadie contesta.**

```
$ node --env-file=.env ejemplos/cuota.mjs
TypeError: fetch failed
[cause]: Error: connect ECONNREFUSED 127.0.0.1:3004
```

El programa del 3004 está parado. El mensaje útil es el segundo, la causa.

**3. Un puerto prohibido.**

```
$ TIEMPO_URL=http://127.0.0.1:6000 node --env-file=.env ejemplos/cuota.mjs
TypeError: fetch failed
[cause]: Error: bad port
```

`fetch` se niega a pedir a algunos puertos, como el 6000, que los navegadores reservan. Parece que el servicio está parado, y no ha llegado a preguntarle. Elige otro.

**4. Falta el repositorio propio.**

```
$ npm start
Error: ENOENT: no such file or directory, open 'datos/lugares.json'
```

No has lanzado `npm run lugares`.

**5. Una columna que está y no está.**

```
$ npm run lugares
Error: El fichero no trae estas columnas: COD_INE
```

El fichero se ha vuelto a guardar con otro programa y lleva la marca invisible (3.3). Recupera el original con Git.

**6. `Unexpected token '<'`.** Ha llegado una página en lugar de JSON (2.4).

**7. `Cannot read properties of undefined`,** con el nombre de una variable del tiempo. Nadie miró `ok` ni la forma de la respuesta (2.3).

**8. Provocas un fallo y no se ve.** La aplicación contesta con lo que tenía guardado. Reiníciala (4.5).

**9. Todo falla sin motivo.** Un mando se ha quedado puesto. `modo=normal`.

**10. Un cambio en `datos/` no se nota.** Los ficheros se leen al arrancar. Reinicia, y si has cambiado un municipio, lanza antes `npm run lugares` (4.2).

<div style="page-break-before: always;"></div>

## Apartado 6. La IA en esta unidad

Puedes usar un asistente de IA con la regla del módulo: **el uso se declara**, y lo que entregas lo sabes explicar.

- **Usos razonables aquí:** que te explique un mensaje de error, que te ayude a leer la documentación en inglés de un servicio o que te proponga maneras de que una fuente falle.
- **Lo que debes verificar siempre:**
    - **Que el servicio y sus variables existen.** Un asistente inventa con soltura direcciones y nombres de parámetros. Compruébalo en la documentación y con un `curl`.
    - **Que mira lo que llega.** Es frecuente que lea el dato sin comprobar el código ni la forma. Pásale los mandos del servicio de pruebas.
    - **Que hay un tiempo de espera,** y que la clave no está escrita en el código.
    - **La licencia de una fuente,** en la página de quien la publica.
- **Lo que no debes darle:** tu `.env`, ni un fichero con datos de personas.

## Apartado 7. Lo que queda para la segunda parte

A la vuelta de la formación en empresa, la unidad sigue con el análisis de datos con librerías (RA9.g) y con probar, depurar y documentar la aplicación (RA9.h). Y con el **proyecto de la unidad**, que es individual y se defiende. Tendrás el enunciado antes de irte a la empresa, y se empieza a la vuelta. De esta parte te llevas lo que cualquier aplicación híbrida necesita:

| Lo que sabes hacer | Dónde está |
|---|---|
| La ficha de una fuente, antes de usarla | 1.2 |
| Pedir a un tercero sin fiarte | `fuentes/tiempo.mjs` |
| Limpiar un fichero ajeno y quedarte con lo que hace falta | `construir-lugares.mjs` |
| Juntar fuentes y contestar aunque falte una | `servidor.mjs` |
| Provocar los fallos antes de que ocurran | El servicio de pruebas |

Entre esta parte y la siguiente pasan semanas. Sube `ud8/` a tu repositorio con sus commits, y antes de volver monta el entorno otra vez, rehaz el E5 y haz el E9, que se quedó para entonces: entre los dos tocan casi todo lo que has aprendido.

## Apartado 8. Para ampliar

- [Archivo histórico del tiempo de Open-Meteo (documentación oficial, en inglés)](https://open-meteo.com/en/docs/historical-weather-api) — todas las variables, los parámetros y la forma del error. La ficha de 2.1 sale de aquí.
- [Nomenclátor Geográfico de Municipios y Entidades de Población (Centro de Descargas del CNIG)](https://centrodedescargas.cnig.es/CentroDescargas/catalogo.do?Serie=NGMEN) — el fichero original, con toda España y todas sus columnas.
- [datos.gob.es (portal de datos abiertos del Gobierno de España)](https://datos.gob.es/es) — el catálogo donde buscar la fuente del E3.
- [Licencia CC BY (Creative Commons, en español)](https://creativecommons.org/licenses/by/4.0/deed.es) — qué permite y qué exige, en una página.
- [Primeros pasos con axios (documentación oficial, en español)](https://axios.rest/es/pages/getting-started/first-steps) — y desde ahí, la configuración de un cliente y el tratamiento de errores.
- [csv-parse (documentación oficial, en inglés)](https://csv.js.org/parse/) — con todas sus opciones; `columns`, `delimiter` y `bom` son las de la unidad.
- [URLSearchParams (MDN, en español)](https://developer.mozilla.org/es/docs/Web/API/URLSearchParams) — construir y leer la consulta de una dirección.
- [Promise.allSettled() (MDN, en inglés)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled) — con la forma exacta de lo que devuelve.
