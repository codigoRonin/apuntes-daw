# UD6. Proyecto integrador: la inteligencia artificial, dentro de una aplicación web

**Módulo optativo AOP1089 — Big Data e Inteligencia Artificial · 2.º DAW · IES Río Arba · Curso 2026-27 · 3.ª evaluación**

Esta unidad no trae contenido nuevo. Es una **guía**: dice qué se construye, qué se hace en cada sesión y dónde está explicado lo que vas a usar. El proyecto es **individual**.

**Vinculación con el resultado de aprendizaje.** El proyecto trabaja los tres últimos criterios del **RA5**, los que quedaban de la UD5:

| CE | Qué exige | Con qué lo demuestras |
|---|---|---|
| **RA5.f** · mínimo | Integrar técnicas de visión artificial y PLN en aplicaciones | Los tres huecos del suelo |
| RA5.e | Crear aplicaciones para la gestión del lenguaje natural y datos específicos de la empresa | La altura normal |
| RA5.g | Documentar el proceso y los resultados | `DOCUMENTACION.md`, con tu medida |

**Que RA5.f sea mínimo** quiere decir que sin él no se aprueba esta parte. Y pide las dos cosas: la imagen y el texto.

## Apartado 1. Qué vas a construir

El **Obrador Farinetas** reparte cada mañana pan y bollería por los pueblos. Quien reparte trae de cada entrega un **parte** en papel. Alguien de la oficina los lee uno a uno para saber qué pasó. Tú vas a hacer el programa que los lee.

![Un parte de entrega: el título del obrador, el número de pedido, la fecha, una nota de una línea y tres casillas, completo, con faltas y no entregado, con una marcada](figuras/ud6-fig01-parte.png)

De cada parte hay que sacar cuatro cosas de la imagen y una quinta que no está escrita en ningún sitio:

| Dato | De dónde sale | Técnica |
|---|---|---|
| Número de pedido, fecha y nota | De las líneas de texto | Visión: el lector de texto |
| Situación | De la casilla marcada | Visión: las casillas |
| **Motivo**: qué pasó | De entender la nota | Lenguaje natural |

Y todo eso, detrás de una dirección web, para que otro programa lo pida:

```
imagen  →  hueco 1: registro  →  hueco 2: motivo  →  resultados/registros.json  →  hueco 3: servicio  →  quien lo pida
```

**Para qué sirve.** Con los partes leídos, la oficina ve en una página qué pasó cada mes, y puede contestar a una tienda sin buscar un papel.

**El mismo caso está en tu proyecto de Desarrollo Web en Entorno Servidor.** Allí tu aplicación pide los partes a un servicio. Son dos entregas y dos notas: este servicio se corrige aquí, y tu aplicación, allí. Ninguna depende de que la otra funcione. Cuando tengas las dos, puedes juntarlas cambiando una línea de la configuración.

## Apartado 2. El contrato

Un **contrato** dice qué se puede pedir a un servicio y qué contesta. Este ya está decidido y no cambia. Se pide así:

```
GET /api/partes?mes=2027-01
```

Contesta un `200` con `total` y `datos`. Cada parte lleva siempre seis claves:

```
{
  "total": 1,
  "datos": [
    {
      "pedido_id": 999,
      "fecha": "2027-01-15",
      "situacion": "con faltas",
      "motivo": "falta",
      "nota": "Un ejemplo de nota.",
      "revisar": false
    }
  ]
}
```

Lo que más se olvida:

- `pedido_id` y `situacion` pueden ser `null`: no se ha podido leer. **No se inventan.** En ese caso `revisar` vale `true`.
- Un mes sin partes es un `200` con la lista vacía. No es un error.
- Un mes mal escrito, como `2027-1` o `enero`, es un `400` con `{ "error": "…" }`.

El contrato entero está en tu repositorio, en `ud6/contrato-partes.md`. **Léelo antes del hueco 2:** ahí pone qué motivo corresponde a cada caso, y cuál manda si pasan dos cosas a la vez.

## Apartado 3. Tres alturas

El proyecto se puede entregar a tres alturas. Cada una incluye la anterior.

| | Qué haces | Qué demuestras |
|---|---|---|
| **Suelo** | Los tres huecos, y los dos documentos: `DECISIONES.md` y `DOCUMENTACION.md` | Que integras imagen y texto en un servicio que funciona. Es lo que hace falta para aprobar |
| **Normal** | Además, mejoras el motivo: con lo que sabe la casilla, con un modelo de lenguaje comprobado, o con las dos cosas. Y lo mides | Que sabes comparar maneras de hacerlo, con cifras |
| **Por delante** | Además, entrenas un clasificador con las notas etiquetadas, lo guardas y lo comparas con tus reglas | Que eliges una técnica sabiendo qué ganas y qué pierdes |

**Empieza por el suelo, y termínalo.** Tres huecos terminados valen más que cinco a medias. Ir por delante no da puntos aparte: es otra manera de demostrar lo mismo que en la altura normal. Lo que vale cada parte está en la rúbrica, en Classroom.

## Apartado 4. Qué se hace en cada sesión

Son sesiones de 50 minutos. **Antes de la empresa haces los huecos 1 y 2**, con la UD5 todavía fresca. El 3 y los documentos, a la vuelta.

| Sesión | Qué se hace | Minutos |
|---|---|---|
| **Vie 26 de febrero** | Presentación del proyecto | 10 |
| | Repositorio y entorno (apartado 5) | 10 |
| | Hueco 1: número de pedido y fecha | 30 |
| **Mar 2 de marzo** | Hueco 1: casilla y nota | 15 |
| | Hueco 2: el motivo | 25 |
| | Commit y `git push` | 5 |
| | Lo que no haya salido | 5 |
| *Desde el 3 de marzo* | *Empresa. **No hay nada obligatorio de este módulo*** | |
| **Vie 21 de mayo** | Volver a entrar: el entorno y `comprobar.py` | 10 |
| | Hueco 3: el servicio, y el comprobador del contrato | 35 |
| | Lo que no haya salido, y `git push` | 5 |
| **Mar 25 de mayo** | Medir y escribir `DOCUMENTACION.md` | 35 |
| | Ensayo de la defensa, por parejas | 10 |
| | Lo que no haya salido, y `git push` | 5 |
| **Vie 28 de mayo, 13:30** | **Fin del plazo de entrega** | |
| **Mar 1 de junio** | **Defensa individual** | |
| Mié 2 de junio | Segunda oportunidad de defensa | |

**El primer día de clase a la vuelta es para volver a entrar.** Si es antes del viernes 21, esa sesión entera se dedica a eso: el entorno, recordar qué hace cada hueco y mirar tres notas que fallan. Entonces el viernes se empieza directamente con el hueco 3, y sobra tiempo. Si el primer día es el viernes, se hace en los diez minutos de la tabla.

**El suelo se hace en clase.** Está calculado para que quepa en estas sesiones.

**Si te atascas en el hueco 1,** dilo. El viernes 21, al acabar la clase, puedes pedirlo hecho: pierdes en el proyecto los puntos de ese hueco y sigues con los demás. En la defensa se te pregunta por él igual que por los otros.

**En casa, después de la vuelta,** puedes terminar lo que te falte y seguir con las alturas normal y por delante. Casi todo se puede hacer sin el equipo del aula: el apartado 11 dice qué hace falta para cada cosa. **Lo que hagas en casa se defiende igual** que lo que hagas en clase.

### Lo que tiene que quedar hecho antes de irte a la empresa

- Los huecos **1 y 2**, hasta donde hayas llegado.
- Todo subido, también la carpeta `resultados/`: `git status` no enseña cambios y has hecho `git push`. Si usas otro equipo en mayo, es lo único que tendrás.
- En `DECISIONES.md`, dos líneas: por dónde vas y qué te falta. Las leerás once semanas después.

Durante la empresa no se entrega ni se corrige nada. Si no abres el repositorio hasta el primer día de clase a la vuelta, no pasa nada: ese día empieza por volver a entrar.

## Apartado 5. Puesta en marcha

Se hace una vez, y es igual que en la UD5. Si cambias de equipo, se repite. Todas las órdenes se escriben desde `ud6/`.

**Paso 1. Tu repositorio.** Abre la tarea de la UD6 en Classroom, entra en el enlace del aula de código, acéptala y clona tu repositorio. Después, entra en su carpeta y en `ud6`:

```
git clone <dirección de tu repositorio>
cd <nombre de la carpeta que se ha creado>/ud6
```

**Paso 2. El entorno virtual.**

```
python -m venv .venv
source .venv/Scripts/activate     en Windows, Git Bash
.venv\Scripts\activate            en Windows, símbolo del sistema
source .venv/bin/activate         en Linux y macOS
```

*Comprobación:* el terminal muestra `(.venv)`. Se activa en **cada terminal nuevo**.

**Paso 3. Las bibliotecas.** Son las que ya conoces: Flask, de la UD4, y el lector de texto, de la UD5.

```
pip install flask rapidocr-onnxruntime requests python-dotenv
pip freeze > requirements.txt
```

Si el equipo es el mismo de la UD5, `pip` ya tiene descargado casi todo. Si no, son cientos de megas: hazlo antes de clase.

**Si algo falla,** el plan B es el del [paso 4 de la UD5](ud5-pln-vision-artificial.md). Y si con eso tampoco sale, activa el entorno de tu carpeta `ud5/` en vez de crear uno: tiene el lector instalado y solo le falta `pip install flask`.

**Paso 4. La comprobación.** `python comprobar.py` es tu mapa durante todo el proyecto: mira cada hueco por separado y dice cuál falta. Con la plantilla recién clonada sale esto:

```
$ python comprobar.py
Entorno
  bien   Python
  bien   el entorno virtual está activo
  bien   las bibliotecas
  bien   los datos

Hueco 1 · registro_parte.py · de la imagen al registro
  FALTA  1a · el número de pedido
  FALTA  1b · la fecha
  FALTA  1c · la casilla marcada
  FALTA  1d · la nota

Hueco 2 · clasificar.py · de la nota al motivo
  FALTA  2a · contesta siempre un motivo de la lista
  FALTA  2b · acierta bastantes

Hueco 3 · servicio_partes.py · la función por_mes
  FALTA  3a · los partes de un mes
  FALTA  3b · un mes mal escrito

4 bien, 8 por hacer y 0 con algo mal. Sigue por el primer FALTA o MAL de la lista.
```

El apartado «Entorno» tiene que salir entero con «bien». Los «FALTA» de los huecos son lo que te toca. Cuando algo esté hecho pero no salga, dirá «MAL», y debajo, qué ha pasado.

## Apartado 6. Hueco 1: de la imagen al registro

**Fichero:** `registro_parte.py`. **Se parece a:** `registro_de_etiqueta`, en el [apartado 6.2 de la UD5](ud5-pln-vision-artificial.md#apartado-62-de-las-lineas-leidas-al-registro).

El lector ya está puesto. Mira primero **qué te da**, con un parte cualquiera:

```
$ python -c "from leer import lineas; print(*lineas('partes/PAR-09.png'), sep='\n')"
('OBRADOR FARINETAS : PARTE DE ENTREGA', 0.85)
('Pedido: 42', 0.82)
('Fecha: 06/04/2026', 0.87)
('Sali tarde del obrador. Entregado a las nueve.', 0.9)
('completo', 0.83)
('con faltas', 0.85)
('no entregado', 0.88)
```

**Puede no salirte letra a letra igual.** Según tu versión de Python, `pip` instala una versión u otra del lector, y alguna deja palabras juntas (`Pedido:42`, `Salitardedelobrador`). No es un fallo tuyo, y `comprobar.py` lo tiene en cuenta. Escribe el patrón del número de forma que valga con espacio y sin él.

Siempre salen en este orden: el título, el pedido, la fecha, la nota y las tres casillas. De ese parte tiene que salir este registro:

```
{'pedido_id': 42, 'fecha': '2026-04-06', 'situacion': 'completo', 'nota': 'Sali tarde del obrador. Entregado a las nueve.'}
```

Son cuatro piezas, y puedes hacerlas de una en una:

| Pieza | Qué hay que hacer | Dónde está explicado |
|---|---|---|
| **1a** · `pedido_id` | Un patrón que encuentre el número que va **detrás de** «Pedido». Se guarda como entero | [UD5, 2.2](ud5-pln-vision-artificial.md#apartado-22-expresiones-regulares-fechas-cantidades-y-codigos) |
| **1b** · `fecha` | Un patrón con tres grupos, y darle la vuelta: año, mes y día | [UD5, 4.2](ud5-pln-vision-artificial.md#apartado-42-con-reglas-del-patron-al-diccionario) |
| **1c** · `situacion` | Llamar a la función que mira las casillas. Es una línea | [UD5, 5.2](ud5-pln-vision-artificial.md#apartado-52-contornos-y-cajas-localizar-las-casillas) |
| **1d** · `nota` | Quedarte con las líneas que van entre la fecha y las casillas, unidas en un texto | Es un corte de la lista `leidas` |

**El error típico** es `PATRON.search(texto).group(1)` sin mirar antes si ha encontrado algo. En alguno de los 48 partes el número no se lee: `search` devuelve `None` y el programa se para. Pregunta primero, y si no hay nada, deja el `None`.

**Cómo se comprueba:** `python comprobar.py` da «bien» en 1a, 1b, 1c y 1d.

**Cuando lo tengas,** lee las 48 imágenes. Tarda alrededor de un minuto, y solo la primera vez:

```
$ python leer_partes.py
```

## Apartado 7. Hueco 2: de la nota al motivo

**Fichero:** `clasificar.py`. **Se parece a:** las reglas sobre palabras del [apartado 2 de la UD5](ud5-pln-vision-artificial.md#apartado-2-patrones-en-texto-con-reglas).

La función `motivo_de` recibe una nota y contesta uno de cinco motivos. En el suelo se hace con **pistas**: palabras, o trozos de palabra, que delatan cada caso.

1. Abre `partes_etiquetados.csv` y lee diez notas con su motivo.
2. Apunta, para cada motivo, dos o tres pistas.
3. Recorre los motivos **en el orden del contrato**. El primero que tenga una pista en la nota es el que se contesta.
4. Si ninguno la tiene, es `ninguna`.

**Tres cosas que ahorran tiempo.** Pasa la nota a minúsculas antes de buscar. Escribe las pistas sin tildes, porque el lector las pierde casi todas ([UD5, 6.3](ud5-pln-vision-artificial.md#apartado-63-tildes-enes-y-como-se-compara-lo-leido)). Y, si puedes, que cada pista sea una sola palabra: si el lector junta dos, una pista con un espacio en medio deja de encontrarse.

**No busques acertarlas todas.** Hay notas puestas para que unas reglas razonables fallen, y en algunas dos personas no se pondrían de acuerdo. `medir.py` te dice cuántas aciertas, cuántas bastan para dar el hueco por hecho, y cuáles fallas:

```
$ python medir.py
```

**El error típico** es seguir añadiendo pistas hasta que salgan todas. Cada pista nueva arregla una nota y puede estropear otra. **Cómo se comprueba:** después de cada cambio, `python medir.py` otra vez, y mira el total, no solo la nota que querías arreglar.

**Guarda tus tres fallos preferidos.** Los vas a necesitar en la documentación y en la defensa: qué dice la nota, qué contestan tus reglas y por qué.

## Apartado 8. Hueco 3: el servicio

**Fichero:** `servicio_partes.py`, la función `por_mes`. **Se parece a:** la función `precio`, en el [apartado 7.2 de la UD4](ud4-plataformas-modelos-ia.md#apartado-72-un-servicio-minimo-el-modelo-de-la-ud3-detras-de-una-direccion).

El resto del servicio está hecho. La variable `partes` ya tiene la lista con todos los registros. Tu función:

1. **Lee** `mes` de la dirección. Aquí no viene en un JSON, como en la UD4, sino detrás del `?`: `request.args.get("mes", "")`.
2. **Comprueba** que está bien escrito. Si no, contesta el `400`, con su mensaje.
3. **Elige** los partes cuya fecha empieza por ese mes.
4. **Contesta** `total` y `datos`, y borra la línea que contestaba el `501`.

Hacen falta dos terminales, los dos en `ud6/` y con el entorno activo. En el primero, `python servicio_partes.py`. Se queda ocupado. En el segundo:

```
$ python comprobar_contrato.py --url http://127.0.0.1:5000
  bien   los doce meses contestan 200, en JSON, con total y datos
  bien   los 48 partes tienen sus seis claves, con sus tipos y sus valores
  bien   hay partes que mirar
  bien   ningún pedido sale dos veces
  bien   un mes sin partes: 200, total 0 y la lista vacía
  bien   un mes que falta o está mal escrito: 400, con su error en JSON
  bien   otra ruta: 404

Cumple el contrato.
```

Abre también `http://127.0.0.1:5000/` en el navegador y cambia de mes.

**El error típico** es comprobar solo que el mes no esté vacío: `2027-1` pasa, y contesta una lista vacía como si ese mes no tuviera partes. **Cómo se comprueba:** `comprobar.py` prueba cinco meses mal escritos.

**Si cambias tus reglas,** lanza otra vez `python leer_partes.py` y reinicia el servicio. Lee los registros al arrancar.

## Apartado 9. La altura normal

Con los tres huecos hechos, elige al menos una de estas dos.

**Lo que sabe la casilla.** Hasta ahora el motivo sale solo de la nota. Pero la casilla también dice algo: ¿puede ser `cerrado` un parte marcado como completo? Escribe `clasificar_casilla.py`, con una función `motivo_de(nota, situacion=None)` que use las dos cosas. Mídelo sin tocar lo anterior:

```
$ python medir.py --con clasificar_casilla
```

**Un modelo de lenguaje, comprobado.** Escribe `clasificar_modelo.py`, con la misma función. Usa `preguntar()`, de `modelo.py`, y trata la respuesta como en el [apartado 6.3 de la UD4](ud4-plataformas-modelos-ia.md#apartado-63-pedir-json-y-no-fiarse): que sea JSON, con la clave que pediste y con un motivo de la lista. **Si algo falla, contestan tus reglas.**

- El servidor de pruebas y su fichero de reglas están en Classroom, en «Para la altura normal». Cópialos a `ud6/`, copia `.env.example` como `.env` y arráncalo con `python servidor_pruebas.py --reglas reglas_partes.json`. **No es un modelo:** sus aciertos no dicen nada de uno real.
- Después puedes cambiar el `.env` y probar con tu modelo en local, o con la plataforma. Son 48 peticiones: mira antes tu cuota. Tu `.env` no se sube nunca.

**Lo que se entrega de más:** en `DOCUMENTACION.md`, una tabla con los aciertos de cada manera, y un párrafo que diga cuál pondrías en el obrador y por qué. Para guardar los registros con la que elijas: `python leer_partes.py --con clasificar_casilla`.

## Apartado 10. Por delante

Entrena un clasificador con las notas etiquetadas, como en el [apartado 3.2 de la UD5](ud5-pln-vision-artificial.md#apartado-32-el-clasificador-en-un-pipeline), y guárdalo con `joblib`, como en el [3.4 de la UD3](ud3-aprendizaje-automatico.md#apartado-34-utilizar-el-modelo-los-anuncios-nuevos). Hace falta `pip install scikit-learn`. Después, `clasificar_aprendido.py`, con su `motivo_de`, que lo cargue.

**Cuidado con la medida.** Si entrenas con las 48 notas y mides con las mismas 48, acierta casi todas, y no significa nada: ya había visto las respuestas. Mídelo con validación cruzada ([UD3, 5.3](ud3-aprendizaje-automatico.md#apartado-53-validacion-cruzada-por-que-la-prueba-es-una-loteria)) y compara **esa** cifra con la de tus reglas.

## Apartado 11. Si te has quedado atrás

Puedes hacer el suelo con lo que hay en esta guía y tres apartados. En este orden:

| Si no recuerdas… | Lee | Antes del |
|---|---|---|
| Qué es un patrón y qué devuelve `search` | [UD5, 2.2](ud5-pln-vision-artificial.md#apartado-22-expresiones-regulares-fechas-cantidades-y-codigos) | Hueco 1 |
| Cómo se pasa de un texto a un diccionario | [UD5, 4.2](ud5-pln-vision-artificial.md#apartado-42-con-reglas-del-patron-al-diccionario) | Hueco 1 |
| Qué es un servicio y qué hace `jsonify` | [UD4, 7.2](ud4-plataformas-modelos-ia.md#apartado-72-un-servicio-minimo-el-modelo-de-la-ud3-detras-de-una-direccion) | Hueco 3 |

- **Los huecos no se estorban.** `comprobar.py` los mira por separado: si te atascas en el 1, haz el 2.
- **Las piezas del hueco 1 tampoco.** Con tres de cuatro, el programa funciona. La que no puede faltar es la fecha: un parte sin fecha no sale en ningún mes.
- **La orden para saber por dónde sigues es siempre la misma:** `python comprobar.py`, y el primer «FALTA» o «MAL» de la lista.

### Qué puedes hacer en casa, y qué hace falta

No hace falta tarjeta gráfica, ni MySQL, ni la red del centro. Una vez instalado, tampoco internet. Primero, `git pull`: tu repositorio trae lo que hiciste en clase.

| Qué | Qué necesitas en ese equipo |
|---|---|
| `DECISIONES.md` y `DOCUMENTACION.md` | Un navegador: se pueden escribir en la web de GitHub |
| Hueco 2, `medir.py` y las reglas con la casilla | Python, y nada más. Las imágenes ya están leídas: están en `resultados/` |
| Hueco 3 y el comprobador del contrato | Además, `pip install flask` |
| El modelo de lenguaje | Además, `pip install requests python-dotenv` |
| El clasificador que aprende | Además, `pip install scikit-learn` |
| Hueco 1, o leer otra vez las imágenes | La puesta en marcha entera, la del apartado 5 |

`comprobar.py` funciona en todos los casos: mira lo que puede, y de lo demás dice qué falta en ese equipo.

**Si no tienes un equipo en casa,** dilo en clase cuanto antes. El suelo no depende de tenerlo.

## Apartado 12. La entrega y la defensa

**Se entrega** en tu repositorio, hasta el **viernes 28 de mayo de 2027 a las 13:30**:

- Los tres huecos.
- `DOCUMENTACION.md`, con sus cinco apartados: qué hace, cómo se arranca, cuánto acierta, qué no sabe hacer y qué datos no salen del equipo. Media página basta. El modelo es la ficha del [apartado 9.1 de la UD4](ud4-plataformas-modelos-ia.md#apartado-91-desplieguemd-la-ficha-del-servicio), más corta.
- `DECISIONES.md`, con sus dos apartados.
- En `evidencias/`, tres ficheros que se escriben solos, con el servicio en marcha:

```
python comprobar.py > evidencias/comprobar.txt
python medir.py > evidencias/medida.txt
python comprobar_contrato.py --url http://127.0.0.1:5000 > evidencias/contrato.txt
```

Antes del último commit, `python comprobar.py --entrega` dice si falta algo a la vista. No pone nota.

**La defensa es individual, el martes 1 de junio, en clase.** En la 3.ª evaluación es tu prueba individual, y tiene nota propia. Con tu programa delante:

- Seguirás un parte desde la imagen hasta la respuesta del servicio, y dirás qué pasa si un dato no se lee.
- Cambiarás una de tus reglas, y contarás qué pasa con los aciertos.
- Dirás cuánto acierta tu programa, de dónde sale esa cifra, qué no sabe hacer y cómo lo sabes.
- Explicarás de qué manera pones el motivo y por qué esa, y qué datos no salen del equipo.

Se hace en tu equipo, sin internet. Un proyecto que funciona y no sabes explicar no aprueba. Cómo se valora el proyecto y cómo se valora la defensa está en sus rúbricas, en Classroom.

## Apartado 13. La IA en esta unidad

Puedes usar un asistente con la regla de todo el módulo: **el uso se declara en `DECISIONES.md`**, y lo que entregas lo sabes explicar.

- **Usos razonables:** que te explique un mensaje de error, que te diga qué casa un patrón tuyo o que te proponga maneras de decir lo mismo en una nota.
- **Lo que debes comprobar siempre:** un patrón que te den, con las cuatro piezas de `comprobar.py`; y unas pistas nuevas, con `medir.py`. Un asistente no ha visto tus imágenes ni ha contado tus aciertos.
- **Lo que no debes darle:** tu `.env`.

**Ninguna imagen tuya.** Se trabaja con los 48 partes de la plantilla. No añadas fotos, ni albaranes de verdad, ni para probar: una imagen lleva dentro más de lo que se ve ([UD5, 8.3](ud5-pln-vision-artificial.md#apartado-83-lo-que-no-se-envia)).
