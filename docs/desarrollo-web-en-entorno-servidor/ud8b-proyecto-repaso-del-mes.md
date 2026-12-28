# UD8, segunda parte. Proyecto: el repaso del mes

**Módulo 0613 — Desarrollo Web en Entorno Servidor · 2.º DAW · IES Río Arba · Curso 2026-27 · 3.ª evaluación**

Aquí está el enunciado del proyecto: qué se construye, qué se hace en cada sesión y dónde está explicado lo que vas a usar. Continúa la [primera parte de la UD8](ud8a-aplicaciones-web-hibridas.md). El proyecto es **individual**.

**Vinculación con el resultado de aprendizaje.** El proyecto trabaja el **RA9** entero:

| CE | Qué exige | Con qué lo demuestras |
|---|---|---|
| **RA9.c** · mínimo | Crear una aplicación web que recupere y procese repositorios de información ya existentes | La ruta que junta las tres fuentes |
| **RA9.e** · mínimo | Utilizar librerías y frameworks para incorporar funcionalidades específicas | La población, leída con una librería |
| **RA9.f** · mínimo | Programar servicios y aplicaciones con información y código de terceros | Los partes, pedidos a su servicio |
| RA9.a y b | Reconocer las ventajas de reutilizar, e identificar tecnologías | La ficha de fuentes y `DECISIONES.md` |
| RA9.d | Crear repositorios propios a partir de información existente | Tu fichero de datos |
| RA9.g | Utilizar librerías de análisis de datos | El panel |
| RA9.h | Probar, depurar y documentar | El README y las pruebas |

**Que tres sean mínimos** quiere decir que sin ellos no se aprueba. Son los tres del suelo.

## Apartado 1. Qué vas a construir

El **Obrador Farinetas** quiere sentarse una vez al mes y repasar qué pasó con sus entregas. Lo que necesita saber está repartido en tres sitios que no se conocen entre sí:

| Fuente | Qué sabe | Cómo llega |
|---|---|---|
| **Los pedidos** | Qué pidió cada cliente, de qué pueblo y qué día | Una API como la de la UD7, que contesta por páginas |
| **Los municipios** | Cuántos habitantes tiene cada pueblo | Un fichero CSV de datos abiertos del Instituto Geográfico Nacional |
| **Los partes de entrega** | Cómo acabó la entrega: completa, con faltas o sin entregar, y por qué | Otro servicio web, que no es tuyo y puede fallar |

Tu aplicación las junta. Se le pide un mes, y contesta los pedidos de ese mes con los habitantes de cada pueblo y lo que dice su parte:

```
pedidos  ─┐
municipios ├──>  tu aplicación  ──>  la página de repaso
partes   ─┘
```

**Para qué sirve.** Ejea es de los pueblos que más piden, pero también tiene muchos más habitantes. Con los tres datos juntos se ve si un pueblo pequeño pide mucho para lo que es, y si las entregas que fallan se repiten en el mismo sitio.

**No hace falta cursar Big Data.** El servicio de partes se te da hecho y es igual para todo el grupo: contra él se corrige tu aplicación. Si cursas el módulo, allí construirás un servicio que contesta lo mismo. Son dos entregas y dos notas, y ninguna depende de que la otra funcione. Cuando tengas las dos, puedes juntarlas cambiando una línea de tu `.env`.

## Apartado 2. El contrato

Lo que se ve desde fuera está decidido y no cambia. Lo de dentro es tuyo.

```
GET /api/mes/2027-01
```

Contesta un `200` como este. Los datos son un ejemplo inventado:

```
{
  "mes": "2027-01",
  "total": 2,
  "con_parte": 1,
  "sin_parte": 1,
  "datos": [
    {
      "id": 999,
      "fecha": "2027-01-15",
      "cliente": "Tienda de ejemplo",
      "pueblo": "Sádaba",
      "habitantes": 1284,
      "situacion": "con faltas",
      "motivo": "falta"
    },
    {
      "id": 1000,
      "fecha": "2027-01-16",
      "cliente": "Bar de ejemplo",
      "pueblo": "Sádaba",
      "habitantes": 1284,
      "situacion": null,
      "motivo": null
    }
  ],
  "fuentes": ["Obra derivada de NGMEP 2026 CC-BY 4.0 ign.es", "Partes de entrega del Obrador Farinetas"]
}
```

| Caso | Qué contesta |
|---|---|
| Un mes con pedidos | `200`. Salen **todos** los pedidos de ese mes, tengan parte o no |
| Un pedido sin parte | `situacion` y `motivo` valen `null` |
| Un pueblo que no está en el fichero | `habitantes` vale `null`. No es un `0` |
| Un mes sin pedidos | `200`, con los tres recuentos a 0 y la lista vacía. No es un error |
| Un mes mal escrito, como `2027-1`, `2027-13` o `enero` | `400`, con `{ "error": "…" }` |
| Una fuente falla, o contesta `200` pero sin lo que tenía que traer | `502`, con su error. La aplicación sigue en marcha |
| Una fuente tarda demasiado | `504`, con su error |

**Dos avisos sobre los partes.** Un mes sin partes trae `datos` con la lista vacía: está bien, y no es un fallo. Un `200` en el que no viene `datos` sí lo es. Y algunos partes traen `pedido_id` con valor `null`: nadie pudo leer el número. No son de ningún pedido, así que no se casan con ninguno. No se adivinan.

## Apartado 3. Tres alturas

El proyecto se puede entregar a tres alturas. Cada una incluye la anterior.

| | Qué haces | Qué demuestras |
|---|---|---|
| **Suelo** | Las tres piezas del apartado 6, la ficha de fuentes, el README y `DECISIONES.md` | Que juntas información de otros en una aplicación que aguanta sus fallos. Es lo que hace falta para aprobar |
| **Normal** | Además, tu propio fichero de datos, un panel con su gráfico y pruebas | Que conviertes esos datos en algo con lo que se decide, y compruebas que funciona |
| **Por delante** | Además, cambias una fuente dada por una de verdad: tu API de la UD7, con su base de datos, o el servicio del tiempo, para ver si las entregas que fallan coinciden con la lluvia | Que tu aplicación no está atada a una fuente concreta |

**Empieza por el suelo, y termínalo.** Tres piezas terminadas valen más que cinco a medias. Ir por delante no da puntos aparte: es otra manera de demostrar lo mismo que en la altura normal. Lo que vale cada parte está en la rúbrica, en Classroom.

## Apartado 4. Qué se hace en cada sesión

Todo se hace a la vuelta de la empresa, en sesiones de 100 minutos.

| Sesión | Qué se hace | Minutos |
|---|---|---|
| **Vie 21 de mayo** | Volver a entrar: el entorno, arrancar todo y releer tu código de la primera parte | 40 |
| | Pieza 1: la población | 35 |
| | Pieza 2: los partes, cuando todo va bien | 25 |
| **Lun 24 de mayo** | Pieza 2: los partes, cuando algo falla | 20 |
| | Pieza 3: la ruta que lo junta todo | 70 |
| | Lo que no haya salido, y `git push` | 10 |
| **Vie 28 de mayo** | Ficha de fuentes, README y `DECISIONES.md` | 25 |
| | Ensayo de la defensa, por parejas | 25 |
| | Lo que no haya salido, y `git push` | 50 |
| **Vie 28 de mayo, 13:30** | **Fin del plazo de entrega** | |
| **Lun 31 de mayo** | **Defensa individual** | |
| Mié 2 de junio | Segunda oportunidad de defensa | |

**El primer día de clase a la vuelta es para volver a entrar.** La tabla está hecha para que sea el viernes 21. Si es antes, ese día se vuelve a entrar y se hace la población, y todo lo demás se adelanta.

**El suelo se hace en clase.** Está calculado para que quepa en estas sesiones, con una hora de margen.

**Durante la empresa no hay nada obligatorio de este módulo.** Si no abres el repositorio hasta el primer día de clase, no pasa nada.

**Si te atascas en una pieza,** dilo. El lunes 24 puedes pedirla hecha: pierdes en el proyecto los puntos de esa pieza y sigues con las demás. En la defensa se te pregunta por ella igual que por las otras. **Es una pieza por persona:** con dos, el suelo se queda en un 3,5 y no llega al 4. Una segunda solo se da a quien ya tenga hecha parte de la altura normal.

### Qué puedes hacer en casa, después de la vuelta

Puedes terminar lo que te falte y seguir con las otras dos alturas. **Lo que hagas en casa se defiende igual** que lo que hagas en clase.

| Qué | Qué necesitas en ese equipo |
|---|---|
| La ficha de fuentes, el README y `DECISIONES.md` | Un navegador: se pueden escribir en la web de GitHub |
| Las tres piezas, el fichero propio, el panel y las pruebas | Node y tu repositorio. Internet, solo para `npm ci` |
| Por delante, con tu API de la UD7 | Además, MySQL, con la base de datos del obrador |
| Por delante, con el servicio del tiempo | Además, internet |

Los servicios de pedidos y de partes vienen en tu repositorio y funcionan sin red y sin base de datos. Antes de empezar en otro equipo, `git pull`; al acabar, `git push`.

**Si no tienes un equipo en casa,** dilo en clase cuanto antes. El suelo no depende de tenerlo.

## Apartado 5. Puesta en marcha

1. Acepta la tarea en el aula de código, con el enlace de Classroom, y clona tu repositorio.
2. Instala lo que hace falta con `npm ci`.
3. Copia el fichero de configuración de ejemplo como `.env`. Lleva los puertos y las direcciones de los dos servicios. No se sube nunca.
4. Arranca, en dos terminales, el servicio de pedidos y el de partes. Se quedan ocupados.
5. En un tercero, tu aplicación, con `npm start`.

Las órdenes exactas de cada paso están en el README de tu repositorio.

**Lo que ya viene hecho:** los dos servicios, el fichero de municipios con su ficha, la tabla que dice el código oficial de cada pueblo, la función que trae todos los pedidos página a página, el Express montado con su tratamiento de errores, y la página de repaso, que pinta lo que contesta tu ruta.

## Apartado 6. Las tres piezas

Se pueden hacer y probar por separado.

### Pieza 1. La población de cada pueblo (RA9.e)

Una función a la que le das un pueblo y te dice sus habitantes, sacados del CSV, y su nombre tal como sale de él.

| Qué hay que resolver | Dónde está explicado |
|---|---|
| Leer el fichero con `csv-parse`: su separador y su cabecera | [UD8, 3.2](ud8a-aplicaciones-web-hibridas.md#32-un-csv-de-verdad-y-la-libreria-que-lo-lee) |
| Que «Sádaba» se lea «Sádaba» | [UD8, 3.3](ud8a-aplicaciones-web-hibridas.md#33-la-codificacion-y-una-letra-invisible) |
| Que los habitantes sean un número | [UD8, 3.4](ud8a-aplicaciones-web-hibridas.md#34-los-numeros-que-parecen-numeros) |
| Encontrar el pueblo por su código, y no por su nombre | [UD8, 4.2](ud8a-aplicaciones-web-hibridas.md#42-casar-dos-fuentes-la-llave) |

**El error típico** es copiar las opciones de lectura de la primera parte sin mirar este fichero. Es otro, y viene de otra manera. **Cómo se comprueba:** pide Sádaba, que tiene 1284 habitantes, y un pueblo que no exista, que da `null`.

### Pieza 2. Los partes de un mes (RA9.f)

Una función a la que le das un mes y te devuelve la lista de partes que contesta el otro servicio. Lee antes su contrato, que está en tu repositorio.

| Qué hay que resolver | Dónde está explicado |
|---|---|
| Pedirlos, con el mes en la consulta. Vale `axios`, y vale `pedirJson()`, que ya viene en `fuentes/pedir.mjs`. Elige tú, y di por qué en `DECISIONES.md` | [UD8, 2.2](ud8a-aplicaciones-web-hibridas.md#22-la-consulta-escrita-por-programa) y [2.6](ud8a-aplicaciones-web-hibridas.md#26-la-misma-peticion-con-una-libreria-axios) |
| Mirar lo que llega antes de usarlo | [UD8, 2.3](ud8a-aplicaciones-web-hibridas.md#23-el-codigo-de-estado-y-lo-que-hay-dentro) |
| Que no te deje esperando | [UD8, 2.4](ud8a-aplicaciones-web-hibridas.md#24-cuando-tarda-y-cuando-no-es-json) |
| Qué contestas tú cuando falla él | [UD8, 2.7](ud8a-aplicaciones-web-hibridas.md#27-que-contestas-tu-cuando-falla-el-otro) |

**El error típico** es probar solo con el servicio sano. **Cómo se comprueba:** el servicio de partes tiene un mando para portarse mal. Ponlo a fallar, a contestar sin datos y a tardar, y mira qué contesta tu aplicación cada vez.

### Pieza 3. La ruta que lo junta (RA9.c)

`GET /api/mes/:mes`: comprueba el mes, trae los pedidos, se queda con los de ese mes y le pone a cada uno lo que saben las otras dos fuentes.

| Qué hay que resolver | Dónde está explicado |
|---|---|
| Traer todos los pedidos, no solo la primera página | Viene hecho. Por qué hace falta: [UD8, 4.1](ud8a-aplicaciones-web-hibridas.md#41-todas-las-salidas-pasar-las-paginas) |
| Encontrar el parte de cada pedido | [UD8, 4.2](ud8a-aplicaciones-web-hibridas.md#42-casar-dos-fuentes-la-llave) |
| Una ruta que junta varias fuentes | [UD8, 4.4](ud8a-aplicaciones-web-hibridas.md#44-tu-fichero-servidormjs) |

**El error típico** es recorrer los partes en vez de los pedidos: salen solo los pedidos que tienen parte, y faltan casi todos. **Cómo se comprueba:** enero de 2027 tiene 18 pedidos, y 4 de ellos tienen parte.

**Si vas mal de tiempo,** haz primero la ruta solo con los pedidos del mes. Después añade los habitantes, y al final, los partes. Cada paso funciona sin el siguiente.

### Los documentos del suelo

- **La ficha de fuentes**, media página: de cada fuente, de quién es, con qué condiciones se usa y qué trabajo te ahorra. El fichero de municipios obliga a citar a quien lo publica, y esa cita tiene que verse en la página.
- **El README:** qué hace tu aplicación y cómo se arranca, con las órdenes. Tiene que servirle a quien no la conoce.
- **`DECISIONES.md`**, con sus dos apartados: decisiones técnicas, donde dices qué librerías usas y por qué, y uso de inteligencia artificial.

## Apartado 7. La altura normal

Son tres cosas, y cada una se puede hacer sin las otras.

- **Tu propio fichero de datos (RA9.d).** Un programa que lea las fuentes y escriba un fichero pequeño, con lo que tu aplicación necesita y nada más. Es lo que hiciste en [UD8, 3.5](ud8a-aplicaciones-web-hibridas.md#35-tu-fichero-construir-lugaresmjs). Si se lanza dos veces, da lo mismo, y tu aplicación lo usa.
- **El panel (RA9.g).** Un resumen calculado con una librería de análisis de datos, con su gráfico y una frase que diga qué se ve en él. Por ejemplo, qué pueblos piden más **para los habitantes que tienen**.
- **Las pruebas (RA9.h).** Al menos tres, tuyas, que se lancen con `npm test`. Una, con una fuente que falla.

El panel y las pruebas tienen [una hoja propia](ud8b-hoja-panel-y-pruebas.md). Para el suelo no hace falta.

## Apartado 8. La entrega

Se entrega en tu repositorio, hasta el **viernes 28 de mayo de 2027 a las 13:30**. Cuenta lo que esté allí a esa hora.

- La aplicación, con sus tres piezas.
- La ficha de fuentes, el README y `DECISIONES.md`. **Sin `DECISIONES.md`, la entrega no se admite.**
- Si has llegado, el fichero propio con el programa que lo hace, el panel y las pruebas.

No subas `.env` ni `node_modules/`.

**Se tiene que poder arrancar.** Quien corrige clona tu repositorio en una carpeta limpia, hace `npm ci`, pone su `.env` y sigue tu README. Pruébalo así antes del último commit: clónalo en otra carpeta y arráncalo desde allí.

## Apartado 9. La defensa

**Es individual, el lunes 31 de mayo, en clase.** En la 3.ª evaluación es tu prueba individual, y tiene nota propia. Con tu programa delante, sin internet y sin ayuda:

1. **Harás un cambio en tu código.** Todo el grupo a la vez, cada persona con una tarjeta distinta, en 20 minutos. Tiene tres piezas pequeñas: una en cómo procesas lo que recoges (RA9.c), otra en lo que sacas del fichero con la librería (RA9.e) y otra en lo que haces con el servicio de partes (RA9.f). Pide un resultado, no una línea concreta.
2. **Lo explicarás.** Diez minutos por persona: qué has cambiado, qué pasa cuando el servicio de partes falla, el camino de un dato desde su fuente hasta la página, para qué te sirve una de tus librerías y por qué esa, qué debes a una de tus fuentes, cómo compruebas que tu aplicación hace lo que dice, y un fallo que encontraste y cómo diste con él. Si has hecho el panel o tu fichero de datos, también se te pregunta por eso.

**Cómo se prepara.** Ponte tú los cambios: ordena de otra manera, saca otra columna del fichero, enseña otro dato del parte. Si puedes hacer uno de cada clase en 20 minutos y contar qué has tocado, llegas bien.

Un proyecto que funciona y no sabes explicar ni cambiar no aprueba. Cómo se valora el proyecto y cómo se valora la defensa está en sus rúbricas, en Classroom.

## Apartado 10. La IA en este proyecto

Puedes usar un asistente con la regla de todo el módulo: **el uso se declara en `DECISIONES.md`**, y lo que entregas lo sabes explicar.

- **Usos razonables:** que te explique un mensaje de error, que te diga qué hace una opción de la librería o que te proponga casos para probar.
- **Lo que debes comprobar siempre:** las opciones de lectura, contra este fichero; y lo que contesta tu ruta, contra el contrato. Un asistente no ha visto tus datos.
- **Lo que no debes darle:** tu `.env`.

En la defensa no se usa.
