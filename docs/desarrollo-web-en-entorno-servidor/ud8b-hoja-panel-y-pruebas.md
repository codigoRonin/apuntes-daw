# UD8, segunda parte. Hoja del panel y de las pruebas

**Módulo 0613 — Desarrollo Web en Entorno Servidor · 2.º DAW · IES Río Arba · Curso 2026-27 · 3.ª evaluación**

Esta hoja es para la **altura normal** del [proyecto](ud8b-proyecto-repaso-del-mes.md): el panel (RA9.g) y las pruebas (RA9.h). Para el suelo no hace falta. Los ejemplos van sobre otros datos: el tuyo lo piensas tú.

**No hay que instalar nada.** Las dos librerías del panel llegaron con `npm ci`, y las pruebas las trae Node.

## Apartado 1. El panel

Un panel contesta **una pregunta** de quien decide. Se hace en tres pasos: el servidor calcula el resumen, la página lo dibuja y tú escribes qué se ve.

### 1.1 El resumen, con `arquero`

`arquero` trabaja con tablas: agrupa, cuenta y ordena, como hacías con `pandas` o con un `GROUP BY`. Este ejemplo mira qué salidas del club se llenan más:

```js
// ocupacion.mjs — un resumen por grupos, con arquero. Datos de ejemplo: salidas del club de montaña
import { desc, from, op } from 'arquero';

const salidas = [
  { nombre: 'Ibón de Estanés', dificultad: 'media', plazas: 20, inscritos: 14 },
  { nombre: 'Cañón de Añisclo', dificultad: 'alta', plazas: 15, inscritos: 9 },
  { nombre: 'Sendero del Ebro', dificultad: 'baja', plazas: 40, inscritos: 38 },
  { nombre: 'Pico de la Garganta', dificultad: 'alta', plazas: 12, inscritos: 12 },
  { nombre: 'Foz de Biniés', dificultad: 'baja', plazas: 30, inscritos: 12 },
];

const resumen = from(salidas)
  .groupby('dificultad')
  .rollup({ salidas: () => op.count(), plazas: (d) => op.sum(d.plazas), inscritos: (d) => op.sum(d.inscritos) })
  .derive({ ocupacion: (d) => op.round((d.inscritos / d.plazas) * 100) })
  .orderby(desc('ocupacion'));

console.log(resumen.objects());
```

```
$ node ocupacion.mjs
[
  {
    dificultad: 'alta',
    salidas: 2,
    plazas: 27,
    inscritos: 21,
    ocupacion: 78
  },
  {
    dificultad: 'baja',
    salidas: 2,
    plazas: 70,
    inscritos: 50,
    ocupacion: 71
  },
  {
    dificultad: 'media',
    salidas: 1,
    plazas: 20,
    inscritos: 14,
    ocupacion: 70
  }
]
```

| Orden | Qué hace |
|---|---|
| `from(lista)` | Convierte una lista de objetos en una tabla |
| `.groupby('dificultad')` | Junta las filas que tienen el mismo valor |
| `.rollup({ … })` | Deja una fila por grupo, con lo que calcules: `op.count()`, `op.sum()`, `op.mean()`, `op.max()` |
| `.derive({ … })` | Añade una columna, calculada con las que ya hay |
| `.orderby(desc('ocupacion'))` | Ordena. `desc()` es de más a menos |
| `.objects()` | Vuelve a dar una lista de objetos, lista para `res.json()` |

**Fíjate en la cuenta.** La ocupación se calcula con las sumas del grupo, no con la media de los porcentajes de cada salida. Con grupos de tamaño distinto, las dos cosas no dan lo mismo.

**El error típico** es usar dentro de una de esas funciones una variable de fuera. `arquero` no ejecuta tu función tal cual: la lee y la traduce, y no ve lo que hay alrededor. Se le pasa con `params()`:

```js
// variable-de-fuera.mjs — el error típico: usar dentro algo de fuera
import { from } from 'arquero';

const minimo = 10;
const tabla = from([{ salida: 'Foz de Biniés', inscritos: 12 }, { salida: 'Cañón de Añisclo', inscritos: 9 }]);
try {
  tabla.filter((d) => d.inscritos >= minimo);
} catch (error) {
  console.log(error.message.split('\n')[0]);
}
console.log(tabla.params({ minimo }).filter((d, $) => d.inscritos >= $.minimo).objects());
```

```
$ node variable-de-fuera.mjs
Invalid variable reference: "minimo"
[ { salida: 'Foz de Biniés', inscritos: 12 } ]
```

**En tu proyecto,** el resumen va en una ruta tuya, y sus datos salen de las fuentes, no de una lista escrita a mano. Si te faltan los habitantes de un pueblo, decide qué haces: dividir por `null` da `Infinity`.

### 1.2 El gráfico, con `chart.js`

`base.mjs` ya sirve la librería desde tu equipo, en `/librerias/`. No hace falta internet. En una página tuya, dentro de `publico/`:

```html
<canvas id="grafico" width="700" height="300" role="img" aria-label="Ocupación de las salidas, por dificultad"></canvas>
<script src="/librerias/chart.umd.js"></script>
<script type="module">
  const { datos } = await (await fetch('/api/ocupacion')).json();
  new Chart(document.querySelector('#grafico'), {
    type: 'bar',
    data: { labels: datos.map((d) => d.dificultad), datasets: [{ label: '% de plazas ocupadas', data: datos.map((d) => d.ocupacion) }] },
    options: { responsive: false, animation: false, scales: { y: { beginAtZero: true } } },
  });
</script>
```

`labels` son los nombres, y `data`, las cifras, en el mismo orden. **El error típico** es no empezar el eje en cero: una diferencia pequeña parece enorme. **Cómo se comprueba:** compara la barra más alta con la primera fila del resumen.

### 1.3 La frase

Debajo del gráfico, una frase que diga **qué se ve y qué se haría** con ello. Con el ejemplo: «Las salidas de dificultad alta son las que más se llenan: conviene ofrecer otra antes que ampliar las fáciles». Si la frase valdría para cualquier gráfico, no dice nada.

**Tienes el panel** cuando cambian los datos y cambia él. Si hay una cifra escrita a mano, no es un panel: es un dibujo.

## Apartado 2. Las pruebas

Ya las usaste en la [UD7, 7.2](ud7-servicios-web-rest.md#72-pruebas-que-se-repiten-solas). Aquí hay una cosa nueva: **probar qué pasa cuando falla otro.** Este fichero prueba el servicio de partes, que no es tuyo:

```js
// ejemplo.test.mjs — dos pruebas sobre el servicio de partes, que no es tuyo. Las tuyas son sobre tu aplicación
import { test } from 'node:test';
import assert from 'node:assert/strict';

const PARTES = process.env.PARTES_URL;
const mando = (modo) => fetch(`${PARTES}/_mando?modo=${modo}`);

test('un mes que no existe es un 400, y dice por qué', async () => {
  const respuesta = await fetch(`${PARTES}/api/partes?mes=2027-13`);
  assert.equal(respuesta.status, 400);
  assert.equal(typeof (await respuesta.json()).error, 'string');
});

test('con el mando en vacio, el servicio contesta sin la lista', async () => {
  await mando('vacio');
  try {
    const respuesta = await fetch(`${PARTES}/api/partes?mes=2027-01`);
    assert.equal(respuesta.status, 200);
    assert.equal((await respuesta.json()).datos, undefined);
  } finally {
    await mando('normal');      // pase lo que pase, el servicio se queda como estaba
  }
});
```

```
$ npm test
✔ un mes que no existe es un 400, y dice por qué
✔ con el mando en vacio, el servicio contesta sin la lista
ℹ tests 2
ℹ pass 2
ℹ fail 0
```

- **`npm test`** busca los ficheros que acaban en `.test.mjs`. Los tuyos van en `pruebas/`.
- **Los programas tienen que estar en marcha,** cada uno en su terminal.
- **`mando()`** hace fallar al servicio a propósito. Los modos están en el README de tu repositorio.
- **`finally`** se ejecuta siempre, también si la prueba falla. Sin él, un fallo deja el servicio estropeado, y las pruebas siguientes fallan por eso.

**Las tuyas son al menos tres, sobre tu aplicación, y una con una fuente que falla.** Para elegirlas, piensa qué se rompería sin que te dieras cuenta: los recuentos, el mes mal escrito, un pueblo que no está.

**El error típico** es una prueba que pasa siempre. **Cómo se comprueba:** para tu aplicación y lanza `npm test`. Tienen que fallar. Si alguna pasa con la aplicación parada, no la está probando.

**Cuando una prueba falle de verdad,** apunta qué era y cómo diste con ello. En la defensa se pregunta por un fallo que encontraste.
