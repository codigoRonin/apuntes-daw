# JavaScript para el servidor, desde cero

**Recurso transversal — Módulo 0613, Desarrollo Web en Entorno Servidor · 2.º DAW**

En la UD7 programas un servicio web con Node.js, y Node.js se programa en JavaScript. Esta guía reúne **el JavaScript que esa unidad da por leído**: lo justo para entender su código, ni más ni menos. Si en el módulo de Entorno Cliente ya has trabajado con `import`, `async`, `await` y `fetch`, te servirá de repaso rápido. Si no, síguela entera antes de empezar la unidad.

Tres cosas sobre cómo usarla:

- **Todo se ejecuta.** Cada apartado trae un fichero corto, la orden que lo lanza y lo que tiene que salir. Escríbelo, ejecútalo y cambia algo para ver qué pasa.
- **No se evalúa.** Los ejercicios del final son para ti, y llevan su solución en esta misma página.
- **Se compara con PHP**, que es el lenguaje que ya conoces. Casi todo tiene su equivalente.

No es un curso de JavaScript. No habla del navegador, ni de páginas, ni de eventos: eso es del módulo de cliente. Aquí JavaScript se ejecuta en el terminal.

## 1. Antes de empezar {#antes}

Necesitas **Node.js**, el programa que ejecuta JavaScript fuera del navegador. Se descarga de su web oficial, [nodejs.org](https://nodejs.org/es/download): elige la versión marcada como **LTS**, que es la estable. En Windows, usa el instalador que termina en `.msi` y avanza dejando marcado lo que venga; pide la contraseña de administrador del equipo. En macOS y Linux, la misma página ofrece su instalador o la orden para el gestor de paquetes de tu sistema. Al terminar, **cierra y vuelve a abrir el terminal**.

El terminal es el del módulo: Git Bash en Windows, y el Terminal en macOS y Linux.

**Tiene que salir:**

```
$ node -e "console.log(typeof fetch, typeof process.loadEnvFile)"
function function
```

`node -e` ejecuta el código que va entre comillas, como `php -r`. Ese código pregunta por dos piezas que solo tienen las versiones actuales de Node. Si las dos contestan `function`, tu Node vale. Si alguna contesta `undefined`, es antiguo: instala la LTS encima. Si el terminal dice que no conoce `node`, es anterior a la instalación: ciérralo y abre otro.

Crea una carpeta para la guía donde quieras, por ejemplo `guia-js/`, y trabaja dentro. Los ficheros de esta guía terminan en **`.mjs`**. Esa extensión le dice a Node que el fichero es un **módulo**, la clase de fichero que usa todo lo que viene después. Lo explica el [apartado 6](#modulos).

## 2. Ejecutar un programa {#ejecutar}

Un programa de JavaScript es un fichero de texto. Crea `hola.mjs`:

```js
// hola.mjs — el primer programa
console.log('Hola desde Node');
console.log(2 + 3);
```

**Tiene que salir:**

```
$ node hola.mjs
Hola desde Node
5
```

- `node hola.mjs` ejecuta el fichero de arriba abajo y termina. Es `php hola.php`.
- `console.log()` escribe en el terminal lo que le pases, y salta de línea. Es el `echo` de esta guía. Admite varios valores separados por comas, y los escribe con un espacio entre ellos.
- Las líneas que empiezan por `//` son comentarios.
- Cada instrucción acaba en punto y coma. No hay `<?php` ni `$` delante de las variables.

## 3. Variables y valores {#variables}

```js
// variables.mjs — const, let y los tipos de los valores
const club = 'Os Ibones';
let inscritos = 9;
inscritos = inscritos + 1;

console.log(club, inscritos);
console.log(typeof club, typeof inscritos, typeof true);

let sinValor;
console.log(sinValor, typeof sinValor);
console.log(null, typeof null);

console.log(10 == '10', 10 === '10');
console.log(`En ${club} hay ${inscritos} inscritos y quedan ${15 - inscritos} plazas`);
```

**Tiene que salir:**

```
$ node variables.mjs
Os Ibones 10
string number boolean
undefined undefined
null object
true false
En Os Ibones hay 10 inscritos y quedan 5 plazas
```

- **`const`** declara una variable que no se va a reasignar: su nombre queda unido a ese valor. **`let`** declara una que sí puede cambiar. La costumbre, y la de la UD7, es escribir `const` siempre y `let` solo cuando haga falta cambiarla. No uses `var`: es la forma antigua.
- Los textos van entre comillas simples o dobles: es lo mismo. Los números no distinguen enteros de decimales: todos son `number`.
- **`typeof`** dice el tipo de un valor.
- **`undefined`** es el valor de lo que no tiene valor: una variable declarada sin nada, una propiedad que no existe. **`null`** es «nada», puesto a propósito. Son dos cosas distintas. Que `typeof null` conteste `object` es una rareza del lenguaje: no significa nada.
- **`===`** compara valor y tipo, como en PHP. `==` convierte antes de comparar, y por eso da `true` entre el número `10` y el texto `'10'`. Usa siempre `===` y `!==`.
- Un texto entre **acentos graves** admite `${…}`: lo que va dentro se calcula y se pone en su sitio. Es la variable dentro de comillas dobles de PHP, y además admite cuentas. El acento grave está junto a la `P` en el teclado español.

Una constante no se deja reasignar:

```js
// const-no-cambia.mjs — una constante no se puede reasignar
const plazas = 15;
plazas = 20;
console.log(plazas);
```

```
$ node const-no-cambia.mjs
TypeError: Assignment to constant variable.
```

Node escribe más líneas alrededor, con el sitio exacto del fallo. La que importa es esa: el tipo del error y su mensaje. El programa se para ahí, y la última línea no llega a ejecutarse.

## 4. Funciones y funciones flecha {#funciones}

```js
// funciones.mjs — la misma función, escrita de tres maneras
function plazasLibres(plazas, inscritos) {
  return plazas - inscritos;
}

const libres = (plazas, inscritos) => {
  return plazas - inscritos;
};

const libresCorta = (plazas, inscritos) => plazas - inscritos;

console.log(plazasLibres(15, 9), libres(15, 9), libresCorta(15, 9));

// Una función se puede pasar a otra, como cualquier valor
function repetir(veces, tarea) {
  for (let i = 1; i <= veces; i++) {
    tarea(i);
  }
}
repetir(3, (numero) => console.log(`Vuelta ${numero}`));

// Un parámetro puede tener un valor por si no llega
const saludar = (nombre = 'montañera') => `Hola, ${nombre}`;
console.log(saludar(), saludar('Lucía'));
```

**Tiene que salir:**

```
$ node funciones.mjs
6 6 6
Vuelta 1
Vuelta 2
Vuelta 3
Hola, montañera Hola, Lucía
```

- La primera forma es la de siempre: `function`, un nombre, los parámetros y el cuerpo.
- La segunda es una **función flecha**: los parámetros entre paréntesis, una flecha `=>` y el cuerpo. No tiene nombre propio, así que se guarda en una constante. Hace lo mismo que la primera.
- La tercera es la flecha corta. Si el cuerpo es una sola expresión, sobran las llaves y el `return`: lo que valga esa expresión es lo que devuelve.
- **Una función es un valor.** Se puede guardar en una variable y se puede **pasar a otra función**, como en `repetir(3, …)`. Ahí la función flecha se escribe en el mismo sitio donde se entrega. Quien la recibe decide cuándo llamarla y con qué. Así se escriben las rutas en Express: tú entregas la función, y Express la llama cuando llega una petición.
- `(nombre = 'montañera')` da un valor al parámetro para cuando no llega.

En PHP ya has usado esto: las funciones anónimas y las funciones flecha `fn` de `array_map`. Aquí son la forma normal de escribir.

## 5. Objetos y listas {#objetos}

Un **objeto** es un grupo de datos con nombre. Es el array asociativo de PHP.

```js
// objetos.mjs — un objeto: datos con nombre
const salida = { id: 3, nombre: 'Cañón de Añisclo', plazas: 15, inscritos: 9 };

console.log(salida.nombre, salida.plazas);
console.log(salida.monitor);

salida.inscritos = 10;
salida.dificultad = 'alta';
console.log(salida);

// Desestructurar: sacar propiedades a variables con su mismo nombre
const { nombre, plazas, monitor = 'sin asignar' } = salida;
console.log(nombre, plazas, monitor);

// Copiar un objeto cambiando algo: los tres puntos
const copia = { ...salida, plazas: 20 };
console.log(copia.plazas, salida.plazas);

// Si puede faltar: ?. y ??
const otra = { nombre: 'Peña Oroel' };
console.log(otra.monitor?.telefono, otra.plazas ?? 25);

// Recorrer las propiedades
for (const [clave, valor] of Object.entries(otra)) {
  console.log(clave, '→', valor);
}
```

**Tiene que salir:**

```
$ node objetos.mjs
Cañón de Añisclo 15
undefined
{
  id: 3,
  nombre: 'Cañón de Añisclo',
  plazas: 15,
  inscritos: 10,
  dificultad: 'alta'
}
Cañón de Añisclo 15 sin asignar
20 15
undefined 25
nombre → Peña Oroel
```

- Se escribe entre llaves, con parejas `clave: valor`. Las claves van sin comillas. Se lee con un punto: `salida.nombre`.
- Pedir una propiedad que no existe **no da error**: da `undefined`.
- `const` no congela el objeto. No puedes reasignar `salida`, pero sí cambiar o añadir sus propiedades.
- **Desestructurar** es sacar varias propiedades a variables de una vez. `const { nombre, plazas } = salida;` crea las variables `nombre` y `plazas` con lo que haya en esas propiedades. Con `= 'sin asignar'` se le da un valor para cuando falte.
- Los **tres puntos** copian dentro de un objeto nuevo todas las propiedades de otro. Lo que se escribe detrás las sustituye. El original no cambia.
- **`??`** significa «y si esto es `undefined` o `null`, esto otro». **`?.`** lee una propiedad solo si lo de delante existe; si no, da `undefined` en vez de un error.
- `Object.entries()` da las parejas de clave y valor de un objeto, para recorrerlas.

### 5.1 Listas {#listas}

Una **lista** (*array*) es una serie ordenada de valores. Es el array de índices numéricos de PHP.

```js
// listas.mjs — un array: una lista ordenada
const salidas = [
  { id: 1, nombre: 'Ibón de Estanés', dificultad: 'media', plazas: 20 },
  { id: 2, nombre: 'Peña Oroel', dificultad: 'baja', plazas: 25 },
  { id: 3, nombre: 'Cañón de Añisclo', dificultad: 'alta', plazas: 15 },
];

console.log(salidas.length, salidas[0].nombre, salidas[5]);

for (const salida of salidas) {
  console.log(salida.id, salida.nombre);
}

console.log(salidas.map((salida) => salida.nombre));
console.log(salidas.filter((salida) => salida.plazas >= 20).length);
console.log(salidas.find((salida) => salida.id === 3).nombre);
console.log(salidas.find((salida) => salida.id === 99));

const dificultades = ['baja', 'media', 'alta'];
console.log(dificultades.includes('alta'), dificultades.includes('extrema'));
console.log(dificultades.join(', '));

dificultades.push('experta');
console.log(dificultades.length);

// Desestructurar una lista: por posición
const [primera, segunda] = salidas;
console.log(primera.nombre, '|', segunda.nombre);

// Juntar listas: los tres puntos
console.log([...dificultades, 'imposible'].length);
```

**Tiene que salir:**

```
$ node listas.mjs
3 Ibón de Estanés undefined
1 Ibón de Estanés
2 Peña Oroel
3 Cañón de Añisclo
[ 'Ibón de Estanés', 'Peña Oroel', 'Cañón de Añisclo' ]
2
Cañón de Añisclo
undefined
true false
baja, media, alta
4
Ibón de Estanés | Peña Oroel
5
```

- Se escribe entre corchetes. Las posiciones empiezan en 0, y `length` dice cuántos elementos hay. Una posición que no existe da `undefined`.
- `for (const salida of salidas)` recorre la lista elemento a elemento. Es el `foreach` de PHP.
- Los métodos de las listas reciben una función y la aplican a cada elemento:
    - **`map()`** devuelve una lista nueva con lo que la función devuelve para cada uno.
    - **`filter()`** devuelve una lista nueva solo con los que cumplen la condición.
    - **`find()`** devuelve el primero que la cumple, o `undefined` si no hay ninguno.
- **`includes()`** dice si un valor está en la lista. **`join()`** une los elementos en un texto. **`push()`** añade uno al final.
- Una lista también se desestructura, **por posición**: `const [primera, segunda] = salidas;`.
- Los tres puntos, dentro de unos corchetes, vuelcan una lista dentro de otra.

`console.log()` escribe los objetos y las listas con el aspecto que tienen en el código, no como JSON. Fíjate en las comillas simples.

## 6. Módulos: `export` e `import` {#modulos}

Un programa de verdad no cabe en un fichero. Cada fichero `.mjs` es un **módulo**: lo que declara es suyo y no se ve desde fuera, salvo lo que **exporta**. Otro fichero lo recibe **importándolo**. Es el `require` de PHP, con una diferencia: en PHP, lo que un fichero declara queda a la vista de todos; aquí hay que pedirlo por su nombre.

```js
// calculos.mjs — un módulo: ofrece dos funciones y una constante a quien las importe
export const PLAZAS_MAXIMAS = 60;

export function plazasLibres(salida) {
  return salida.plazas - salida.inscritos;
}

export const estaCompleta = (salida) => plazasLibres(salida) === 0;

const NOTA_INTERNA = 'esto no se exporta';
```

```js
// usar-calculos.mjs — importa de un fichero propio y de un módulo que trae Node
import { plazasLibres, estaCompleta, PLAZAS_MAXIMAS } from './calculos.mjs';
import { readFileSync } from 'node:fs';

const salida = { nombre: 'Ibones de Anayet', plazas: 12, inscritos: 12 };
console.log(plazasLibres(salida), estaCompleta(salida), PLAZAS_MAXIMAS);

const lineas = readFileSync('calculos.mjs', 'utf8').split('\n');
console.log(lineas[0]);
```

**Tiene que salir:**

```
$ node usar-calculos.mjs
0 true 60
// calculos.mjs — un módulo: ofrece dos funciones y una constante a quien las importe
```

- `export` delante de una declaración la ofrece a los demás ficheros. `NOTA_INTERNA` no lo lleva: se queda dentro.
- `import { plazasLibres, … } from './calculos.mjs';` pide, **por su nombre y entre llaves**, lo que ese fichero exporta. La ruta de un fichero tuyo empieza por `./` y lleva la extensión.
- Lo que va entre comillas puede ser tres cosas. Una ruta que empieza por `./`, y es **un fichero tuyo**. Un nombre que empieza por `node:`, y es **una pieza que Node ya trae**; `node:fs` es la que lee y escribe ficheros. O un nombre a secas, como `'express'`, y es **un paquete instalado** con npm, que Node busca en la carpeta `node_modules/`.
- Hay una segunda forma de importar, sin llaves: `import express from 'express';`. Recibe lo que el módulo ofrece **por defecto**, y el nombre lo eliges tú. Qué forma toca lo dice la documentación de cada paquete.
- Un fichero se ejecuta **una sola vez**, la primera que alguien lo importa. Si diez ficheros importan el mismo, todos reciben lo mismo.

Pedir algo que el otro fichero no exporta se detecta antes de ejecutar nada:

```js
// importar-mal.mjs — pide algo que el otro fichero no exporta
import { NOTA_INTERNA } from './calculos.mjs';
console.log(NOTA_INTERNA);
```

```
$ node importar-mal.mjs
SyntaxError: The requested module './calculos.mjs' does not provide an export named 'NOTA_INTERNA'
```

**Por qué `.mjs`.** Node tiene dos sistemas de módulos. El antiguo usa `require()`, y lo verás en muchos ejemplos de internet. El actual, el de `import` y `export`, es el que usa también el navegador. Node elige el actual si el fichero termina en `.mjs`, o si el `package.json` del proyecto lleva la línea `"type": "module"`. En la UD7 se cumplen las dos cosas. Si copias un ejemplo con `require()` en un fichero `.mjs`, Node contesta `require is not defined`.

## 7. Operaciones que tardan: promesas, `async` y `await` {#promesas}

Leer de una base de datos, pedir algo por la red o leer un fichero grande **tarda**. PHP se queda parado en esa línea hasta que llega el resultado. JavaScript no: lanza la operación y sigue. Lo que la operación devuelve en ese momento no es el resultado, porque aún no existe. Es una **promesa**: un objeto que dice «el resultado llegará».

```js
// promesas.mjs — una operación que tarda, sin esperarla y esperándola
import { setTimeout as esperar } from 'node:timers/promises';

// Tarda medio segundo en dar las plazas libres, como tardaría una base de datos
async function consultarPlazas(id) {
  await esperar(500);
  return { id, libres: 6 };
}

const sinEsperar = consultarPlazas(3);
console.log('Sin await:', sinEsperar);

const esperada = await consultarPlazas(3);
console.log('Con await:', esperada);
console.log('Plazas libres:', esperada.libres);
```

**Tiene que salir:**

```
$ node promesas.mjs
Sin await: Promise { <pending> }
Con await: { id: 3, libres: 6 }
Plazas libres: 6
```

- `esperar(500)` no hace nada durante medio segundo. Está aquí para imitar a una operación lenta.
- Una función marcada con **`async`** devuelve siempre una promesa. Lo que escribes en su `return` es lo que esa promesa entregará cuando termine.
- **Sin `await`**, lo que recibes es la promesa. `pending` quiere decir «pendiente»: todavía no ha llegado nada. No puedes leer `libres` de ahí.
- **Con `await`**, el programa espera en esa línea a que la promesa se cumpla, y recibe su resultado. Desde ahí el código se lee de arriba abajo, como en PHP.
- `await` solo se puede escribir en dos sitios: en la parte de fuera de un módulo, como aquí, o dentro de una función `async`.

**El fallo más frecuente de todo JavaScript en el servidor es olvidar un `await`.** No da error: el programa sigue con una promesa donde esperaba un dato. Si algo te da `undefined`, `{}` o `[object Promise]` donde debía haber datos, busca el `await` que falta.

Mientras una operación espera, el programa no está parado: atiende lo demás.

```js
// orden.mjs — mientras una operación espera, el programa sigue con lo demás
import { setTimeout as esperar } from 'node:timers/promises';

async function tarea(nombre, milisegundos) {
  console.log(`${nombre}: empieza`);
  await esperar(milisegundos);
  console.log(`${nombre}: termina`);
  return nombre;
}

const lenta = tarea('lenta', 600);
const rapida = tarea('rápida', 200);
console.log('Las dos están en marcha');

console.log('Resultado:', await lenta, 'y', await rapida);
```

**Tiene que salir:**

```
$ node orden.mjs
lenta: empieza
rápida: empieza
Las dos están en marcha
rápida: termina
lenta: termina
Resultado: lenta y rápida
```

Las dos tareas empiezan una detrás de otra, sin esperar a que acabe la primera. La rápida termina antes que la lenta, aunque se lanzó después. Por eso un solo programa de Node puede atender muchas peticiones a la vez: mientras una espera a la base de datos, atiende a la siguiente.

## 8. Errores: `throw`, `try` y `catch` {#errores}

Funciona como en PHP, con otros nombres para las piezas.

```js
// errores.mjs — lanzar un error y recogerlo
function plazasLibres(salida) {
  if (salida.inscritos > salida.plazas) {
    throw new Error(`La salida ${salida.nombre} tiene más inscritos que plazas`);
  }
  return salida.plazas - salida.inscritos;
}

try {
  console.log(plazasLibres({ nombre: 'Peña Oroel', plazas: 25, inscritos: 25 }));
  console.log(plazasLibres({ nombre: 'Mallos de Riglos', plazas: 18, inscritos: 30 }));
  console.log('Esta línea no se ejecuta');
} catch (error) {
  console.log('Recogido:', error.message);
} finally {
  console.log('Esto se ejecuta siempre');
}

// Con await, un error dentro de una promesa se recoge igual
async function consultar() {
  throw new Error('La base de datos no contesta');
}
try {
  await consultar();
} catch (error) {
  console.log('Recogido también:', error.message);
}
```

**Tiene que salir:**

```
$ node errores.mjs
0
Recogido: La salida Mallos de Riglos tiene más inscritos que plazas
Esto se ejecuta siempre
Recogido también: La base de datos no contesta
```

- `throw new Error('…')` lanza un error. Es el `throw new Exception()` de PHP. La función se interrumpe ahí.
- Lo que se lanza dentro de un `try` salta al `catch`. Lo que quedaba del `try` no se ejecuta. `error.message` es el texto del error.
- `finally` se ejecuta siempre, haya habido error o no.
- Un error dentro de una función `async` se recoge igual, **si la llamada lleva `await`**. Sin `await`, el `try` termina antes de que el error ocurra, y no lo recoge nadie.
- Un error que nadie recoge para el programa, con las líneas que viste en el apartado 3.

### 8.1 Tu propia clase de error {#clases}

`Error` es una **clase**, y se puede extender para hacer errores propios que lleven algún dato más. En PHP lo hacías extendiendo `Exception`. La forma es casi la misma.

```js
// errores-propios.mjs — una clase de error propia, que lleva un dato más
class ErrorDePlazas extends Error {
  constructor(salida, mensaje) {
    super(mensaje);
    this.salida = salida;
  }
}

function apuntar(salida) {
  if (salida.inscritos >= salida.plazas) {
    throw new ErrorDePlazas(salida.nombre, 'No quedan plazas');
  }
  return salida.inscritos + 1;
}

try {
  console.log(apuntar({ nombre: 'Cañón de Añisclo', plazas: 15, inscritos: 9 }));
  console.log(apuntar({ nombre: 'Peña Oroel', plazas: 25, inscritos: 25 }));
} catch (error) {
  console.log(error instanceof ErrorDePlazas, error instanceof Error);
  console.log(error.message, '·', error.salida);
}
```

**Tiene que salir:**

```
$ node errores-propios.mjs
10
true true
No quedan plazas · Peña Oroel
```

- `class ErrorDePlazas extends Error` declara una clase nueva que **hereda** de `Error`: tiene todo lo que tiene un error, y lo que tú le añadas.
- `constructor(…)` es la función que se ejecuta al crear un objeto con `new`. Es el `__construct()` de PHP.
- **`super(mensaje)`** llama al constructor de la clase de la que se hereda, que es quien guarda el mensaje. En una clase que extiende a otra hay que llamarlo antes de usar `this`. Es el `parent::__construct()` de PHP.
- `this.salida = salida` guarda un dato en el objeto. Las propiedades no se declaran antes: se crean al asignarlas.
- **`instanceof`** pregunta si un objeto es de una clase. Un `ErrorDePlazas` lo es también de `Error`, porque hereda de ella. Sirve para que un `catch` distinga los errores que esperaba de los que no.

## 9. JSON {#json}

**JSON** es un formato de texto para escribir datos. Se parece a como JavaScript escribe sus objetos, pero no es lo mismo: JSON es **un texto**, y un objeto es un valor del programa. Se pasa de uno a otro con dos funciones, las equivalentes a `json_encode()` y `json_decode()`.

```js
// json.mjs — de objeto a texto JSON y de texto JSON a objeto
const salida = { id: 3, nombre: 'Cañón de Añisclo', plazas: 15, completa: false, monitor: undefined };

const texto = JSON.stringify(salida);
console.log(texto);
console.log(typeof texto, texto.length);

const deVuelta = JSON.parse('{"id": 2, "nombre": "Peña Oroel", "etiquetas": ["familiar", "otoño"]}');
console.log(deVuelta.nombre, deVuelta.etiquetas[1], typeof deVuelta.id);

try {
  JSON.parse("{'id': 2}");
} catch (error) {
  console.log('No es JSON:', error.name);
}
```

**Tiene que salir:**

```
$ node json.mjs
{"id":3,"nombre":"Cañón de Añisclo","plazas":15,"completa":false}
string 65
Peña Oroel otoño number
No es JSON: SyntaxError
```

- **`JSON.stringify()`** convierte un valor en texto JSON. Las claves salen entre comillas dobles. La propiedad `monitor`, que valía `undefined`, **desaparece**: JSON no tiene forma de escribir eso.
- **`JSON.parse()`** hace el camino contrario. Los números vuelven como números y las listas como listas.
- JSON es estricto: comillas dobles siempre, en las claves y en los textos. Con comillas simples no es JSON, y `JSON.parse()` lanza un error.

## 10. Pedir por la red: `fetch` {#fetch}

`fetch()` hace una petición HTTP desde un programa, como la haría `curl` o el navegador. Para probarlo hace falta alguien que conteste. Copia este servidor tal cual: no hace falta entenderlo, solo tenerlo en marcha.

```js
// servidor-de-prueba.mjs — un servidor mínimo para practicar fetch. No hace falta entenderlo: solo tenerlo en marcha.
import { createServer } from 'node:http';

const salidas = [
  { id: 1, nombre: 'Ibón de Estanés', plazas: 20 },
  { id: 2, nombre: 'Peña Oroel', plazas: 25 },
];

createServer((peticion, respuesta) => {
  const salida = salidas.find((candidata) => `/salidas/${candidata.id}` === peticion.url);
  const cuerpo = peticion.url === '/salidas' ? salidas : salida ?? { error: 'No existe' };
  respuesta.writeHead(peticion.url === '/salidas' || salida ? 200 : 404, { 'Content-Type': 'application/json; charset=utf-8' });
  respuesta.end(JSON.stringify(cuerpo));
}).listen(3002, '127.0.0.1', () => console.log('Servidor de prueba en http://127.0.0.1:3002'));
```

Arráncalo en un terminal:

```
$ node servidor-de-prueba.mjs
Servidor de prueba en http://127.0.0.1:3002
```

El terminal se queda ocupado: el servidor está escuchando. **Abre otro terminal** para lo que sigue. Cuando acabes, se para con `Ctrl+C`.

```js
// pedir.mjs — una petición HTTP desde un programa, con fetch
const respuesta = await fetch('http://127.0.0.1:3002/salidas');
console.log(respuesta.status, respuesta.ok, respuesta.headers.get('content-type'));

const salidas = await respuesta.json();
console.log(salidas.length, salidas[1].nombre);

// Un 404 no es un error para fetch: hay que mirarlo
const otra = await fetch('http://127.0.0.1:3002/salidas/99');
console.log(otra.status, otra.ok, await otra.json());
```

**Tiene que salir:**

```
$ node pedir.mjs
200 true application/json; charset=utf-8
2 Peña Oroel
404 false { error: 'No existe' }
```

- `fetch(dirección)` tarda, así que devuelve una promesa: lleva `await`. Lo que entrega es la **respuesta**, todavía sin leer su cuerpo.
- `respuesta.status` es el código de estado. `respuesta.ok` vale `true` si ese código es de la familia del 200. `respuesta.headers.get()` lee una cabecera.
- **`respuesta.json()`** lee el cuerpo y lo convierte de JSON a un valor de JavaScript. También tarda: lleva su propio `await`. Son dos esperas: una para la respuesta y otra para su cuerpo.
- **Un `404` no es un error para `fetch`.** El servidor ha contestado, y eso le basta. Si no miras `status` u `ok`, tu programa sigue adelante con el cuerpo de un error como si fueran datos.

Lo que sí es un error para `fetch` es que no conteste nadie:

```js
// pedir-sin-servidor.mjs — lo que sí es un error para fetch: que nadie conteste
try {
  await fetch('http://127.0.0.1:3003/salidas');
} catch (error) {
  console.log('No se ha podido pedir:', error.cause.code);
}
```

```
$ node pedir-sin-servidor.mjs
No se ha podido pedir: ECONNREFUSED
```

`ECONNREFUSED` es «conexión rechazada»: en ese puerto no escucha ningún programa. Es lo que verás cuando tu servidor esté parado.

Para enviar datos, `fetch` admite un segundo argumento con el método, las cabeceras y el cuerpo. Lo usarás en la UD7:

```js
const respuesta = await fetch('http://127.0.0.1:3001/api/salidas', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ nombre: 'Pico Collarada', plazas: 12 }),
});
```

## 11. Ejercicios {#ejercicios}

No se entregan ni se evalúan. Hazlos sin mirar la solución, ejecútalos y compara después.

- **G1.** Declara el nombre de una salida, sus plazas y sus inscritos. Suma dos inscritos y escribe, con un texto entre acentos graves, una frase como «Peña Foratata: quedan 4 de 10 plazas».
- **G2.** Escribe, como función flecha corta, `porcentaje(plazas, inscritos)`, que devuelva el tanto por ciento de ocupación redondeado. `Math.round()` redondea un número. Pruébala con 15 y 9, con 12 y 12, y con 20 y 0.
- **G3.** Con una lista de cuatro salidas, cada una con nombre, dificultad, plazas e inscritos, escribe: los nombres de las que tienen plazas libres, unidos por « y »; cuántas son de dificultad alta; y el nombre de la primera que está completa.
- **G4.** De un objeto con `nombre`, `fecha` y `plazas`, saca con una sola línea el nombre, la fecha y un `monitor` que valga «por decidir» si no existe. Después crea una copia con 24 plazas y demuestra que el original no ha cambiado.
- **G5.** Escribe un módulo que exporte una lista con los nombres de los meses y una función que convierta `'2026-10-18'` en «18 de octubre de 2026». Úsalo desde otro fichero. `texto.split('-')` parte un texto en una lista.
- **G6.** Escribe una función `async` que tarde 300 milisegundos y devuelva `146`. Llámala sin `await` y con `await`, y escribe lo que recibes en cada caso.
- **G7.** Escribe `leerPlazas(texto)`, que devuelva el número si el texto es un entero desde 1 y lance un error si no. `Number.isInteger()` dice si un valor es un número entero. Pruébala con `'20'`, `'veinte'` y `'0'`, sin que el programa se pare.
- **G8.** Parte de este texto JSON: `{"club": "Os Ibones", "salidas": [{"nombre": "Peña Oroel", "plazas": 25}, {"nombre": "Moncayo", "plazas": 14}]}`. Conviértelo en un objeto, suma las plazas y escribe otro texto JSON con el nombre del club y ese total.
- **G9.** Con el servidor de prueba en marcha, escribe una función `async` que reciba un identificador y devuelva el nombre de esa salida, o una frase con el código de estado si no existe. Pruébala con el 2 y con el 7.

## 12. Soluciones {#soluciones}

Cada una con lo que escribe al ejecutarla. Hay más de una manera correcta de hacer cada ejercicio.

**G1**

```js
// g1.mjs
const nombre = 'Peña Foratata';
const plazas = 10;
let inscritos = 4;
inscritos = inscritos + 2;
console.log(`${nombre}: quedan ${plazas - inscritos} de ${plazas} plazas`);
```

```
$ node g1.mjs
Peña Foratata: quedan 4 de 10 plazas
```

**G2**

```js
// g2.mjs
const porcentaje = (plazas, inscritos) => Math.round((inscritos / plazas) * 100);
console.log(porcentaje(15, 9), porcentaje(12, 12), porcentaje(20, 0));
```

```
$ node g2.mjs
60 100 0
```

**G3**

```js
// g3.mjs
const salidas = [
  { nombre: 'Ibón de Estanés', dificultad: 'media', plazas: 20, inscritos: 17 },
  { nombre: 'Peña Oroel', dificultad: 'baja', plazas: 25, inscritos: 25 },
  { nombre: 'Cañón de Añisclo', dificultad: 'alta', plazas: 15, inscritos: 9 },
  { nombre: 'Ibones de Anayet', dificultad: 'alta', plazas: 12, inscritos: 12 },
];
const conPlazas = salidas.filter((salida) => salida.inscritos < salida.plazas);
console.log(conPlazas.map((salida) => salida.nombre).join(' y '));
console.log(salidas.filter((salida) => salida.dificultad === 'alta').length);
console.log(salidas.find((salida) => salida.inscritos === salida.plazas).nombre);
```

```
$ node g3.mjs
Ibón de Estanés y Cañón de Añisclo
2
Peña Oroel
```

**G4**

```js
// g4.mjs
const salida = { nombre: 'Mallos de Riglos', fecha: '2026-11-15', plazas: 18 };
const { nombre, fecha, monitor = 'por decidir' } = salida;
console.log(nombre, fecha, monitor);
const ampliada = { ...salida, plazas: 24 };
console.log(ampliada.plazas, salida.plazas);
```

```
$ node g4.mjs
Mallos de Riglos 2026-11-15 por decidir
24 18
```

**G5**

```js
// g5-fechas.mjs — el módulo
export const MESES = ['enero', 'febrero', 'marzo', 'abril', 'mayo', 'junio', 'julio', 'agosto', 'septiembre', 'octubre', 'noviembre', 'diciembre'];

export function enPalabras(fecha) {
  const [anio, mes, dia] = fecha.split('-');
  return `${Number(dia)} de ${MESES[Number(mes) - 1]} de ${anio}`;
}
```

```js
// g5.mjs — quien lo usa
import { enPalabras, MESES } from './g5-fechas.mjs';
console.log(enPalabras('2026-10-18'));
console.log(MESES.length);
```

```
$ node g5.mjs
18 de octubre de 2026
12
```

**G6**

```js
// g6.mjs
import { setTimeout as esperar } from 'node:timers/promises';

async function contarInscritos() {
  await esperar(300);
  return 146;
}

const mal = contarInscritos();
console.log(mal);
const bien = await contarInscritos();
console.log(bien, bien + 1);
```

```
$ node g6.mjs
Promise { <pending> }
146 147
```

**G7**

```js
// g7.mjs
function leerPlazas(texto) {
  const plazas = Number(texto);
  if (!Number.isInteger(plazas) || plazas < 1) {
    throw new Error(`«${texto}» no es un número de plazas`);
  }
  return plazas;
}

for (const texto of ['20', 'veinte', '0']) {
  try {
    console.log(leerPlazas(texto));
  } catch (error) {
    console.log('Error:', error.message);
  }
}
```

```
$ node g7.mjs
20
Error: «veinte» no es un número de plazas
Error: «0» no es un número de plazas
```

`Number('veinte')` no da error: da `NaN`, un valor especial que significa «esto no es un número». Por eso hay que comprobarlo.

**G8**

```js
// g8.mjs
const texto = '{"club": "Os Ibones", "salidas": [{"nombre": "Peña Oroel", "plazas": 25}, {"nombre": "Moncayo", "plazas": 14}]}';
const datos = JSON.parse(texto);
const total = datos.salidas[0].plazas + datos.salidas[1].plazas;
console.log(JSON.stringify({ club: datos.club, plazas: total }));
```

```
$ node g8.mjs
{"club":"Os Ibones","plazas":39}
```

**G9**

```js
// g9.mjs — con servidor-de-prueba.mjs en marcha en otro terminal
async function nombreDeLaSalida(id) {
  const respuesta = await fetch(`http://127.0.0.1:3002/salidas/${id}`);
  if (!respuesta.ok) {
    return `La salida ${id} no existe (código ${respuesta.status})`;
  }
  const salida = await respuesta.json();
  return salida.nombre;
}

console.log(await nombreDeLaSalida(2));
console.log(await nombreDeLaSalida(7));
```

```
$ node g9.mjs
Peña Oroel
La salida 7 no existe (código 404)
```

## 13. Para ampliar {#ampliar}

- [Guía de JavaScript (MDN, en español)](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide) — el lenguaje entero, por capítulos, con ejemplos.
- [Usar promesas (MDN, en español)](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Using_promises) — qué es una promesa y cómo se encadenan, más despacio que aquí.
- [Módulos de JavaScript (MDN, en español)](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Modules) — `import` y `export` con todas sus formas.
- [Documentación de Node.js (en inglés)](https://nodejs.org/api/) — la referencia de todo lo que empieza por `node:`.
