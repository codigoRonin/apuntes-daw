# UD5. Procesamiento de lenguaje natural y visión artificial

**Módulo optativo AOP1089 — Big Data e Inteligencia Artificial · 2.º DAW · IES Río Arba · Curso 2026-27 · 7 horas · 2.ª evaluación**

**Vinculación con el resultado de aprendizaje.** Esta unidad trabaja los cuatro primeros criterios del **RA5**: *"Aplica técnicas de procesamiento de lenguaje natural y visión artificial, extrayendo información en distintos formatos"* (Resolución de 10 de julio de 2025, bloque IFC303). En la UD4 aprendiste a hablar con un modelo: configurarlo, llamarlo, medirlo. Aquí cambia la pregunta. Ya no es «¿cómo llamo al modelo?», sino «tengo un texto escrito por una persona, o una imagen, y necesito **datos**: un número, una fecha, un código». Sacar esos datos es el trabajo de dos familias de técnicas: el **procesamiento de lenguaje natural** (PLN), que trata textos, y la **visión artificial**, que trata imágenes. Los tres criterios restantes del RA5 son del proyecto de la UD6.

| CE | Qué exige (resumen) | Apartado donde se trabaja |
|---|---|---|
| RA5.a | Identificar las herramientas disponibles para PLN y visión artificial | Apartado 1 |
| RA5.b | Aplicar algoritmos para el reconocimiento de patrones en texto e imágenes | Apartados 2 y 3 (texto) y apartado 5 (imágenes) |
| RA5.c | Obtener información de un texto y/o una imagen | Apartado 4 (texto) y apartados 6 y 8 (imágenes) |
| RA5.d | Evaluar los resultados obtenidos y su aplicabilidad en diferentes contextos | Apartado 7, con el método que se practica en los apartados 3.3, 4.3 y 6.2 |

**Sobre los criterios mínimos.** La programación declara **mínimos** los criterios **RA5.b y RA5.c**: reconocer patrones y obtener información. Sin evidencia positiva en los dos no se alcanza la suficiencia en esta parte del RA5. Los otros dos, identificar herramientas y evaluar, gradúan la calificación por encima de ella. Traducido: un programa que saca bien los datos de un texto y de una imagen es la base; saber decir con cifras cuánto acierta, dónde falla y para qué no sirve es la nota alta.

**Sobre el calendario.** La unidad ocupa siete sesiones de la 2.ª evaluación. Su actividad evaluativa y la parte del examen que le corresponde computan en la **2.ª evaluación**; las fechas de entrega y de defensa están en el Classroom del módulo.

**Al terminar esta unidad sabrás:** decir qué herramientas hay para tratar textos e imágenes y con qué criterios se elige una; escribir reglas que encuentran fechas, cantidades y códigos en un texto, y saber qué se les escapa; entrenar un clasificador de textos y leerlo con desconfianza; convertir un texto libre en un **registro** comprobado, con reglas y con un modelo de lenguaje, y detectar lo que el modelo añade por su cuenta; tratar una imagen como la tabla de números que es, localizar formas y colores en ella y leer el texto que contiene; medir todo eso campo a campo contra datos puestos por una persona; y decidir, con esas cifras, qué técnica sirve en cada contexto.

**Uso instrumental y evaluación.** Esta unidad **usa** lo que construiste en la UD4: tu `modelo.py`, tu `.env` y tu modelo en local. No se vuelven a evaluar aquí: eso es el RA4. Aquí se evalúa lo que haces con los textos y las imágenes.

**Entorno de trabajo de la unidad.** El taller de siempre — Python, entorno virtual, el editor configurado como explica el recurso *Entorno de trabajo: VS Code para Python* — con estas bibliotecas:

| Biblioteca | Para qué | ¿La conoces? |
|---|---|---|
| **spaCy**, con su modelo en español | Escribir reglas sobre las palabras de un texto (apartado 2) | Sí, de la UD1. Allí aplicaste su modelo tal cual; aquí le escribes reglas |
| **scikit-learn** | Clasificar textos (apartado 3) | Sí, de la UD3 |
| **OpenCV** | Tratar imágenes (apartado 5) | No. En Python se llama `cv2` |
| **rapidocr-onnxruntime** | Leer el texto que hay en una imagen (apartado 6) | No |
| **requests** y **python-dotenv** | Hablar con un modelo y leer la configuración (apartados 4 y 8) | Sí, de la UD4 |

Todas se instalan con `pip`, sin compilar nada, y funcionan sin tarjeta gráfica. Los materiales no fijan números de versión: trabajamos con la **versión soportada actual** de cada pieza.

**Dos caminos para cada tarea.** Casi todo lo que hagas en la unidad lo harás de dos maneras, y las compararás:

| Camino | Qué es | Qué tiene de bueno | Qué tiene de malo |
|---|---|---|---|
| **Herramientas pequeñas** | Reglas que escribes tú, un clasificador que entrenas tú y un lector de texto que se ejecuta en tu equipo | Dan siempre el mismo resultado, no cuestan nada por uso y ningún dato sale de tu equipo | Solo ven lo que les has enseñado a ver |
| **Un modelo grande** | El modelo de lenguaje de la UD4, en local o en la plataforma | Entiende formas de escribir que no habías previsto | Puede inventar, no repite siempre la respuesta, y en la plataforma cuesta cuota y los datos salen de tu equipo |

**El servidor de pruebas de esta unidad.** Como en la UD4, hay un `servidor_pruebas.py` que imita la API de una plataforma. **No es un modelo.** El de esta unidad funciona de otra manera: sus respuestas están **grabadas** en el fichero `respuestas_grabadas.json`. Están escritas a propósito para la práctica, con aciertos y con **fallos**, del tipo de los que comete un modelo de verdad: un dato inventado, un JSON con texto alrededor, una clave que sobra. Tenlo presente toda la unidad:

- Cuando estos apuntes muestran una respuesta del servidor de pruebas, es **un ejemplo de respuesta**, no la respuesta de un modelo real. La tuya, contra el servidor de pruebas, será idéntica letra a letra.
- Contra tu modelo en local o contra la plataforma, **tu respuesta será distinta**, y las cifras de aciertos también. No hay ninguna cifra de un modelo real en estos apuntes: las obtienes tú.
- Por eso lo que aprendes aquí no es a reproducir una cifra, sino a **comprobar una respuesta**: que es JSON, que tiene los campos que pediste, que sus valores son posibles y que están en el texto.

**La plataforma, con cuentagotas.** El nivel gratuito de la plataforma del curso limita las peticiones por minuto y por día. Los límites vigentes están en la ficha de la plataforma, en Classroom, y en la consola de tu cuenta. En esta unidad el orden es siempre el mismo: primero el servidor de pruebas, después tu modelo en local, que no tiene cuota, y la plataforma **solo para comparar**, con pocas peticiones. Ningún ejercicio necesita más de treinta peticiones a la plataforma en una sesión.

**Los datos de la unidad.** El caso hilo es una **agrupación apícola de las Cinco Villas**: apicultores aficionados que comparten colmenares en cuatro localidades. Después de cada revisión escriben una **nota** en un cuaderno común, en texto libre. Y cada tarro de miel que envasan lleva una **etiqueta de lote** impresa. Son **datos ficticios de aula**: las localidades son reales; la agrupación, las notas, las personas, los teléfonos y las etiquetas, inventados. Las imágenes están **dibujadas por un programa**: no hay ninguna foto.

`notas.csv` tiene 120 notas. Cabecera y cinco filas *(fichero íntegro en el repositorio de recursos)*:

```
nota_id,colmenar,texto
NOT-001,Uncastillo,"Colmena 15, revisada el 04/04/2026. Pesan poco, van justas de comida. Volveré la semana que viene."
NOT-002,Sádaba,"Revisión de la colmena 18. Abejas muertas en la piquera, mala señal. Revisión rápida."
NOT-003,Sádaba,Revisión de la colmena 11 el 5/7/2026. Cosecha: 18 kg de miel de romero. La reina estaba bien.
NOT-004,Uncastillo,"colmena 27, revisada el 3/4/2026. Les he puesto 1 kg de jarabe. Miel todavía sin opercular en el alza. Todo lo demás, normal."
NOT-015,Uncastillo,"colmena 11, revisada el 14/09/2026. Cuadros operculados, me llevo 12,5 kg de miel. La reina estaba bien. Todo lo demás, normal. Avisad a Paca Longás, teléfono 600 555 014."
```

`notas_etiquetadas.csv` tiene, para cada nota, lo que una persona de la agrupación leyó en ella: el tipo de aviso (`alimento`, `cosecha`, `reina` o `sanidad`), el número de colmena, la fecha de la revisión y los kilos de miel cosechados. Cuando un dato no está en la nota, la casilla va vacía:

```
nota_id,tipo,colmena,fecha,kilos_miel
NOT-001,alimento,15,2026-04-04,
NOT-002,sanidad,18,,
NOT-003,cosecha,11,2026-07-05,18
NOT-004,alimento,27,2026-04-03,
NOT-005,alimento,8,2026-04-21,
```

En la carpeta `etiquetas/` hay doce imágenes, de `ETI-01.png` a `ETI-12.png`, y en `etiquetas_etiquetadas.csv`, lo que pone en cada una. Esta es la primera:

![Etiqueta de lote ETI-01: un recuadro con el título de la agrupación, cuatro líneas de texto (lote, envasado, peso neto y colmenar), tres casillas con el tipo de miel, una de ellas marcada, y un punto de color arriba a la derecha](figuras/ud5-fig01-etiqueta.png)

Cada etiqueta tiene un título, cuatro líneas de texto, tres casillas con el tipo de miel (una marcada con un aspa) y un **punto de color** que la agrupación usa para la cata: verde, ámbar o rojo.

Fíjate en la última nota de la muestra: lleva un nombre y un teléfono. Algunas notas los traen. Son inventados, pero **a todos los efectos de esta unidad son datos personales**, y lo que aprendiste en el apartado 5.5 de la UD4 sigue valiendo: no se envían a una plataforma.

**Puesta en marcha, paso a paso.** Se hace **una vez**, en la primera sesión, y en este orden. Cada paso termina con su comprobación: no pases al siguiente hasta que te salga. Si un paso falla, debajo tienes su **plan B**.

**Paso 1. Tu repositorio de la unidad.** Abre la tarea de la UD5 en Classroom, entra en el enlace del aula de código y acéptala, como en las unidades anteriores. Clona tu repositorio y entra en él:

```
git clone <dirección de tu repositorio>
cd <nombre de la carpeta que se ha creado>
```

*Comprobación:* `git status` responde sin error y dentro están `DECISIONES.md`, `.gitignore` y la carpeta `ud5/`, con `ae/` y `evidencias/`. La carpeta `ud5/ae/` es de la actividad evaluativa (apartado 11): no la toques hasta entonces.

**Paso 2. Los ficheros de la unidad.** Están en el repositorio de recursos del módulo (el enlace está en Classroom), en la carpeta `big-data-inteligencia-artificial/ud5/`. Descárgalo — botón **Code**, opción **Download ZIP**; o `git pull`, si ya lo tienes clonado — y copia a **tu** carpeta `ud5/` estos siete ficheros y una carpeta:

```
servidor_pruebas.py     comprobar_entorno.py     .env.example     respuestas_grabadas.json
notas.csv               notas_etiquetadas.csv    etiquetas_etiquetadas.csv
etiquetas/              (la carpeta entera, con sus doce imágenes)
```

*Comprobación:* entra en `ud5/` con `cd ud5` y lista su contenido con `ls -a`. Están los siete ficheros y la carpeta. `.env.example` empieza por punto: sin `-a` no se ve.

**Paso 3. El entorno virtual.** Desde `ud5/`, créalo y actívalo:

```
python -m venv .venv
source .venv/Scripts/activate     en Windows, Git Bash
.venv\Scripts\activate            en Windows, símbolo del sistema
source .venv/bin/activate         en Linux y macOS
```

*Comprobación:* el terminal muestra `(.venv)` al principio de la línea. Recuerda: se crea una vez y se **activa en cada terminal nuevo**.

**Paso 4. Las bibliotecas.** Con el entorno activo, tres órdenes. La primera descarga unos 200 MB: deja que termine.

```
pip install spacy scikit-learn rapidocr-onnxruntime requests python-dotenv
python -m spacy download es_core_news_sm
pip freeze > requirements.txt
```

No instalas OpenCV aparte: lo trae `rapidocr-onnxruntime`. *Comprobación:*

```
python comprobar_entorno.py --sonda
```

Tiene que terminar con `Resultado: 10 comprobaciones bien y 0 con fallo.` Cada línea que falle dice debajo qué hacer.

**Plan B del paso 4**, por orden:

1. **`pip` da un error de red o se queda parado.** Repite la misma orden: lo ya descargado no se vuelve a bajar. Si sigue, instala las bibliotecas de una en una (`pip install spacy`, después `pip install scikit-learn`, y así) para ver cuál falla.
2. **El comprobador dice que hay dos paquetes de OpenCV.** Pasa si en ese entorno ya había otro OpenCV. La línea te da las dos órdenes exactas: desinstalar los dos e instalar uno.
3. **`rapidocr-onnxruntime` no se instala o no se importa.** Apunta el mensaje de error entero y sigue con la unidad: no lo necesitas hasta el apartado 6. Los apartados 1 a 5 funcionan sin él. Enséñale el mensaje al docente en la misma sesión.
4. **El modelo de spaCy no se descarga.** Comprueba que el entorno está activo y repite la orden. Solo lo usa el apartado 2.3.
5. **En tu equipo de casa nada de esto funciona.** Crea el entorno de nuevo en una carpeta de ruta corta y sin tildes ni espacios (por ejemplo `C:\daw\ud5`) y repite los pasos 3 y 4.

**Paso 5. Tu `modelo.py`.** Copia a `ud5/` el fichero `modelo.py` de tu carpeta `ud4/`: el del apartado 6.2 de la UD4, con `preguntar()` y `ErrorModelo`. No lo cambies. *Comprobación:* `python -c "from modelo import preguntar, ErrorModelo"` no imprime nada. Si da error, es que el fichero no es el del apartado 6.2: vuelve a copiarlo de aquellos apuntes.

**Paso 6. La configuración y la carpeta de salidas.**

```
cp .env.example .env            en Git Bash, Linux y macOS
copy .env.example .env          en el símbolo del sistema de Windows
mkdir salidas
```

Tal como viene, `.env` apunta al servidor de pruebas de esta unidad, con su clave `clave-de-pruebas-ud5`, que es pública a propósito. En `salidas/` guardarás las imágenes que generen tus programas. *Comprobación:* `git status --short` no enseña `.env` ni `.venv`.

**Paso 7. Dos terminales.** En el **primero**, dentro de `ud5/`, arranca el servidor de pruebas y déjalo ahí:

```
python servidor_pruebas.py
```

```
Servidor de pruebas de la UD5 en http://127.0.0.1:8765/v1 · respuestas grabadas · Ctrl+C para parar
```

Si tienes arrancado el de la UD4, páralo antes con Ctrl+C: usan la misma dirección. En el **segundo** terminal, dentro de `ud5/` y con el entorno activo:

```
python comprobar_entorno.py
```

```
BIEN  · Python: versión 3.10 o posterior
BIEN  · Entorno virtual: activo
BIEN  · spaCy: se importa
BIEN  · Modelo en español de spaCy: se carga
BIEN  · scikit-learn: se importa
BIEN  · OpenCV: se importa
BIEN  · Un solo paquete de OpenCV: opencv-python
BIEN  · Lector de texto: se importa
BIEN  · requests: se importa
BIEN  · python-dotenv: se importa
BIEN  · notas.csv: está
BIEN  · notas_etiquetadas.csv: está
BIEN  · etiquetas_etiquetadas.csv: está
BIEN  · respuestas_grabadas.json: está
BIEN  · Carpeta etiquetas: 12 imágenes
BIEN  · modelo.py: está
BIEN  · salidas/: está
BIEN  · .env: con sus tres variables
BIEN  · Destino: responde y acepta la clave
Resultado: 19 comprobaciones bien y 0 con fallo.
```

*Comprobación:* la última línea dice `19 comprobaciones bien y 0 con fallo`.

**Cómo se trabaja a partir de aquí.**

- **Los programas de los apuntes no vienen en el repositorio.** Cada uno está entero aquí y su primera línea dice cómo se llama. Crea el fichero en `ud5/`, copia el código y ejecútalo **desde `ud5/`**: `python mirar.py`.
- **Ningún programa abre ventanas.** Cuando un programa produce una imagen, la guarda en `salidas/` y tú la abres en el editor. Así funciona igual en cualquier equipo.
- **El modelo en local** no hace falta hasta el apartado 4.4, y solo si quieres comparar. La plataforma, igual.
- **Al empezar cada sesión:** primer terminal, servidor de pruebas; segundo, activar el entorno y `python comprobar_entorno.py`.

<div style="page-break-before: always;"></div>

## Apartado 1. Texto e imagen como datos: qué herramientas hay

**Objetivo:** saber qué tiene delante un programa cuando recibe un texto o una imagen, qué familias de herramientas existen para tratarlos y con qué criterios se elige. Es el criterio **a)**.

### Apartado 1.1. Lo que ve un programa

Tú lees «Colmena 12, revisada el 14/09/2026. He sacado 14,5 kg de miel» y entiendes tres datos sin pensar. Un programa no entiende nada: tiene una **cadena de caracteres**. Y cuando tú miras una etiqueta ves letras y casillas; el programa tiene una **tabla de números**. Míralo:

```python
# mirar.py — un texto y una imagen, tal como los ve un programa
import cv2

nota = "Colmena 12, revisada el 14/09/2026. He sacado 14,5 kg de miel."
print("Tipo:", type(nota).__name__, "· caracteres:", len(nota))
print("Los diez primeros:", list(nota[:10]))
print("Partida por espacios:", nota.split())

etiqueta = cv2.imread("etiquetas/ETI-01.png")
print("Tipo:", type(etiqueta).__name__, "· forma (alto, ancho, canales):", etiqueta.shape)
print("Números que guarda:", etiqueta.size)
print("El píxel de la esquina:", etiqueta[0, 0], "· uno del borde negro:", etiqueta[11, 400])
```

```
Tipo: str · caracteres: 62
Los diez primeros: ['C', 'o', 'l', 'm', 'e', 'n', 'a', ' ', '1', '2']
Partida por espacios: ['Colmena', '12,', 'revisada', 'el', '14/09/2026.', 'He', 'sacado', '14,5', 'kg', 'de', 'miel.']
Tipo: ndarray · forma (alto, ancho, canales): (520, 900, 3)
Números que guarda: 1404000
El píxel de la esquina: [255 255 255] · uno del borde negro: [0 0 0]
```

**Lo nuevo del código.**

- `import cv2` carga OpenCV, la biblioteca de visión de la unidad. El paquete se llama `opencv-python`, pero en el código se escribe `cv2`.
- `cv2.imread(ruta)` lee un fichero de imagen y devuelve una tabla de números de NumPy, la biblioteca de tablas sobre la que trabaja pandas. Ojo: si la ruta está mal, **no da error**: devuelve `None`, y el error aparece en la línea siguiente, con un mensaje que no habla de ficheros.
- `etiqueta.shape` es la forma de la tabla y `etiqueta.size`, cuántos números guarda.
- `etiqueta[0, 0]` es el píxel de la fila 0 y la columna 0. Primero la fila, después la columna.

**La salida, leída.**

- La nota son 62 caracteres. Para el programa, la `C` y el `1` son iguales de importantes: ninguno «es» el número de colmena.
- Partirla por espacios no arregla nada: salen trozos como `'12,'` y `'14/09/2026.'`, con la coma y el punto pegados. Ese es el primer problema del texto: **los datos no vienen separados ni marcados**.
- La imagen son 520 filas por 900 columnas, y en cada casilla hay **tres** números: 520 × 900 × 3 = 1.404.000. Cada casilla es un **píxel**, un punto de la imagen. Sus tres números dicen cuánto azul, cuánto verde y cuánto rojo tiene, de 0 a 255. `[255 255 255]` es blanco, el papel; `[0 0 0]` es negro, el borde.
- En ninguno de esos 1.404.000 números pone «lote». El segundo problema, el de la imagen: **lo que tú ves no está escrito en ninguna parte**; hay que reconstruirlo.

Todo lo que hace esta unidad es resolver esos dos problemas: encontrar el dato dentro de la cadena y encontrar la forma dentro de la tabla.

### Apartado 1.2. Cuatro familias de herramientas

Para los dos problemas hay las mismas cuatro familias de herramientas. Cambian las bibliotecas; la idea es la misma.

| Familia | Cómo funciona | En texto | En imagen | Dónde la usarás |
|---|---|---|---|---|
| **1. Reglas** | Tú describes lo que buscas y el programa lo busca tal cual | Expresiones regulares; reglas de spaCy | Umbrales, contornos y colores con OpenCV | Apartados 2 y 5 |
| **2. Modelos que entrenas tú** | Le das ejemplos con su respuesta y aprende a repetirla, como en la UD3 | Clasificador de textos con scikit-learn | Clasificador de imágenes pequeñas (no lo veremos) | Apartado 3 |
| **3. Modelos pequeños ya entrenados para una tarea** | Otro lo entrenó para una sola cosa; tú lo descargas y lo ejecutas en tu equipo | El modelo en español de spaCy (UD1) | El lector de texto en imágenes | Apartado 6 |
| **4. Modelos grandes de uso general** | Otro lo entrenó para casi todo; le explicas la tarea con palabras | Un gran modelo de lenguaje (UD4) | Un modelo **con visión**: acepta imágenes además de texto | Apartados 4 y 8 |

Dos nombres que oirás. Al lector de texto en imágenes se le llama **OCR**, de *reconocimiento óptico de caracteres*. Y a un modelo que acepta texto e imagen a la vez, **multimodal**.

### Apartado 1.3. Con qué criterios se elige

Ninguna familia es «la buena». Se elige con cinco preguntas, que son las mismas que usarás en el apartado 7 para decidir con cifras:

| Pregunta | Reglas | Modelo que entrenas | Modelo pequeño ya entrenado | Modelo grande |
|---|---|---|---|---|
| ¿Qué hay que darle? | La descripción exacta de lo que buscas | Ejemplos etiquetados, decenas o cientos | Nada: se usa tal cual | Instrucciones con palabras |
| ¿Repite el resultado? | Siempre | Siempre, con semilla | Siempre | No siempre |
| ¿Salen los datos de tu equipo? | No | No | No | En local, no; en una plataforma, sí |
| ¿Qué pide a la máquina? | Casi nada | Poco | Megas | Gigas de memoria, o una cuota |
| ¿Qué pasa con lo imprevisto? | No lo ve | Acierta o falla sin avisar | Acierta o falla sin avisar | Suele entenderlo, y a veces inventa |

Un ejemplo de la fila «¿qué pide a la máquina?», con lo que tienes instalado: el modelo en español de spaCy ocupa unos 13 MB (lo viste en la UD1) y el modelo local de la UD4, 14 GB. Mil veces más.

**Ejercicios del apartado 1**

- **E1.** Copia `mirar.py` como `e1.py` y cámbialo para que mire la nota `NOT-005` de `notas.csv` (cópiala a mano en la variable) y la imagen `ETI-11.png`. Antes de ejecutar, calcula a mano cuántos números guarda una imagen de 520 × 900 con tres canales. Después ejecuta. ¿Coincide la forma de `ETI-11.png` con la de `ETI-01.png`? Ábrela en el editor y explica por qué. *Cómo comprobarlo:* el número de la línea «Números que guarda» es exactamente alto × ancho × 3 de la forma que imprime.
- **E2.** La agrupación tiene estas seis necesidades. Para cada una, di qué familia de la tabla del apartado 1.2 probarías primero y por qué, usando al menos una fila de la tabla del 1.3: (a) saber qué notas hablan de enfermedades; (b) sacar el número de lote de cada etiqueta; (c) saber si una etiqueta tiene el punto rojo; (d) resumir en una frase las notas de un mes; (e) encontrar todos los teléfonos escritos en las notas; (f) leer una nota escrita a mano en una foto. *Cómo comprobarlo:* en ninguna respuesta vale «porque es mejor»: cada una nombra qué hay que darle a la herramienta y qué pasa con los datos.

<div style="page-break-before: always;"></div>

## Apartado 2. Patrones en texto con reglas

**Objetivo:** escribir reglas que encuentran en un texto lo que describen, y saber decir qué se les escapa. Es la primera mitad del criterio **b)**, mínimo.

Un **patrón** es una forma que se repite. «Dos cifras, barra, dos cifras, barra, cuatro cifras» es el patrón de una fecha. Reconocer patrones es encontrar en los datos todo lo que tiene esa forma.

### Apartado 2.1. Preparar el texto

Antes de buscar, hay que decidir qué diferencias no importan. Para un programa, `Sádaba`, `sádaba` y `SADABA` son tres cadenas distintas. Si para tu tarea son lo mismo, las pasas a una forma única antes de comparar. A eso se le llama **normalizar**.

```python
# preparar.py — dejar el texto en una forma única antes de buscar en él
import unicodedata


def sin_tildes(texto):
    """Quita tildes y diéresis, pero respeta la eñe."""
    texto = texto.replace("ñ", "\0").replace("Ñ", "\1")
    descompuesto = unicodedata.normalize("NFD", texto)
    limpio = "".join(c for c in descompuesto if unicodedata.category(c) != "Mn")
    return limpio.replace("\0", "ñ").replace("\1", "Ñ")


def preparar(texto):
    """Minúsculas, sin tildes y con los espacios repetidos reducidos a uno."""
    return " ".join(sin_tildes(texto).lower().split())


if __name__ == "__main__":
    for frase in ["Revisión  de la COLMENA 7 en Sádaba.", "Añadí   alimento sólido; pingüino no hay."]:
        print(repr(frase), "->", repr(preparar(frase)))
    print("¿Iguales sin preparar?", "Sádaba" == "sadaba", "· ¿y preparadas?", preparar("Sádaba") == preparar("sadaba"))
```

```
'Revisión  de la COLMENA 7 en Sádaba.' -> 'revision de la colmena 7 en sadaba.'
'Añadí   alimento sólido; pingüino no hay.' -> 'añadi alimento solido; pinguino no hay.'
¿Iguales sin preparar? False · ¿y preparadas? True
```

**Lo nuevo del código.**

- `unicodedata` viene con Python. `unicodedata.normalize("NFD", texto)` **descompone** cada letra con tilde en dos caracteres: la letra y la tilde suelta. La `á` pasa a ser `a` seguida de un carácter que es solo la tilde.
- `unicodedata.category(c) != "Mn"` se queda con los caracteres que **no** son de la categoría `Mn`, que es la de esas marcas sueltas. Así las tildes desaparecen y las letras se quedan.
- El problema es que la `ñ` también se descompone, en `n` más su virgulilla, y saldría `n`. Por eso las dos primeras líneas de `sin_tildes` la **esconden** antes, cambiándola por un carácter que no aparece en ningún texto (`"\0"`), y la última línea la devuelve a su sitio.
- `" ".join(texto.split())` es un truco conocido: `split()` sin argumentos parte por cualquier cantidad de espacios, y `join` vuelve a unir con uno solo.
- `if __name__ == "__main__":` hace que lo de debajo solo se ejecute cuando lanzas este fichero, y no cuando otro programa hace `from preparar import preparar`. Lo usarás en casi todos los ficheros de la unidad, porque unos importan funciones de otros.

**El error típico** es normalizar de más. Si quitas las tildes de un texto que luego vas a **mostrar**, lo estropeas. La regla: se normaliza una **copia** para comparar o para buscar, y se guarda el original.

### Apartado 2.2. Expresiones regulares: fechas, cantidades y códigos

En el apartado 5.5 de la UD4 usaste dos expresiones regulares para encontrar correos y teléfonos. Una **expresión regular** describe una forma, letra a letra. Aquí la usas para lo contrario que allí: no para quitar un dato, sino para **quedarte con él**.

```python
# patrones.py — tres datos de una nota de colmenar, con expresiones regulares
import csv
import re

COLMENA = re.compile(r"\bcolmena\s+(\d{1,2})\b", re.IGNORECASE)
FECHA = re.compile(r"\b(\d{1,2})/(\d{1,2})/(\d{4})\b")
KILOS = re.compile(r"\b(\d+(?:,\d+)?)\s*(?:kg|kilos)\b", re.IGNORECASE)

if __name__ == "__main__":
    notas = list(csv.DictReader(open("notas.csv", encoding="utf-8")))
    for n in (2, 3, 9):
        texto = notas[n]["texto"]
        print(notas[n]["nota_id"], "|", texto)
        print("   colmena:", COLMENA.findall(texto), "· fecha:", FECHA.findall(texto), "· kilos:", KILOS.findall(texto))

    print()
    for nombre, patron in [("colmena", COLMENA), ("fecha", FECHA), ("kilos", KILOS)]:
        con = sum(1 for nota in notas if patron.search(nota["texto"]))
        print(f"Notas en las que el patrón de {nombre} encuentra algo: {con} de {len(notas)}")
```

```
NOT-003 | Revisión de la colmena 11 el 5/7/2026. Cosecha: 18 kg de miel de romero. La reina estaba bien.
   colmena: ['11'] · fecha: [('5', '7', '2026')] · kilos: ['18']
NOT-004 | colmena 27, revisada el 3/4/2026. Les he puesto 1 kg de jarabe. Miel todavía sin opercular en el alza. Todo lo demás, normal.
   colmena: ['27'] · fecha: [('3', '4', '2026')] · kilos: ['1']
NOT-010 | colmena 15, revisada el 7 de septiembre. La reina no pone desde hace días. Todo lo demás, normal.
   colmena: ['15'] · fecha: [] · kilos: []

Notas en las que el patrón de colmena encuentra algo: 109 de 120
Notas en las que el patrón de fecha encuentra algo: 72 de 120
Notas en las que el patrón de kilos encuentra algo: 40 de 120
```

**Los tres patrones, pieza a pieza.**

- `\b` es un **borde de palabra**: el sitio donde empieza o termina una palabra. Evita que el patrón de colmena case dentro de otra palabra más larga.
- `\s+` es uno o más espacios. `\d{1,2}` es una cifra o dos. Los paréntesis `( )` marcan el trozo que te interesa: de «colmena 11» te quedas con `11`. A ese trozo se le llama **grupo**.
- `re.IGNORECASE` hace que `colmena` case también con `Colmena` y `COLMENA`.
- En `FECHA` hay tres grupos, día, mes y año, separados por barras. Por eso `findall` devuelve una terna: `('5', '7', '2026')`.
- En `KILOS`, `\d+(?:,\d+)?` es un número con decimales opcionales: una o más cifras y, quizá, una coma y más cifras. El `(?: )` es un paréntesis que agrupa **sin** crear un grupo, y el `?` de después lo hace opcional. `(?:kg|kilos)` acepta cualquiera de las dos formas de escribir la unidad.
- `patron.findall(texto)` devuelve todas las apariciones; `patron.search(texto)` devuelve la primera, o `None` si no hay ninguna.

**La salida, leída.** En la primera nota los tres patrones aciertan. En la segunda, el patrón de kilos encuentra `1`… pero es **un kilo de jarabe**, no de miel. El patrón ha hecho lo que le pediste, un número seguido de «kg», y eso no es lo que querías. En la tercera nota hay una fecha, «el 7 de septiembre», y el patrón no la ve: solo conoce las fechas con barras.

Las tres últimas líneas son las importantes. De 120 notas, el patrón de colmena encuentra algo en 109, y **todas** las notas hablan de una colmena. Hay 11 que se escapan.

### Apartado 2.3. Mirar lo que falta

Cuando un patrón no encuentra algo, no avisa. La única forma de saber qué se le escapa es **mirar las notas donde no ha encontrado nada**:

```python
# lo_que_falta.py — mirar las notas en las que un patrón NO encuentra nada
import csv

from patrones import COLMENA, FECHA

notas = list(csv.DictReader(open("notas.csv", encoding="utf-8")))
sin_colmena = [n["texto"] for n in notas if not COLMENA.search(n["texto"])]
sin_fecha = [n["texto"] for n in notas if not FECHA.search(n["texto"])]
print("Sin colmena:", len(sin_colmena))
for texto in sin_colmena[:3]:
    print("  ", texto)
print("Sin fecha:", len(sin_fecha))
for texto in sin_fecha[:4]:
    print("  ", texto)
```

```
Sin colmena: 11
   El 03/09/2026 abrí la n.º 10. Sin polen ni miel en los cuadros de fuera. Con el ahumador a medias.
   col. 37. He sacado 14 kg de miel. Tienen reservas de sobra. Con el ahumador a medias.
   Revisión de la n.º 33 el 3/4/2026. Cosecha: 9 kg de buena miel de romero. Sin rastro de varroa. Revisión rápida.
Sin fecha: 48
   Revisión de la colmena 18. Abejas muertas en la piquera, mala señal. Revisión rápida.
   colmena 15, revisada el 7 de septiembre. La reina no pone desde hace días. Todo lo demás, normal.
   Colmena 20, revisada el 25 de octubre. No he visto a la reina por más que he buscado. Con el ahumador a medias.
   Colmena 20, revisada el 20 de octubre. Hay celdas reales en dos cuadros. Miel todavía sin opercular en el alza. Con el ahumador a medias.
```

Ahí están las formas que no habías previsto. Hay quien escribe `col. 37` y quien escribe `la n.º 10`. Y de las 48 notas sin fecha, unas la traen escrita con el mes en letra y otras, de verdad, no dicen cuándo fue la revisión. Distinguir «no lo he encontrado» de «no está» es justo lo que no se puede hacer sin mirar.

Este es el método de toda la unidad, y vale igual para un modelo: **escribe la regla, cuenta lo que encuentra y lee lo que deja fuera**. El E4 y el E5 te piden cerrar estos huecos.

### Apartado 2.4. Reglas sobre palabras: el `Matcher` de spaCy

Una expresión regular trabaja con letras. Hay reglas que se dicen mejor con **palabras**: «un número, una unidad de peso, la palabra *de* y la palabra *miel*». Y «un número» puede venir en cifras o en letra: `18` y `dieciocho`.

En la UD1 usaste spaCy para que su modelo te diera las entidades de un texto, y viste que se equivocaba. Aquí usas otra pieza suya, el `Matcher`: tú escribes la regla y spaCy la aplica sobre las palabras del texto, ya separadas. Cada palabra o signo separado es un **token**. No confundas estos tokens con los de la UD4: aquellos eran los trozos en que un modelo de lenguaje parte el texto para contarlo; estos son palabras y signos de puntuación.

```python
# reglas.py — reglas sobre palabras, no sobre letras: Matcher de spaCy
import csv

import spacy
from spacy.matcher import Matcher

nlp = spacy.load("es_core_news_sm")
reglas = Matcher(nlp.vocab)
UNIDADES = ["kg", "kilo", "kilos"]
reglas.add("KILOS_DE_MIEL", [[{"LIKE_NUM": True}, {"LOWER": {"IN": UNIDADES}}, {"LOWER": "de"}, {"LOWER": "miel"}]])
reglas.add("KILOS_DE_OTRA_COSA", [[{"LIKE_NUM": True}, {"LOWER": {"IN": UNIDADES}}, {"LOWER": "de"},
                                   {"LOWER": {"NOT_IN": ["miel"]}}]])

notas = list(csv.DictReader(open("notas.csv", encoding="utf-8")))
for n in (2, 3, 20):
    doc = nlp(notas[n]["texto"])
    print(notas[n]["nota_id"], "|", doc.text)
    print("   tokens:", [t.text for t in doc][:9], "…")
    for identificador, inicio, fin in reglas(doc):
        print("   regla", nlp.vocab.strings[identificador], "->", repr(doc[inicio:fin].text),
              "· ¿parece número el primero?", doc[inicio].like_num)

cuenta = {"KILOS_DE_MIEL": 0, "KILOS_DE_OTRA_COSA": 0}
for nota in notas:
    for identificador, _, _ in reglas(nlp(nota["texto"])):
        cuenta[nlp.vocab.strings[identificador]] += 1
print()
print("En las 120 notas:", cuenta)
```

```
NOT-003 | Revisión de la colmena 11 el 5/7/2026. Cosecha: 18 kg de miel de romero. La reina estaba bien.
   tokens: ['Revisión', 'de', 'la', 'colmena', '11', 'el', '5/7/2026', '.', 'Cosecha'] …
   regla KILOS_DE_MIEL -> '18 kg de miel' · ¿parece número el primero? True
NOT-004 | colmena 27, revisada el 3/4/2026. Les he puesto 1 kg de jarabe. Miel todavía sin opercular en el alza. Todo lo demás, normal.
   tokens: ['colmena', '27', ',', 'revisada', 'el', '3/4/2026', '.', 'Les', 'he'] …
   regla KILOS_DE_OTRA_COSA -> '1 kg de jarabe' · ¿parece número el primero? True
NOT-021 | Colmena 24. Cuadros operculados, me llevo diez kilos de miel. Revisión rápida.
   tokens: ['Colmena', '24', '.', 'Cuadros', 'operculados', ',', 'me', 'llevo', 'diez'] …
   regla KILOS_DE_MIEL -> 'diez kilos de miel' · ¿parece número el primero? True

En las 120 notas: {'KILOS_DE_MIEL': 27, 'KILOS_DE_OTRA_COSA': 15}
```

**Lo nuevo del código.**

- `Matcher(nlp.vocab)` crea el buscador de reglas. Necesita el vocabulario del modelo.
- Una regla es una **lista de diccionarios**, uno por token, en orden. Cada diccionario dice cómo tiene que ser ese token.
- `{"LIKE_NUM": True}`: un token que **parece un número**. spaCy lo sabe para cifras y para números escritos en letra.
- `{"LOWER": {"IN": UNIDADES}}`: un token que, en minúsculas, es uno de la lista. `{"LOWER": "de"}`: un token que en minúsculas es `de`.
- `{"LOWER": {"NOT_IN": ["miel"]}}`: un token que **no** es `miel`. La segunda regla es la primera con el final cambiado: kilos de otra cosa.
- `reglas(doc)` devuelve una lista de ternas: el identificador de la regla, el token donde empieza y el token donde acaba. `nlp.vocab.strings[identificador]` recupera el nombre que le diste. `doc[inicio:fin]` es el trozo de texto.

**La salida, leída.**

- Mira los tokens: `colmena`, `11`, `el`, `5/7/2026`. spaCy ha separado la coma y el punto, y ha dejado la fecha entera en un solo token.
- En la primera nota casa la regla de miel con `18 kg de miel`. En la segunda casa la **otra**: `1 kg de jarabe`. Ya distingues las dos cosas que la expresión regular del 2.2 mezclaba.
- En la tercera, `diez kilos de miel`: el número va en letra y la regla lo encuentra igual.
- En las 120 notas hay 27 cosechas de miel y 15 kilos de otra cosa. El patrón `KILOS` del 2.2 encontraba 40 notas con kilos: mezclaba las dos y, además, se dejaba fuera las escritas en letra.

**Cuándo cada una.** Expresión regular, cuando la forma se describe con letras y cifras: fechas, códigos, teléfonos. `Matcher`, cuando se describe con palabras: «un número y después una unidad». En la práctica se usan juntas.

**El error típico** de una regla es doble, y tiene nombre para el resto de la unidad. Una regla puede **casar de más**, como el kilo de jarabe, o **casar de menos**, como `col. 37`. Arreglar lo primero suele empeorar lo segundo, y al revés. Por eso una regla no se da por buena hasta contarla.

**Ejercicios del apartado 2**

- **E3.** Añade a `preparar.py` una función `sin_signos(texto)` que devuelva el texto preparado y, además, sin estos signos: punto, coma, punto y coma y dos puntos. Pruébala con las dos frases del programa. *Cómo comprobarlo:* la primera frase queda `'revision de la colmena 7 en sadaba'` y la segunda conserva la `ñ`.
- **E4.** Copia `patrones.py` como `e4.py` y amplía `COLMENA` para que acepte también `col. 37` y `n.º 10`. *Cómo comprobarlo:* el recuento de colmena pasa de 109 a 120 de 120.
- **E5.** En el mismo `e4.py`, añade un patrón `FECHA_LETRA` para las fechas del tipo «7 de septiembre» y otro `FECHA_GUIONES` para las del tipo `3-9-2026`. Cuenta en cuántas notas encuentra fecha **alguno** de los tres patrones. Después mira cinco de las notas que siguen sin fecha y decide si es que no la tienen. *Cómo comprobarlo:* las notas con fecha pasan de 72 a 100; las 20 restantes no dicen cuándo fue la revisión, y son las mismas 20 que tienen la fecha vacía en `notas_etiquetadas.csv`.
- **E6.** Tres notas dicen «kg de buena miel» y la regla `KILOS_DE_MIEL` no las ve. Copia `reglas.py` como `e6.py` y arréglala con un token opcional: en un diccionario de regla, `"OP": "?"` significa «este token puede estar o no». Después mira qué estaba haciendo la regla `KILOS_DE_OTRA_COSA` con esas tres notas y arréglala también. *Cómo comprobarlo:* `KILOS_DE_MIEL` pasa de 27 a 30, que son las 30 notas con kilos en `notas_etiquetadas.csv`, y `KILOS_DE_OTRA_COSA` baja de 15 a 12.

<div style="page-break-before: always;"></div>

## Apartado 3. Patrones que se aprenden: clasificar textos

**Objetivo:** entrenar un clasificador de textos con lo que ya sabes de la UD3 y leerlo con desconfianza. Es la segunda mitad del criterio **b)** en texto, y la base del **d)**.

La agrupación quiere saber de qué va cada nota: `alimento`, `cosecha`, `reina` o `sanidad`. Podrías escribir reglas: si pone «varroa», es sanidad. Pero hay decenas de formas de hablar de cada cosa, y alguien ya ha etiquetado las 120 notas. Es el caso de la UD3: **tienes ejemplos con su respuesta**. Que la máquina busque el patrón.

Falta una pieza. El árbol de la UD3 trabajaba con columnas de números, y una nota es una cadena.

### Apartado 3.1. De palabras a números

La idea más simple funciona sorprendentemente bien: **una columna por palabra**, y en cada casilla, cuántas veces aparece esa palabra en el texto.

```python
# palabras.py — de palabras a números: contar y pesar
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

frases = ["He visto varroa en la cría.",
          "La reina no pone desde hace días.",
          "He visto a la reina, pero sin marcar."]

contador = CountVectorizer()
tabla = contador.fit_transform(frases)
palabras = contador.get_feature_names_out()
print("Columnas:", len(palabras), "->", list(palabras))
for frase, fila in zip(frases, tabla.toarray()):
    print(fila, "<-", frase)

pesador = TfidfVectorizer()
pesos = pesador.fit_transform(frases).toarray()
print()
print("Pesos de la tercera frase:")
for palabra, peso in zip(pesador.get_feature_names_out(), pesos[2]):
    if peso > 0:
        print(f"   {palabra:8s} {peso:.2f}")
```

```
Columnas: 15 -> ['cría', 'desde', 'días', 'en', 'hace', 'he', 'la', 'marcar', 'no', 'pero', 'pone', 'reina', 'sin', 'varroa', 'visto']
[1 0 0 1 0 1 1 0 0 0 0 0 0 1 1] <- He visto varroa en la cría.
[0 1 1 0 1 0 1 0 1 0 1 1 0 0 0] <- La reina no pone desde hace días.
[0 0 0 0 0 1 1 1 0 1 0 1 1 0 1] <- He visto a la reina, pero sin marcar.

Pesos de la tercera frase:
   he       0.34
   la       0.26
   marcar   0.44
   pero     0.44
   reina    0.34
   sin      0.44
   visto    0.34
```

**Lo nuevo del código.**

- `CountVectorizer()` es un transformador de scikit-learn, como los que usaste para preparar columnas en la UD3. `fit_transform(frases)` hace dos cosas: aprende el **vocabulario**, que es la lista de palabras distintas, y devuelve la tabla.
- `get_feature_names_out()` da los nombres de las columnas: las palabras, en orden alfabético y en minúsculas.
- `tabla.toarray()` convierte la tabla a una forma que se puede imprimir. Por dentro se guarda comprimida, porque casi todo son ceros.
- `TfidfVectorizer()` hace lo mismo, pero en vez de contar, **pesa**.

**La salida, leída.**

- Tres frases dan 15 columnas. La primera fila tiene un 1 en `cría`, `en`, `he`, `la`, `varroa` y `visto`: son las palabras de la primera frase. La palabra `a` de la tercera frase no tiene columna: por defecto se descartan las palabras de una sola letra.
- Se ha perdido el **orden**. «La reina no pone» y «no, la reina pone» darían la misma fila. Por eso a esta técnica se le llama **bolsa de palabras**: se sabe qué palabras hay, no cómo están colocadas.
- Los pesos de la tercera frase: `marcar`, `pero` y `sin` pesan 0,44; `la` pesa 0,26. La cuenta que hay detrás se llama **TF-IDF** y su idea es esta: una palabra pesa más cuantas más veces sale en **este** texto y pesa menos cuantos más textos la contienen. `la` está en las tres frases, así que distingue poco y pesa poco. `marcar` solo está en esta, y pesa mucho. `reina` y `visto` están en dos frases de tres: se quedan en medio, con 0,34.

### Apartado 3.2. El clasificador, en un `Pipeline`

Con los textos convertidos en números, lo demás es la UD3 sin cambios: división con semilla, `Pipeline`, árbol de decisión, línea base y matriz de confusión.

```python
# clasificar.py — un clasificador de notas: palabras pesadas y el árbol de la UD3
import csv
from collections import Counter

from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics import accuracy_score, confusion_matrix
from sklearn.model_selection import train_test_split
from sklearn.pipeline import Pipeline
from sklearn.tree import DecisionTreeClassifier, export_text

textos = {n["nota_id"]: n["texto"] for n in csv.DictReader(open("notas.csv", encoding="utf-8"))}
etiquetas = list(csv.DictReader(open("notas_etiquetadas.csv", encoding="utf-8")))
X = [textos[e["nota_id"]] for e in etiquetas]
y = [e["tipo"] for e in etiquetas]

X_ent, X_pru, y_ent, y_pru = train_test_split(X, y, test_size=0.25, random_state=26, stratify=y)
modelo = Pipeline([
    ("pesos", TfidfVectorizer()),
    ("clf", DecisionTreeClassifier(max_depth=6, random_state=26)),
])
modelo.fit(X_ent, y_ent)
predicho = modelo.predict(X_pru)

mas_frecuente = Counter(y_ent).most_common(1)[0][0]
print("Notas de entrenamiento:", len(X_ent), "· de prueba:", len(X_pru))
print(f"Línea base (decir siempre «{mas_frecuente}»): {accuracy_score(y_pru, [mas_frecuente] * len(y_pru)):.3f}")
print(f"Exactitud del árbol en prueba: {accuracy_score(y_pru, predicho):.3f}")
tipos = sorted(set(y))
print("Matriz de confusión (filas: lo real; columnas: lo predicho)", tipos)
print(confusion_matrix(y_pru, predicho, labels=tipos))
print()
print(export_text(modelo["clf"], feature_names=list(modelo["pesos"].get_feature_names_out()), max_depth=3))
for texto, real, dicho in zip(X_pru, y_pru, predicho):
    if real != dicho:
        print(f"FALLO · real {real}, predicho {dicho} · {texto}")
```

```
Notas de entrenamiento: 90 · de prueba: 30
Línea base (decir siempre «sanidad»): 0.233
Exactitud del árbol en prueba: 0.833
Matriz de confusión (filas: lo real; columnas: lo predicho) ['alimento', 'cosecha', 'reina', 'sanidad']
[[5 1 1 0]
 [2 6 0 0]
 [1 0 7 0]
 [0 0 0 7]]
```

**Lo nuevo del código.** Solo hay una línea nueva de verdad:

- `("pesos", TfidfVectorizer())` es el primer paso del `Pipeline`. Hace con los textos lo que el `ColumnTransformer` hacía con las columnas en la UD3: prepararlos para el árbol. Y va **dentro** del `Pipeline` por la misma razón que allí: para que el vocabulario se aprenda solo con las notas de entrenamiento. Si lo calcularas antes de dividir, el modelo habría visto las palabras de las notas de prueba. Es la fuga de datos del apartado 7 de la UD3.
- Lo demás lo conoces: `train_test_split` con `stratify=y` y la semilla 26, `DecisionTreeClassifier`, `accuracy_score` y `confusion_matrix`. La línea base es decir siempre el tipo más frecuente en el entrenamiento.
- `modelo["clf"]` y `modelo["pesos"]` recuperan cada paso del `Pipeline` por su nombre. `export_text` es el del apartado 4.1 de la UD3; aquí los nombres de las columnas son las palabras.

**La salida, leída.** La línea base acierta 0,233: hay cuatro tipos casi igual de frecuentes, así que decir siempre el mismo acierta uno de cada cuatro. El árbol acierta 0,833: 25 notas de 30. En la matriz, la diagonal suma 5 + 6 + 7 + 7 = 25. Fuera de ella hay cinco fallos: dos cosechas que ha llamado `alimento`, un alimento que ha llamado `cosecha`, otro que ha llamado `reina` y una reina que ha llamado `alimento`. `sanidad` la acierta entera.

### Apartado 3.3. ¿Acierta? Mirar dentro y mirar los fallos

0,833 parece una buena cifra. Antes de creértela, haz las dos cosas que no se pueden hacer con un modelo grande: **mirar cómo decide** y **leer lo que falla**.

```
|--- de <= 0.21
|   |--- reina <= 0.07
|   |   |--- varroa <= 0.10
|   |   |   |--- abejas <= 0.13
|   |   |   |   |--- truncated branch of depth 3
|   |   |   |--- abejas >  0.13
|   |   |   |   |--- class: sanidad
|   |   |--- varroa >  0.10
|   |   |   |--- rastro <= 0.17
|   |   |   |   |--- class: sanidad
|   |   |   |--- rastro >  0.17
|   |   |   |   |--- class: alimento
|   |--- reina >  0.07
|   |   |--- bien <= 0.10
|   |   |   |--- class: reina
|   |   |--- bien >  0.10
|   |   |   |--- lo <= 0.08
|   |   |   |   |--- truncated branch of depth 3
|   |   |   |--- lo >  0.08
|   |   |   |   |--- class: cosecha
|--- de >  0.21
|   |--- miel <= 0.06
|   |   |--- sólido <= 0.17
|   |   |   |--- class: reina
|   |   |--- sólido >  0.17
|   |   |   |--- class: alimento
```

Lee el árbol como en la UD3: cada línea es una pregunta sobre el peso de una palabra. La primera pregunta, la que más separa, es sobre la palabra **`de`**. No sobre `miel` ni sobre `varroa`: sobre `de`. Tiene su lógica, porque las notas de cosecha dicen «kg **de** miel **de** romero» y repiten esa palabra, pero es una lógica **casual**. El árbol no sabe apicultura: ha encontrado que en estas 90 notas la palabra `de` separa bien, y la usa. Más abajo pregunta por `bien`, por `lo` y por `rastro`.

Ahora los fallos, que el programa imprime al final:

```
|   |   |--- class: cosecha

FALLO · real cosecha, predicho alimento · Abrí la colmena 25. Cuadros operculados, me llevo 20 kg de miel. Todo lo demás, normal.
FALLO · real reina, predicho alimento · Colmena 10, revisada el 08/07/2026. Hay celdas reales en dos cuadros. Sin rastro de varroa. Tarde tranquila.
FALLO · real alimento, predicho reina · Revisión de la colmena 5 el 11/05/2026. Les he puesto 3 kg de jarabe. La reina estaba bien. Con el ahumador a medias.
```

Léelos uno a uno, porque explican el modelo mejor que la cifra:

- El segundo es una nota de `reina` que dice además «Sin rastro de varroa». El árbol ve `varroa` y `rastro` y se pierde. Para una bolsa de palabras, «mucha varroa» y «sin rastro de varroa» se parecen: **no entiende la negación**, porque no sabe el orden.
- El tercero es de `alimento` y añade «La reina estaba bien». La palabra `reina` pesa y arrastra la predicción.
- El último dice «Sin polen ni miel»: la palabra `miel` lo lleva a `cosecha`.

**Las tres lecciones**, que valen para cualquier clasificador de textos:

1. Un clasificador de bolsa de palabras reconoce **vocabulario**, no significado. Funciona cuando cada clase tiene sus palabras, y falla cuando una nota menciona de pasada el vocabulario de otra.
2. Una palabra puede pesar **por casualidad**. Si el modelo decide por `de` o por `lo`, con otras notas escritas de otra forma dejará de acertar. Mirar el árbol es la manera de verlo.
3. La cifra sale de 30 notas. Cada nota es más de tres puntos de exactitud. Como en el apartado 5.3 de la UD3, una sola división es una tirada de dados.

**Cómo se comprueba.** Con las tres preguntas de siempre: ¿supera a la línea base?, ¿en qué clases falla, según la matriz?, ¿tienen sentido las palabras por las que decide?

### Apartado 3.4. Reglas o ejemplos

| | Reglas (apartado 2) | Clasificador (apartado 3) |
|---|---|---|
| Qué necesitas | Saber describir lo que buscas | Ejemplos etiquetados |
| Sirve para | Datos con **forma**: fechas, cantidades, códigos | Decidir **de qué va** un texto |
| Cuando falla | Sabes por qué: lees la regla | Hay que mirar el árbol y los fallos |
| Si cambia la forma de escribir | Hay que tocar la regla | Hay que etiquetar ejemplos nuevos y reentrenar |

En la UD4 clasificaste textos de una tercera manera: pidiéndoselo a un modelo de lenguaje, sin ejemplos. Las tres se miden igual, contra etiquetas puestas por una persona, y eso es lo que permite compararlas.

**Ejercicios del apartado 3**

- **E7.** Añade a `palabras.py` una cuarta frase: «No he visto varroa en la reina.» Antes de ejecutar, di cuántas columnas habrá. Después compara su fila con la de la primera frase. ¿Qué te dice eso sobre la bolsa de palabras? *Cómo comprobarlo:* siguen siendo 15 columnas, porque todas sus palabras ya estaban en el vocabulario.
- **E8.** Copia `clasificar.py` como `e8.py` y entrena el árbol con `max_depth` 2, 4, 6 y 10, con un bucle. Imprime la exactitud en entrenamiento y en prueba de cada uno. ¿Hay sobreajuste? *Cómo comprobarlo:* con profundidad 2 la exactitud en prueba es 0,567; con 4, 0,767; con 6, la de los apuntes, 0,833; con 10, la de entrenamiento llega a 1,000 y la de prueba se queda en 0,833.
- **E9.** En `e8.py`, con profundidad 6, dale al `TfidfVectorizer` una lista de palabras que no quieres que cuenten: `stop_words=["de", "la", "el", "en", "lo", "los", "las", "que", "he", "hay", "a", "y"]`. Vuelve a medir y mira la primera pregunta del árbol. ¿Ha mejorado la cifra? ¿Te fías más del modelo? Son dos preguntas distintas: contesta a las dos. *Cómo comprobarlo:* la primera pregunta deja de ser sobre `de` y pasa a ser sobre `reina`; la exactitud en prueba sale 0,800, algo menor que antes.

<div style="page-break-before: always;"></div>

## Apartado 4. Del texto al registro

**Objetivo:** convertir una nota en texto libre en un **registro** que una aplicación pueda guardar, por dos caminos, y medir los dos con la misma vara. Es el criterio **c)**, mínimo, en texto, y el método del **d)**.

### Apartado 4.1. Qué es un registro y por qué se valida

Encontrar «18 kg» en una nota es reconocer un patrón. **Obtener información** es un paso más: dejar el dato con su nombre, su tipo y su forma, listo para una tabla. Eso es un **registro**: un diccionario con campos fijos.

De la nota «Colmena 11, revisada el 5/7/2026. Cosecha: 18 kg de miel de romero» queremos esto:

```python
{"colmena": 11, "fecha": "2026-07-05", "kilos_miel": 18.0}
```

Tres decisiones están tomadas ahí, y hay que tomarlas siempre antes de programar:

- **Qué campos.** Tres, y siempre los tres. Si un dato no está en la nota, el campo vale `None`. Nunca se quita el campo y nunca se rellena con un valor inventado.
- **Qué tipo.** La colmena es un entero, no el texto `"11"`. Los kilos son un número con decimales, no `"18 kg"`.
- **Qué forma.** La fecha, siempre `AAAA-MM-DD`, la escriba como la escriba el apicultor. Pasar todas las maneras de escribir un dato a una sola es otra vez **normalizar**.

Y una cuarta, que es la que protege tu base de datos: un registro **se valida** antes de usarlo. Validar es comprobar que el registro es **posible**: que la colmena existe, que la fecha es un día del calendario, que los kilos caben en una colmena. Lo hiciste en el apartado 6.3 de la UD4 con `leer_ficha`; aquí la idea es la misma con más campos.

### Apartado 4.2. Con reglas: del patrón al diccionario

```python
# registro.py — de una nota en texto libre a un registro comprobado, con reglas
import datetime
import re

COLMENA = re.compile(r"\b(?:colmena|col\.)\s*(\d{1,2})\b", re.IGNORECASE)
FECHA_NUMEROS = re.compile(r"\b(\d{1,2})/(\d{1,2})/(\d{4})\b")
MESES = ["enero", "febrero", "marzo", "abril", "mayo", "junio", "julio", "agosto",
         "septiembre", "octubre", "noviembre", "diciembre"]
FECHA_LETRA = re.compile(r"\b(\d{1,2}) de (" + "|".join(MESES) + r")\b", re.IGNORECASE)
NUMEROS = {"ocho": 8, "nueve": 9, "diez": 10, "once": 11, "doce": 12, "catorce": 14,
           "quince": 15, "dieciocho": 18, "veinte": 20}
KILOS_MIEL = re.compile(r"\b(\d+(?:,\d+)?|" + "|".join(NUMEROS) + r")\s*(?:kg|kilos)\s+de\s+miel\b", re.IGNORECASE)
CAMPOS = ["colmena", "fecha", "kilos_miel"]
ANIO_DEL_CUADERNO = 2026


def extraer(texto):
    """Devuelve el registro de una nota. El campo que no se encuentra vale None."""
    registro = {campo: None for campo in CAMPOS}
    hallado = COLMENA.search(texto)
    if hallado:
        registro["colmena"] = int(hallado.group(1))
    hallado = FECHA_NUMEROS.search(texto)
    if hallado:
        dia, mes, anio = (int(x) for x in hallado.groups())
        registro["fecha"] = f"{anio:04d}-{mes:02d}-{dia:02d}"
    else:
        hallado = FECHA_LETRA.search(texto)
        if hallado:
            mes = MESES.index(hallado.group(2).lower()) + 1
            registro["fecha"] = f"{ANIO_DEL_CUADERNO:04d}-{mes:02d}-{int(hallado.group(1)):02d}"
    hallado = KILOS_MIEL.search(texto)
    if hallado:
        cifra = hallado.group(1).lower()
        registro["kilos_miel"] = float(NUMEROS[cifra]) if cifra in NUMEROS else float(cifra.replace(",", "."))
    return registro


def validar(registro):
    """Devuelve la lista de problemas de un registro. Lista vacía = registro válido."""
    problemas = []
    if not isinstance(registro, dict) or set(registro) != set(CAMPOS):
        return ["no tiene exactamente los campos " + ", ".join(CAMPOS)]
    colmena, fecha, kilos = registro["colmena"], registro["fecha"], registro["kilos_miel"]
    if colmena is not None and not (type(colmena) is int and 1 <= colmena <= 40):
        problemas.append(f"colmena fuera de 1-40: {colmena!r}")
    if fecha is not None:
        try:
            datetime.date.fromisoformat(fecha)
        except (TypeError, ValueError):
            problemas.append(f"fecha que no existe o mal escrita: {fecha!r}")
    if kilos is not None and not (type(kilos) in (int, float) and 0 < kilos <= 60):
        problemas.append(f"kilos de miel fuera de 0-60: {kilos!r}")
    return problemas


if __name__ == "__main__":
    for nota in ["Colmena 11, revisada el 5/7/2026. Cosecha: 18 kg de miel de romero.",
                 "Revisión de la colmena 24. Cuadros operculados, me llevo diez kilos de miel.",
                 "El 03/09/2026 abrí la n.º 10. Les he puesto 2 kg de jarabe.",
                 "Colmena 52, revisada el 31/06/2026. He sacado 140 kg de miel."]:
        r = extraer(nota)
        print(nota)
        print("   ", r, "· problemas:", validar(r))
```

```
Colmena 11, revisada el 5/7/2026. Cosecha: 18 kg de miel de romero.
    {'colmena': 11, 'fecha': '2026-07-05', 'kilos_miel': 18.0} · problemas: []
Revisión de la colmena 24. Cuadros operculados, me llevo diez kilos de miel.
    {'colmena': 24, 'fecha': None, 'kilos_miel': 10.0} · problemas: []
El 03/09/2026 abrí la n.º 10. Les he puesto 2 kg de jarabe.
    {'colmena': None, 'fecha': '2026-09-03', 'kilos_miel': None} · problemas: []
Colmena 52, revisada el 31/06/2026. He sacado 140 kg de miel.
    {'colmena': 52, 'fecha': '2026-06-31', 'kilos_miel': 140.0} · problemas: ['colmena fuera de 1-40: 52', "fecha que no existe o mal escrita: '2026-06-31'", 'kilos de miel fuera de 0-60: 140.0']
```

**Lo nuevo del código.**

- `COLMENA` ya acepta `col.`: es el patrón del 2.2 con el hueco más frecuente cerrado. `FECHA_LETRA` y `KILOS_MIEL` se construyen **pegando listas**: `"|".join(MESES)` da `enero|febrero|…`, que dentro de un paréntesis significa «cualquiera de estos».
- `KILOS_MIEL` exige que detrás de la unidad venga «de miel». Es la lección del jarabe, hecha regla.
- `hallado.group(1)` es el primer grupo del patrón; `hallado.groups()`, todos.
- `f"{anio:04d}-{mes:02d}-{dia:02d}"` escribe la fecha normalizada: `:02d` es «entero con dos cifras, rellenando con ceros». Así `5/7/2026` queda `2026-07-05`.
- Cuando la fecha viene con el mes en letra no trae año. La regla pone `ANIO_DEL_CUADERNO`. Es una **suposición**, está escrita con nombre propio en una constante y habrá que cambiarla el año que viene. Una suposición escondida dentro de una función es un error esperando su día.
- `NUMEROS[cifra]` convierte «diez» en 10. `cifra.replace(",", ".")` cambia la coma decimal por el punto que entiende `float`.
- En `validar`, `type(colmena) is int` comprueba el tipo exacto. `datetime.date.fromisoformat(fecha)` intenta construir la fecha: si no existe, lanza `ValueError`, y lo recogemos como un problema.
- `validar` **devuelve una lista de problemas** en vez de lanzar un error. Una lista vacía es un registro válido. Así el programa que la llama decide qué hacer.

**La salida, leída.** Las dos primeras notas dan su registro, y la segunda deja `fecha` en `None` porque la nota no la dice. La tercera es una nota con `n.º 10`: la colmena queda en `None` y, fíjate, **no hay ningún problema de validación**. `None` es un valor permitido. La cuarta es una nota imposible, escrita para probar el validador: colmena 52, 31 de junio y 140 kilos. Las reglas extraen los tres datos sin rechistar; es `validar` quien los rechaza.

De ahí salen dos ideas que no hay que mezclar: **extraer** es encontrar lo que pone; **validar** es comprobar que lo que pone puede ser verdad. Y ninguna de las dos dice si el registro es **correcto**: para eso hay que medir.

### Apartado 4.3. Medir un registro campo a campo

En la UD3 medías una clasificación: acierta o no. Un registro tiene varios campos y puede estar bien en dos y mal en uno. Se mide **campo a campo**, comparando con lo que una persona leyó en la misma nota, y cada fallo se nombra:

| Clase de error | Qué ha pasado | Ejemplo |
|---|---|---|
| **falta** | El dato estaba y no se ha obtenido | La colmena de `n.º 10` |
| **sobra** | No había dato y se ha puesto uno | Una fecha en una nota que no la dice |
| **distinto** | Había dato y se ha obtenido otro | Colmena 24 donde ponía 14 |

No son igual de graves. Un `None` donde había un dato es un hueco que alguien puede rellenar. Un dato que **sobra** o que es **distinto** es peor: parece bueno y es falso.

```python
# aciertos.py — comparar registros obtenidos con registros puestos por una persona, campo a campo
import csv

from registro import CAMPOS


def cargar_etiquetas(ruta="notas_etiquetadas.csv"):
    """Devuelve {nota_id: registro correcto}, con los tipos de registro.py."""
    correctos = {}
    for fila in csv.DictReader(open(ruta, encoding="utf-8")):
        correctos[fila["nota_id"]] = {"colmena": int(fila["colmena"]),
                                      "fecha": fila["fecha"] or None,
                                      "kilos_miel": float(fila["kilos_miel"]) if fila["kilos_miel"] else None}
    return correctos


def clase_de_error(obtenido, correcto):
    """Nombra lo que ha pasado con un campo: bien, falta, sobra o distinto."""
    if obtenido == correcto:
        return "bien"
    if obtenido is None:
        return "falta"
    if correcto is None:
        return "sobra"
    return "distinto"


def medir(obtenidos, correctos):
    """Imprime aciertos por campo y registros enteros, y devuelve la lista de errores."""
    errores, enteros = [], 0
    for campo in CAMPOS:
        clases = [clase_de_error(obtenidos[i].get(campo), correctos[i][campo]) for i in obtenidos]
        detalle = ", ".join(f"{c} {clases.count(c)}" for c in ("falta", "sobra", "distinto") if clases.count(c))
        print(f"   {campo:11s} {clases.count('bien'):3d} de {len(clases)}" + (f"   ({detalle})" if detalle else ""))
        errores += [(i, campo, c) for i, c in zip(obtenidos, clases) if c != "bien"]
    for i in obtenidos:
        enteros += all(obtenidos[i].get(campo) == correctos[i][campo] for campo in CAMPOS)
    print(f"   registro entero {enteros:3d} de {len(obtenidos)}")
    return errores
```

```python
# medir_reglas.py — ¿cuánto aciertan las reglas? Las 120 notas contra sus etiquetas
import csv

from aciertos import cargar_etiquetas, medir
from registro import extraer, validar

notas = {n["nota_id"]: n["texto"] for n in csv.DictReader(open("notas.csv", encoding="utf-8"))}
correctos = cargar_etiquetas()
obtenidos = {i: extraer(texto) for i, texto in notas.items()}
print("Registros no válidos:", sum(1 for r in obtenidos.values() if validar(r)))
print("Reglas, 120 notas:")
errores = medir(obtenidos, correctos)
for i, campo, clase in errores[:3]:
    print(f"{i} · {campo}: {clase} · obtenido {obtenidos[i][campo]!r}, correcto {correctos[i][campo]!r}")
    print("   ", notas[i])
```

```
Registros no válidos: 0
Reglas, 120 notas:
   colmena     112 de 120   (falta 8)
   fecha       112 de 120   (falta 8)
   kilos_miel  117 de 120   (falta 3)
   registro entero 102 de 120
NOT-006 · colmena: falta · obtenido None, correcto 10
    El 03/09/2026 abrí la n.º 10. Sin polen ni miel en los cuadros de fuera. Con el ahumador a medias.
NOT-034 · colmena: falta · obtenido None, correcto 33
    Revisión de la n.º 33 el 3/4/2026. Cosecha: 9 kg de buena miel de romero. Sin rastro de varroa. Revisión rápida.
NOT-051 · colmena: falta · obtenido None, correcto 15
    Revisión de la n.º 15 el 3/4/2026. Alza llena, he retirado 14 kg de miel. Revisión rápida.
```

**Lo nuevo del código.** `aciertos.py` no tiene nada que no conozcas; lo que importa es su forma. `cargar_etiquetas` lee el CSV y deja cada registro con los **mismos tipos** que produce `extraer`: si uno diera `"11"` y el otro `11`, todas las comparaciones fallarían sin que nada estuviera mal. `medir` recibe dos diccionarios con la misma clave, la nota, e imprime una línea por campo.

**La salida, leída.**

- Ningún registro es inválido. Y aun así 18 de 120 no son correctos. **Válido no es correcto.**
- `colmena`, 112 de 120: faltan 8, las de `n.º`. `fecha`, 112: faltan 8, las escritas con guiones. `kilos_miel`, 117: faltan 3, las de «buena miel».
- Todos los errores son de la clase **falta**. No hay ni un `sobra` ni un `distinto`. Es la firma de las reglas: cuando no reconocen algo, **callan**. No inventan.
- El registro entero, con sus tres campos bien, sale en 102 notas de 120. Es siempre la cifra más baja, porque basta un campo mal.

### Apartado 4.4. Con un modelo de lenguaje

Ahora el otro camino. En vez de describir cada forma de escribir, le explicas la tarea a un modelo con palabras y él se encarga de las variantes. Usas tu `preguntar()` de la UD4 tal cual. Lo nuevo es lo que haces con la respuesta.

**Recuerda qué tienes delante.** Con el `.env` de la puesta en marcha hablas con el **servidor de pruebas**, que devuelve respuestas grabadas. Lo que ves aquí son **ejemplos de respuesta**, no respuestas de un modelo real.

```python
# registro_modelo.py — el mismo registro, pedido a un modelo de lenguaje y comprobado
import json
import re

from modelo import ErrorModelo, preguntar          # tu modelo.py de la UD4, sin cambios
from registro import CAMPOS, MESES, validar

INSTRUCCIONES = ("Eres un extractor de datos de notas de un cuaderno de colmenar. "
           "Del texto que recibas, extrae: colmena (número entero), fecha de la revisión "
           "(formato AAAA-MM-DD; si el texto no dice el año, es 2026) y kilos_miel (kilos de miel "
           "cosechados, número). Si un dato no está en el texto, pon null. No añadas nada que no esté "
           "en el texto. Responde solo con un objeto JSON con las claves colmena, fecha y kilos_miel.")


def leer_registro(respuesta):
    """Convierte el texto del modelo en un registro válido, o lanza ErrorModelo."""
    try:
        registro = json.loads(respuesta)
    except json.JSONDecodeError:
        raise ErrorModelo("respuesta_no_valida", "La respuesta no es JSON")
    problemas = validar(registro)
    if problemas:
        raise ErrorModelo("respuesta_no_valida", "; ".join(problemas))
    return registro


def no_esta_en_el_texto(registro, texto):
    """Devuelve los campos cuyo valor no aparece en la nota: lo que el modelo ha puesto de su cosecha."""
    sospechosos = []
    numeros = [float(n.replace(",", ".")) for n in re.findall(r"\d+(?:,\d+)?", texto)]
    if registro["colmena"] is not None and registro["colmena"] not in numeros:
        sospechosos.append("colmena")
    if registro["kilos_miel"] is not None and registro["kilos_miel"] not in numeros:
        sospechosos.append("kilos_miel")
    if registro["fecha"] is not None:
        _, mes, dia = (int(x) for x in registro["fecha"].split("-"))
        mes_escrito = mes in numeros or MESES[mes - 1] in texto.lower()
        if dia not in numeros or not mes_escrito:
            sospechosos.append("fecha")
    return sospechosos


def extraer_con_modelo(texto):
    """Pregunta al modelo y devuelve (registro, campos sospechosos)."""
    registro = leer_registro(preguntar(INSTRUCCIONES, texto)["texto"])
    return registro, no_esta_en_el_texto(registro, texto)


if __name__ == "__main__":
    import csv
    import os
    notas = list(csv.DictReader(open("notas.csv", encoding="utf-8")))
    print("Modelo:", os.getenv("MODELO"))
    for n in (4, 19, 109):
        print(notas[n]["nota_id"], "|", notas[n]["texto"])
        try:
            registro, sospechosos = extraer_con_modelo(notas[n]["texto"])
            print("   ", registro, "· no está en el texto:", sospechosos)
        except ErrorModelo as error:
            print("    FALLO:", error.tipo, "·", error)
```

```
Modelo: pruebas-grande
NOT-005 | El 21/4/2026 abrí la colmena 8. Apenas les quedan reservas. Con el ahumador a medias.
    {'colmena': 8, 'fecha': '2026-04-21', 'kilos_miel': None} · no está en el texto: []
NOT-020 | Colmena 32, revisada el 19/04/2026. He repuesto 3 kg de alimento sólido. Sin rastro de varroa. Con el ahumador a medias.
    {'colmena': 32, 'fecha': '2026-04-19', 'kilos_miel': 3.0} · no está en el texto: []
NOT-110 | n.º 2, revisada el 18 de septiembre. Cuadros operculados, me llevo dieciocho kilos de miel.
    {'colmena': 2, 'fecha': '2026-09-18', 'kilos_miel': 18.0} · no está en el texto: []
```

**Lo nuevo del código.**

- `INSTRUCCIONES` son las instrucciones. Compáralas con las de la UD4: allí pedías elegir una categoría de una lista; aquí pides **encontrar** datos y dices qué hacer si no están (`null`, que es el `None` de JSON). La frase «No añadas nada que no esté en el texto» ayuda, pero **no es una garantía**: es una petición.
- `leer_registro` hace lo que `leer_ficha` en la UD4, y reutiliza el `validar` del 4.2. El mismo validador sirve para los dos caminos: al registro le da igual quién lo haya producido.
- `no_esta_en_el_texto` es la pieza nueva de la unidad. Comprueba, campo a campo, que el valor del registro **aparece en la nota**: saca todos los números del texto y mira si el de la colmena y el de los kilos están entre ellos; para la fecha, mira que estén el día y el mes, en cifra o en letra. No lanza error: devuelve la lista de campos **sospechosos**.

**Los dos ejemplos de respuesta, leídos.** Con el modelo `pruebas-grande` las tres respuestas son JSON válido y ningún valor es sospechoso. Mira la segunda nota con calma: dice «He repuesto 3 kg de alimento sólido» y la respuesta trae `'kilos_miel': 3.0`. **Está mal**: no son kilos de miel. Y ninguna de tus comprobaciones lo ha visto. Es JSON, es válido (3 kilos es posible) y el 3 está en el texto.

Ahora cambia en `.env` la línea del modelo a `MODELO=pruebas-mini` y ejecuta otra vez:

```
Modelo: pruebas-mini
NOT-005 | El 21/4/2026 abrí la colmena 8. Apenas les quedan reservas. Con el ahumador a medias.
    {'colmena': 8, 'fecha': '2026-04-21', 'kilos_miel': None} · no está en el texto: []
NOT-020 | Colmena 32, revisada el 19/04/2026. He repuesto 3 kg de alimento sólido. Sin rastro de varroa. Con el ahumador a medias.
    FALLO: respuesta_no_valida · La respuesta no es JSON
NOT-110 | n.º 2, revisada el 18 de septiembre. Cuadros operculados, me llevo dieciocho kilos de miel.
    {'colmena': 2, 'fecha': '2026-09-18', 'kilos_miel': 18.0} · no está en el texto: []
```

La segunda respuesta ya no pasa: no es JSON. En el fichero de respuestas grabadas verás por qué: empieza con una frase amable, «Claro, aquí tienes el resultado:», y el JSON va detrás. Es uno de los fallos más frecuentes de un modelo, y `json.loads` no perdona.

**Lo que cada comprobación ve y lo que no.** Guárdate esta tabla:

| Comprobación | Qué detecta | Qué no detecta |
|---|---|---|
| ¿Es JSON? | Texto alrededor, comillas rotas, respuesta cortada | Todo lo demás |
| `validar` | Campos que faltan o sobran, tipos equivocados, valores imposibles | Un valor posible pero falso |
| `no_esta_en_el_texto` | Un valor **inventado**: no aparece en la nota | Un valor que sí aparece, puesto en el campo equivocado |
| Medir contra etiquetas | Todo lo anterior y, además, el dato confundido | Nada… pero solo en las notas que alguien ha etiquetado |

Las tres primeras se pueden hacer con **cada** respuesta, en producción, sin que nadie haya etiquetado nada. La cuarta solo se puede hacer sobre una muestra. Por eso se necesitan todas.

Ahora las 24 notas, con los dos caminos y la misma vara:

```python
# medir_modelo.py — reglas y modelo, sobre las mismas 24 notas y con la misma vara
import csv
import os

from aciertos import cargar_etiquetas, medir
from modelo import ErrorModelo
from registro import CAMPOS, extraer
from registro_modelo import extraer_con_modelo

notas = list(csv.DictReader(open("notas.csv", encoding="utf-8")))[4::5]     # una de cada cinco: 24 notas
correctos = cargar_etiquetas()
print("Destino:", os.getenv("URL_BASE"), "· modelo:", os.getenv("MODELO"))

con_modelo, rechazadas, avisos = {}, 0, 0
for nota in notas:
    try:
        registro, sospechosos = extraer_con_modelo(nota["texto"])
    except ErrorModelo as error:
        rechazadas += 1
        registro, sospechosos = {campo: None for campo in CAMPOS}, []
        print(f"   {nota['nota_id']} rechazada: {error}")
    if sospechosos:
        avisos += 1
        print(f"   {nota['nota_id']} aviso, no está en el texto: {sospechosos} -> {registro}")
    con_modelo[nota["nota_id"]] = registro

print(f"Respuestas rechazadas por el validador: {rechazadas} · con aviso: {avisos}")
print("Modelo, 24 notas:")
medir(con_modelo, correctos)
print("Reglas, las mismas 24 notas:")
medir({n["nota_id"]: extraer(n["texto"]) for n in notas}, correctos)
```

Con `MODELO=pruebas-grande`:

```
Destino: http://127.0.0.1:8765/v1 · modelo: pruebas-grande
Respuestas rechazadas por el validador: 0 · con aviso: 0
Modelo, 24 notas:
   colmena      24 de 24
   fecha        24 de 24
   kilos_miel   23 de 24   (sobra 1)
   registro entero  23 de 24
Reglas, las mismas 24 notas:
   colmena      21 de 24   (falta 3)
   fecha        21 de 24   (falta 3)
   kilos_miel   23 de 24   (falta 1)
   registro entero  17 de 24
```

Y con `MODELO=pruebas-mini`:

```
Destino: http://127.0.0.1:8765/v1 · modelo: pruebas-mini
   NOT-020 rechazada: La respuesta no es JSON
   NOT-025 aviso, no está en el texto: ['fecha'] -> {'colmena': 34, 'fecha': '2026-09-01', 'kilos_miel': None}
   NOT-040 rechazada: kilos de miel fuera de 0-60: 'no consta'
   NOT-060 aviso, no está en el texto: ['colmena'] -> {'colmena': 24, 'fecha': '2026-07-19', 'kilos_miel': None}
   NOT-080 rechazada: no tiene exactamente los campos colmena, fecha, kilos_miel
   NOT-100 aviso, no está en el texto: ['fecha'] -> {'colmena': 8, 'fecha': '2026-09-01', 'kilos_miel': 1.0}
Respuestas rechazadas por el validador: 3 · con aviso: 3
Modelo, 24 notas:
   colmena      20 de 24   (falta 3, distinto 1)
   fecha        19 de 24   (falta 3, sobra 2)
   kilos_miel   20 de 24   (sobra 4)
   registro entero  15 de 24
Reglas, las mismas 24 notas:
   colmena      21 de 24   (falta 3)
   fecha        21 de 24   (falta 3)
   kilos_miel   23 de 24   (falta 1)
   registro entero  17 de 24
```

**Lo nuevo del código.** `[4::5]` toma una nota de cada cinco empezando por la quinta: son las 24 que tienen respuesta grabada. Cuando una respuesta se rechaza, el programa apunta un registro vacío, con los tres campos a `None`: una respuesta que no se puede usar cuenta como «no he obtenido nada».

**Los ejemplos, leídos.** No te quedes con las cifras: son las de un doble de pruebas. Quédate con la **forma** de los errores, que es la que encontrarás en un modelo de verdad.

- En el ejemplo grande solo hay un error, y es de la clase `sobra`: los 3 kilos de alimento. Ni el validador ni la comprobación de presencia lo han avisado. Solo lo ve la medición.
- En el ejemplo pequeño hay de todo. Tres respuestas rechazadas: una no es JSON, otra trae `'no consta'` donde iba un número y otra tiene una clave de más. Y tres avisos: en dos, la nota no decía la fecha y la respuesta trae `2026-09-01`, **una fecha inventada**; en el otro, una colmena 24 que no está en la nota.
- Fíjate en la última línea de avisos: trae a la vez una fecha inventada y `'kilos_miel': 1.0`, que es un kilo de alimento sólido. El aviso solo nombra la fecha.
- Compara las dos columnas de errores. Las reglas: solo `falta`. El modelo: `falta`, `sobra` y `distinto`. Es la diferencia de fondo entre los dos caminos: **las reglas callan; el modelo, a veces, rellena**.

**Con un modelo de verdad.** Cuando esto te funcione contra el servidor de pruebas, pon en `.env` los valores de tu modelo en local de la UD4 y vuelve a ejecutar `medir_modelo.py`. No cambies ni una línea de código. Tardará: son 24 peticiones a un modelo que razona. Cuánto, **mídelo tú**: pon `time.perf_counter()` antes y después del bucle, como en el apartado 8.2 de la UD4. Tus cifras no serán las de estos ejemplos, y pueden cambiar de una ejecución a otra. Con la plataforma, una sola pasada: son 24 peticiones de tu cuota del día.

**El error típico** es fiarse de que «el modelo ha contestado con JSON» y guardar la respuesta. Y la tentación contraria es igual de mala: arreglar a mano la respuesta que no pasa («le quito la frase de delante y ya»). Si empiezas a remendar respuestas, dejas de saber qué estás guardando. Una respuesta que no pasa las comprobaciones **no se usa**: se apunta el fallo y se sigue.

### Apartado 4.5. Lo que no se envía

Algunas notas llevan un nombre y un teléfono. Antes de enviar una nota a la plataforma, se limpia, como en el apartado 5.5 de la UD4: tu función `limpiar()` de entonces sirve aquí sin cambios. Con el modelo en local no hace falta, porque el texto no sale de tu equipo. Es uno de los criterios del apartado 7: **dónde van los datos** también decide qué técnica eliges.

**Ejercicios del apartado 4**

- **E10.** Sin ejecutar nada, di qué lista de problemas devuelve `validar` para estos tres registros. Después compruébalo. (a) `{"colmena": 0, "fecha": "2026-02-30", "kilos_miel": 12.0}`; (b) `{"colmena": 7, "fecha": "2026-05-03"}`; (c) `{"colmena": "7", "fecha": None, "kilos_miel": None}`. *Cómo comprobarlo:* (a) da dos problemas; (b) y (c), uno cada uno, y el de (c) es por el tipo, no por el número.
- **E11.** Copia `registro.py` como `e11.py` y cierra los tres huecos que ha encontrado `medir_reglas.py`: `n.º`, las fechas con guiones y «buena miel». Vuelve a medir las 120 notas. *Cómo comprobarlo:* los tres campos y el registro entero salen 120 de 120. Después contesta: ¿quiere decir eso que tus reglas ya no fallarán con las notas del año que viene?
- **E12.** Abre `respuestas_grabadas.json` y busca las tres respuestas que `medir_modelo.py` rechaza con `pruebas-mini`. Para cada una, di cuál de las comprobaciones de la tabla del 4.4 la detiene y si se te ocurre una forma de pedirle al modelo que no lo haga. Si tienes el modelo en local, haz una pasada de `medir_modelo.py` contra él y apunta en una tabla cuántas respuestas se rechazan, cuántas llevan aviso y los aciertos por campo. *Cómo comprobarlo:* las tres causas son distintas: texto antes del JSON, un texto donde iba un número y una clave que sobra.
- **E13.** `no_esta_en_el_texto` también se equivoca. Llámala con el registro `{"colmena": 7, "fecha": None, "kilos_miel": 12.0}` y la nota «Colmena 7. Me llevo doce kilos de miel.» ¿Qué devuelve y por qué? ¿Es grave ese fallo? Compáralo con el de los 3 kilos de alimento. *Cómo comprobarlo:* devuelve `['kilos_miel']`: un aviso falso. Un aviso de más cuesta una mirada; un dato falso que no avisa, no lo ve nadie.

<div style="page-break-before: always;"></div>

## Apartado 5. La imagen como datos: patrones con OpenCV

**Objetivo:** tratar una imagen como la tabla de números que es, encontrar en ella formas y colores con reglas, y saber cuándo esas reglas dejan de valer. Es el criterio **b)**, mínimo, en imágenes.

### Apartado 5.1. Color, gris y umbral

En el apartado 1 viste que la etiqueta es una tabla de 520 × 900 con tres números por píxel. El primer paso de casi cualquier trabajo con imágenes es **simplificarla**: de tres números a uno, y de 256 valores a dos.

```python
# imagen.py — una imagen es una tabla de números: mirarla, pasarla a gris y separar tinta de papel
import cv2

etiqueta = cv2.imread("etiquetas/ETI-01.png")
if etiqueta is None:
    raise SystemExit("No encuentro etiquetas/ETI-01.png: ¿estás en la carpeta ud5?")
print("Forma en color:", etiqueta.shape)
print("Centro del punto de color (fila 130, columna 800), en orden azul-verde-rojo:", etiqueta[130, 800])

gris = cv2.cvtColor(etiqueta, cv2.COLOR_BGR2GRAY)
print("Forma en gris:", gris.shape, "· ese mismo píxel:", gris[130, 800])

_, tinta = cv2.threshold(gris, 128, 255, cv2.THRESH_BINARY_INV)
print("Valores distintos tras el umbral:", sorted(set(tinta.flatten().tolist())))
print(f"Parte de la etiqueta que es tinta: {(tinta > 0).mean():.3f}")
cv2.imwrite("salidas/eti01_tinta.png", tinta)
print("Guardada salidas/eti01_tinta.png: ábrela en el editor")
```

```
Forma en color: (520, 900, 3)
Centro del punto de color (fila 130, columna 800), en orden azul-verde-rojo: [ 20 160 230]
Forma en gris: (520, 900) · ese mismo píxel: 165
Valores distintos tras el umbral: [0, 255]
Parte de la etiqueta que es tinta: 0.061
Guardada salidas/eti01_tinta.png: ábrela en el editor
```

**Lo nuevo del código.**

- El `if etiqueta is None` es la defensa contra el error del apartado 1: `imread` no avisa si no encuentra el fichero.
- `etiqueta[130, 800]` es el centro del punto de color. Sus tres números son `[20 160 230]`: poco azul, bastante verde y mucho rojo, que juntos dan ámbar. Ojo con el orden: OpenCV guarda **azul, verde, rojo**, al revés de como se suele decir.
- `cv2.cvtColor(etiqueta, cv2.COLOR_BGR2GRAY)` pasa la imagen a **gris**: un solo número por píxel, de 0 (negro) a 255 (blanco). La forma pasa de `(520, 900, 3)` a `(520, 900)`.
- `cv2.threshold(gris, 128, 255, cv2.THRESH_BINARY_INV)` aplica un **umbral**: decide, píxel a píxel, si es tinta o papel. Con `128` como corte y la opción `INV`, todo lo más oscuro que 128 pasa a valer 255 y todo lo demás, 0. Devuelve dos cosas; la primera no nos interesa y por eso se recoge en `_`.
- `(tinta > 0).mean()` es la parte de los píxeles que son tinta. `tinta > 0` da una tabla de verdaderos y falsos, y su media es la proporción de verdaderos.
- `cv2.imwrite(ruta, tabla)` guarda una tabla como imagen.

**La salida, leída.** Tras el umbral solo quedan dos valores, 0 y 255. La tinta es el 6,1 % de la etiqueta. Abre `salidas/eti01_tinta.png`:

![La etiqueta ETI-01 después del umbral: fondo negro y, en blanco, el recuadro, las letras, las casillas y el aspa. El punto de color no aparece](figuras/ud5-fig02-tinta.png)

Ahora lo oscuro es blanco y el papel es negro: es lo que hace la opción `INV`, y se hace así porque las funciones que vienen después buscan **manchas blancas sobre fondo negro**. Fíjate en lo que ha desaparecido: **el punto de color**. En gris valía 165, más claro que el corte, y el umbral lo ha tratado como papel. Un umbral tira información; hay que saber cuál.

### Apartado 5.2. Contornos y cajas: localizar las casillas

Queremos saber qué tipo de miel está marcado. Tú ves tres cuadrados y un aspa. El programa tiene una tabla de ceros y 255. Entre una cosa y otra está el **contorno**: el borde de cada mancha blanca.

```python
# casillas.py — localizar las tres casillas de una etiqueta y decidir cuál está marcada
import cv2

MIELES = ["milflores", "romero", "tomillo"]          # de izquierda a derecha en la etiqueta


def casillas(ruta):
    """Devuelve [(x, y, ancho, alto, tinta)] de las casillas, de izquierda a derecha."""
    gris = cv2.cvtColor(cv2.imread(ruta), cv2.COLOR_BGR2GRAY)
    _, tinta = cv2.threshold(gris, 128, 255, cv2.THRESH_BINARY_INV)
    contornos, _ = cv2.findContours(tinta, cv2.RETR_LIST, cv2.CHAIN_APPROX_SIMPLE)
    halladas = []
    for contorno in contornos:
        x, y, ancho, alto = cv2.boundingRect(contorno)
        if 36 <= ancho <= 48 and 36 <= alto <= 48 and not any(abs(x - h[0]) < 10 for h in halladas):
            dentro = tinta[y + 6:y + alto - 6, x + 6:x + ancho - 6]
            halladas.append((x, y, ancho, alto, round(float((dentro > 0).mean()), 3)))
    return sorted(halladas)


def miel_marcada(ruta):
    """Devuelve el tipo de miel marcado, o None si no hay exactamente tres casillas y una marcada."""
    halladas = casillas(ruta)
    marcadas = [i for i, c in enumerate(halladas) if c[4] > 0.15]
    if len(halladas) != 3 or len(marcadas) != 1:
        return None
    return MIELES[marcadas[0]]


if __name__ == "__main__":
    print("ETI-01:", casillas("etiquetas/ETI-01.png"), "->", miel_marcada("etiquetas/ETI-01.png"))
    imagen = cv2.imread("etiquetas/ETI-01.png")
    for x, y, ancho, alto, tinta in casillas("etiquetas/ETI-01.png"):
        cv2.rectangle(imagen, (x - 4, y - 4), (x + ancho + 4, y + alto + 4), (0, 0, 255) if tinta > 0.15 else (255, 0, 0), 3)
    cv2.imwrite("salidas/eti01_casillas.png", imagen)
    for n in range(1, 13):
        ruta = f"etiquetas/ETI-{n:02d}.png"
        print(f"ETI-{n:02d}: casillas {len(casillas(ruta))} -> {miel_marcada(ruta)}")
```

```
ETI-01: [(42, 382, 37, 37, 0.0), (322, 382, 37, 37, 0.36), (602, 382, 37, 37, 0.0)] -> romero
ETI-01: casillas 3 -> romero
ETI-02: casillas 3 -> milflores
ETI-03: casillas 3 -> tomillo
ETI-04: casillas 3 -> milflores
ETI-05: casillas 3 -> tomillo
ETI-06: casillas 3 -> milflores
ETI-07: casillas 3 -> tomillo
ETI-08: casillas 3 -> romero
ETI-09: casillas 3 -> milflores
ETI-10: casillas 3 -> milflores
ETI-11: casillas 3 -> tomillo
ETI-12: casillas 3 -> tomillo
```

**Lo nuevo del código.**

- `cv2.findContours(tinta, cv2.RETR_LIST, cv2.CHAIN_APPROX_SIMPLE)` devuelve la lista de contornos de la imagen: uno por cada mancha y por cada hueco. Cada letra es un contorno; cada casilla, dos, el de fuera y el de dentro. Las dos opciones dicen «dámelos todos en una lista» y «guárdalos de forma compacta».
- `cv2.boundingRect(contorno)` da la **caja** que encierra un contorno: la esquina `x, y`, el ancho y el alto. Recuerda que `x` es la columna y `y`, la fila.
- La regla de la casilla es su tamaño: «una caja de entre 36 y 48 píxeles de ancho y de alto». Las casillas miden 40. Es una regla como las del apartado 2: describe una forma.
- `not any(abs(x - h[0]) < 10 for h in halladas)` evita apuntar dos veces la misma casilla, por su contorno de fuera y por el de dentro.
- `tinta[y + 6:y + alto - 6, x + 6:x + ancho - 6]` recorta el **interior** de la casilla, dejando fuera seis píxeles de borde. La proporción de tinta ahí dentro dice si está marcada.
- `miel_marcada` devuelve `None` si no encuentra **exactamente** tres casillas y una marcada. Ante la duda, no contesta. Es la misma decisión que tomaste con los registros.
- `cv2.rectangle(imagen, esquina, esquina_opuesta, color, grosor)` dibuja una caja sobre la imagen. El color va en azul-verde-rojo: `(0, 0, 255)` es rojo.

**La salida, leída.** En `ETI-01` hay tres casillas, en las columnas 42, 322 y 602. Las tres miden 37 × 37, no 40: el contorno hallado es el de **dentro** del trazo. La tinta de dentro es 0,0 · 0,36 · 0,0: la segunda tiene el aspa. De izquierda a derecha son milflores, romero y tomillo, así que la miel es **romero**. Abre `salidas/eti01_casillas.png`: la marcada está en rojo y las otras, en azul.

![La etiqueta ETI-01 con las tres casillas señaladas: la segunda, en rojo, y las otras dos, en azul](figuras/ud5-fig03-casillas.png)

**Dibujar lo que has encontrado es la forma de comprobarlo.** Una lista de coordenadas no te dice si has acertado; una caja pintada encima, sí. Las doce etiquetas dan tres casillas y un tipo de miel.

### Apartado 5.3. Color: máscaras

El umbral borró el punto de color. Para encontrarlo hay que volver a la imagen en color y preguntar por **el color**. En azul, verde y rojo es difícil: un mismo color con más o menos luz cambia los tres números. Por eso se usa otra manera de escribir un color, con tres números distintos: **tono** (qué color es, en una rueda), **saturación** (cuánto color hay, de gris a color vivo) y **brillo**. Sus siglas en inglés son HSV. Con ella, «ámbar» es un tramo del tono, haya más o menos luz.

```python
# color.py — reconocer el color del punto de la etiqueta con máscaras
import cv2

RANGOS = {  # tono, saturación y brillo: (mínimos), (máximos). El tono de OpenCV va de 0 a 179
    "rojo": ((0, 120, 80), (8, 255, 255)),
    "ambar": ((15, 120, 80), (30, 255, 255)),
    "verde": ((45, 80, 60), (85, 255, 255)),
}


def color_del_punto(ruta):
    """Devuelve (color, píxeles) del color con más píxeles, o (None, 0) si ninguno llega a 1.000."""
    hsv = cv2.cvtColor(cv2.imread(ruta), cv2.COLOR_BGR2HSV)
    cuenta = {nombre: int((cv2.inRange(hsv, minimo, maximo) > 0).sum()) for nombre, (minimo, maximo) in RANGOS.items()}
    nombre = max(cuenta, key=cuenta.get)
    return (nombre, cuenta[nombre]) if cuenta[nombre] >= 1000 else (None, 0)


if __name__ == "__main__":
    hsv = cv2.cvtColor(cv2.imread("etiquetas/ETI-01.png"), cv2.COLOR_BGR2HSV)
    print("Centro del punto de ETI-01 en tono-saturación-brillo:", hsv[130, 800])
    for n in range(1, 13):
        print(f"ETI-{n:02d}:", color_del_punto(f"etiquetas/ETI-{n:02d}.png"))
```

```
Centro del punto de ETI-01 en tono-saturación-brillo: [ 20 233 230]
ETI-01: ('ambar', 5145)
ETI-02: ('verde', 5145)
ETI-03: ('verde', 5145)
ETI-04: ('ambar', 5145)
ETI-05: ('rojo', 5145)
ETI-06: ('rojo', 5145)
ETI-07: ('ambar', 5145)
ETI-08: ('ambar', 5145)
ETI-09: ('rojo', 5145)
ETI-10: ('ambar', 5145)
ETI-11: ('rojo', 5146)
ETI-12: ('verde', 5145)
```

**Lo nuevo del código.**

- `cv2.COLOR_BGR2HSV` convierte la imagen a tono, saturación y brillo. En OpenCV el tono va de 0 a 179, no de 0 a 360.
- `cv2.inRange(hsv, minimo, maximo)` construye una **máscara**: una tabla con 255 donde el píxel está entre el mínimo y el máximo en sus tres números, y 0 donde no. Es un umbral, pero de color.
- `RANGOS` son las tres reglas: rojo, tono de 0 a 8; ámbar, de 15 a 30; verde, de 45 a 85. Además piden saturación y brillo mínimos, para no confundir un color con un gris.
- La función cuenta los píxeles de cada máscara y se queda con el color que más tiene, **si llega a 1.000**. Si ninguno llega, devuelve `None`.

**La salida, leída.** El centro del punto de `ETI-01` tiene tono 20, dentro del tramo del ámbar. Cada punto ocupa unos 5.145 píxeles. Lo puedes comprobar con una cuenta: es un círculo de 80 píxeles de diámetro, y π × 40² da 5.027, más el borde.

Medido contra `etiquetas_etiquetadas.csv`:

```python
# medir_imagen.py — casillas y color, contra las etiquetas puestas a mano
import csv

from casillas import miel_marcada
from color import color_del_punto

filas = list(csv.DictReader(open("etiquetas_etiquetadas.csv", encoding="utf-8")))
bien_miel = bien_punto = 0
for fila in filas:
    ruta = "etiquetas/" + fila["fichero"]
    miel, punto = miel_marcada(ruta), color_del_punto(ruta)[0]
    bien_miel += miel == fila["tipo_miel"]
    bien_punto += punto == fila["punto"]
    if miel != fila["tipo_miel"] or punto != fila["punto"]:
        print(f"{fila['fichero']}: miel {miel!r} (correcto {fila['tipo_miel']!r}) · punto {punto!r} (correcto {fila['punto']!r})")
print(f"Tipo de miel: {bien_miel} de {len(filas)} · color del punto: {bien_punto} de {len(filas)}")
```

```
Tipo de miel: 12 de 12 · color del punto: 12 de 12
```

Doce de doce en las dos cosas. Antes de celebrarlo, pregúntate por qué: porque las doce imágenes salen del **mismo programa**, con el mismo tamaño, la misma luz y las casillas en el mismo sitio. Eso no pasa con imágenes de verdad.

### Apartado 5.4. Lo que cambia con el tamaño, el giro y la luz

Para ver cuánto aguantan las reglas, se les da la misma etiqueta **estropeada a propósito**:

```python
# variar.py — la misma etiqueta, más pequeña, girada y con poca luz: ¿siguen valiendo las reglas?
import cv2

from casillas import casillas, miel_marcada
from color import color_del_punto

original = cv2.imread("etiquetas/ETI-01.png")
alto, ancho = original.shape[:2]
giro = cv2.getRotationMatrix2D((ancho / 2, alto / 2), 20, 1.0)
variantes = {
    "original": original,
    "a mitad de tamaño": cv2.resize(original, (ancho // 2, alto // 2)),
    "girada 20 grados": cv2.warpAffine(original, giro, (ancho, alto), borderValue=(255, 255, 255)),
    "con poca luz": (original * 0.4).astype("uint8"),
}
for nombre, imagen in variantes.items():
    ruta = "salidas/variante.png"
    cv2.imwrite(ruta, imagen)
    print(f"{nombre:18s} casillas halladas: {len(casillas(ruta))} · miel: {miel_marcada(ruta)} · punto: {color_del_punto(ruta)}")
```

```
original           casillas halladas: 3 · miel: romero · punto: ('ambar', 5145)
a mitad de tamaño  casillas halladas: 0 · miel: None · punto: ('ambar', 1269)
girada 20 grados   casillas halladas: 2 · miel: None · punto: ('ambar', 4014)
con poca luz       casillas halladas: 0 · miel: None · punto: ('ambar', 5145)
```

**Lo nuevo del código.** `cv2.resize(imagen, (ancho, alto))` cambia el tamaño, y ojo, que aquí va primero el ancho. `cv2.getRotationMatrix2D(centro, grados, escala)` prepara un giro y `cv2.warpAffine` lo aplica; `borderValue` es el color con que rellena las esquinas. `(original * 0.4).astype("uint8")` multiplica todos los números por 0,4, que es oscurecer la imagen, y los deja otra vez como enteros de 0 a 255.

**La salida, leída.**

- **A mitad de tamaño**: cero casillas. Ahora miden 20 píxeles y la regla busca cajas de 36 a 48. El color sí lo encuentra, pero con 1.269 píxeles en vez de 5.145: un poco más pequeña, y no habría llegado a los 1.000.
- **Girada 20 grados**: dos casillas de tres. La caja de un cuadrado girado es más grande que el cuadrado, y una se ha salido del tamaño.
- **Con poca luz**: cero casillas. Al oscurecer, el papel ha quedado por debajo de 128 y el umbral lo ha tomado **todo** por tinta. El color aguanta: es lo que se gana trabajando con el tono.

En los tres casos la función ha devuelto `None`. No ha acertado, pero **tampoco ha dicho una miel equivocada**. Ese es el valor de la condición «exactamente tres casillas y una marcada»: convierte un fallo silencioso en un «no lo sé».

**La lección del apartado.** Una regla de visión lleva dentro **números que dependen de cómo se hizo la foto**: 128, 36, 48, 1.000. Funcionan mientras las imágenes se parezcan a las que miraste al escribirlos. Por eso, en visión, la primera pregunta de aplicabilidad es siempre: ¿cómo van a llegar las imágenes?

**Ejercicios del apartado 5**

- **E14.** Copia `imagen.py` como `e14.py` y mira `ETI-05.png`: los tres números del centro del punto, su valor en gris y la parte de la etiqueta que es tinta. ¿De qué color es el punto? ¿Por qué esta vez el punto **sí** aparece en la imagen del umbral? *Cómo comprobarlo:* el píxel es `[40 40 200]`, en gris vale 88 y la tinta sube a 0,073.
- **E15.** La etiqueta `ETI-12.png` está impresa con poca tinta. Mira cuánto vale en gris uno de sus trazos (fila 11, columna 400) y compáralo con el de `ETI-01`. Después aplica el umbral con corte 128 y con corte 100 y mira la parte de tinta en cada caso. ¿Qué habría pasado con las casillas si el corte del programa fuera 100? *Cómo comprobarlo:* el trazo vale 120 (en `ETI-01`, 0); con corte 128 la tinta es 0,065 y con corte 100, 0,000.
- **E16.** Cuenta con `Counter` cuántas etiquetas hay de cada color de punto y compáralo con el CSV. Después añade a `RANGOS` un color `azul`, con tono de 100 a 130, y comprueba que ninguna etiqueta lo tiene. *Cómo comprobarlo:* cinco de ámbar, cuatro rojas y tres verdes, igual que en el CSV; píxeles azules, cero en las doce.
- **E17.** Añade a `variar.py` dos variantes más suaves: al 75 % de tamaño y girada 5 grados. ¿Cuál aguantan las reglas? Con lo que sabes del código, explica por qué una sí y la otra no. *Cómo comprobarlo:* girada 5 grados encuentra las tres casillas y dice `romero`; al 75 %, ninguna.

<div style="page-break-before: always;"></div>

## Apartado 6. De la imagen al registro: leer el texto de una imagen

**Objetivo:** sacar de una etiqueta los mismos datos que sacarías de un texto, con un lector de texto que se ejecuta en tu equipo, y conocer sus fallos. Es el criterio **c)**, mínimo, en imágenes.

### Apartado 6.1. Qué hace un lector de texto

Con contornos encuentras casillas. Las letras son otra cosa: reconocer una «a» en todas sus formas no se escribe con una regla de tamaño. Es trabajo para un modelo entrenado, de la tercera familia del apartado 1: pequeño, hecho para una sola tarea, y que se ejecuta en tu equipo. Es el **OCR**.

Un lector de texto hace dos cosas seguidas: **localiza** dónde hay líneas de texto en la imagen y **lee** cada una. Y da un tercer dato: su **confianza** en lo leído, de 0 a 1.

```python
# leer.py — leer el texto de una imagen: cada línea con su confianza
import sys

from rapidocr_onnxruntime import RapidOCR

lector = RapidOCR()                      # carga los modelos: se hace una vez


def lineas(ruta):
    """Devuelve [(texto, confianza)] de arriba abajo. Lista vacía si no lee nada."""
    resultado, _ = lector(ruta)
    return [(texto, round(float(confianza), 2)) for _, texto, confianza in (resultado or [])]


if __name__ == "__main__":
    ruta = sys.argv[1] if len(sys.argv) > 1 else "etiquetas/ETI-01.png"
    for texto, confianza in lineas(ruta):
        print(f"{confianza:.2f}  {texto}")
```

```
0.89  AGRUPACION APiCOLA - ETIQUETA DE LOTE
0.85  Lote: MIL-2026-0741
0.87  Envasado: 15/06/2026
0.85  Peso neto: 1000 g
0.90  Colmenar: Luna
0.88  milflores
0.78  romero
0.87  tomillo
```

**Lo nuevo del código.**

- `RapidOCR()` carga los modelos del lector. Tarda un momento y por eso se hace **una vez**, fuera de la función, como aprendiste con `spacy.load` en la UD1.
- `lector(ruta)` devuelve dos cosas; nos quedamos con la primera, que es una lista con un elemento por línea leída. Cada elemento trae tres datos: la caja donde está la línea, el texto y la confianza. Si no lee nada devuelve `None`, y por eso está el `or []`.
- `sys.argv[1]` es lo que escribas detrás del nombre del programa: `python leer.py etiquetas/ETI-05.png` lee otra etiqueta.

**La salida, leída.** Ocho líneas, de arriba abajo, cada una con su confianza. El lote, la fecha y el peso están bien. Ahora mira la primera con atención: la etiqueta dice «AGRUPACIÓN APÍCOLA · ETIQUETA DE LOTE» y el lector ha leído **`AGRUPACION APiCOLA - ETIQUETA DE LOTE`**. Sin tildes, con una `i` minúscula donde había una `Í` y con un guion donde había un punto. Y lo dice con una confianza de 0,89.

No es un fallo de tu instalación. El modelo de lectura que esta biblioteca trae por defecto **pierde la eñe y casi todas las tildes**: no está hecho pensando en el español. En nuestras pruebas, de las letras con tilde solo conservó la `é`; `á`, `í`, `ó`, `ú` y `ñ` salieron sin ella. Es un sesgo de origen, como los del apartado 7 de la UD3: un modelo sirve para lo que se parece a aquello con lo que se entrenó. Tiene una consecuencia práctica que verás en el 6.3.

**Puede no salirte letra a letra igual.** Según tu versión de Python, `pip` instala una versión u otra del lector. La de estos apuntes separa las palabras. La otra da confianzas más altas y a veces junta lo que va detrás de los dos puntos: `Lote:MlL-2026-0741`. Las dos pierden las tildes y las dos confunden letras, pero **no siempre en las mismas etiquetas**.

### Apartado 6.2. De las líneas leídas al registro

Una vez que la imagen es texto, **ya sabes qué hacer con el texto**: las reglas del apartado 2 y el registro del apartado 4. Y el tipo de miel lo pone la función de casillas del apartado 5.

```python
# registro_imagen.py — de la etiqueta al registro: leer, buscar con reglas, validar y medir
import csv
import datetime
import re

from casillas import miel_marcada
from leer import lineas

LOTE = re.compile(r"\bMIL-\d{4}-\d{4}\b")
ENVASADO = re.compile(r"\b(\d{2})/(\d{2})/(\d{4})\b")
PESO = re.compile(r"\b(\d{3,4})\s*g\b")
CAMPOS = ["lote", "envasado", "peso_g", "tipo_miel"]


def registro_de_etiqueta(ruta):
    """Devuelve (registro, confianza más baja de las líneas leídas)."""
    leidas = lineas(ruta)
    texto = " ".join(t for t, _ in leidas)
    registro = {campo: None for campo in CAMPOS}
    if LOTE.search(texto):
        registro["lote"] = LOTE.search(texto).group(0)
    if ENVASADO.search(texto):
        dia, mes, anio = ENVASADO.search(texto).groups()
        registro["envasado"] = f"{anio}-{mes}-{dia}"
    if PESO.search(texto):
        registro["peso_g"] = int(PESO.search(texto).group(1))
    registro["tipo_miel"] = miel_marcada(ruta)
    return registro, min((c for _, c in leidas), default=0.0)


def validar_etiqueta(registro):
    """Lista de problemas del registro de una etiqueta. Vacía = válido."""
    problemas = [f"falta {campo}" for campo in CAMPOS if registro[campo] is None]
    if registro["peso_g"] is not None and registro["peso_g"] not in (250, 500, 1000):
        problemas.append(f"peso que la agrupación no envasa: {registro['peso_g']}")
    if registro["envasado"] is not None:
        try:
            datetime.date.fromisoformat(registro["envasado"])
        except ValueError:
            problemas.append(f"fecha que no existe: {registro['envasado']}")
    return problemas


if __name__ == "__main__":
    filas = list(csv.DictReader(open("etiquetas_etiquetadas.csv", encoding="utf-8")))
    aciertos = {campo: 0 for campo in CAMPOS}
    enteros = 0
    for fila in filas:
        registro, confianza = registro_de_etiqueta("etiquetas/" + fila["fichero"])
        correcto = {"lote": fila["lote"], "envasado": fila["envasado"], "peso_g": int(fila["peso_g"]), "tipo_miel": fila["tipo_miel"]}
        for campo in CAMPOS:
            aciertos[campo] += registro[campo] == correcto[campo]
        enteros += registro == correcto
        problemas = validar_etiqueta(registro)
        if registro != correcto or problemas:
            print(f"{fila['fichero']} · confianza mínima {confianza:.2f} · problemas: {problemas}")
            print("    obtenido:", registro)
    for campo in CAMPOS:
        print(f"   {campo:10s} {aciertos[campo]:2d} de {len(filas)}")
    print(f"   registro entero {enteros} de {len(filas)}")
```

```
ETI-02.png · confianza mínima 0.83 · problemas: ['falta lote']
    obtenido: {'lote': None, 'envasado': '2026-09-09', 'peso_g': 500, 'tipo_miel': 'milflores'}
ETI-05.png · confianza mínima 0.83 · problemas: ['falta lote']
    obtenido: {'lote': None, 'envasado': '2026-07-25', 'peso_g': 500, 'tipo_miel': 'tomillo'}
ETI-07.png · confianza mínima 0.83 · problemas: ['falta lote']
    obtenido: {'lote': None, 'envasado': '2026-07-18', 'peso_g': 500, 'tipo_miel': 'tomillo'}
ETI-11.png · confianza mínima 0.77 · problemas: ['falta lote']
    obtenido: {'lote': None, 'envasado': '2026-07-01', 'peso_g': 1000, 'tipo_miel': 'tomillo'}
   lote        8 de 12
   envasado   12 de 12
   peso_g     12 de 12
   tipo_miel  12 de 12
   registro entero 8 de 12
```

**Lo nuevo del código.** Casi nada, y esa es la idea. Tres expresiones regulares, una por dato. `MIL-\d{4}-\d{4}` es la forma de un lote. `validar_etiqueta` usa lo que se sabe del negocio: la agrupación solo envasa tarros de 250, 500 y 1.000 gramos, así que un peso de 800 es un error de lectura aunque sea un número. `min((c for _, c in leidas), default=0.0)` es la confianza más baja de las líneas de la etiqueta.

**La salida, leída.** La fecha, el peso y el tipo de miel salen en las doce. El **lote falla en cuatro**: no se ha encontrado. Para saber por qué, lee tú esas etiquetas con `python leer.py etiquetas/ETI-02.png`. Verás que la línea dice `Lote: MlL-2026-0962`: una **ele minúscula** donde hay una `I` mayúscula. En `ETI-11` hay algo más: `L0te`, con un cero en vez de la `o`.

Es el fallo más típico de un lector de texto: **confunde caracteres que se parecen**. `I`, `l` y `1`; `O` y `0`; `S` y `5`. Y fíjate en lo que ha pasado después: la regla del lote es estricta, no ha casado con `MlL` y el campo ha quedado en `None`. La regla ha hecho de **validador**: ha preferido no dar el dato a darlo mal. El validador lo dice con todas las letras: `falta lote`.

**Si tu lector es el otro,** la tabla no te saldrá igual: el lote falla en cinco etiquetas, y no son todas las mismas: alguna que aquí falla se lee bien, y alguna que aquí se lee, falla. Y se pierden dos pesos, porque pone una letra `o` donde hay un cero: `5o0 g`. El método no cambia: mira qué ha leído tu equipo y ajusta tus reglas a eso.

**¿Avisa la confianza?** Las cuatro etiquetas que fallan tienen una confianza mínima de 0,83, 0,83, 0,83 y 0,77. Y `ETI-01`, que sale perfecta, tiene una línea con 0,78. La confianza de este lector **no separa** las lecturas buenas de las malas. El E20 te pide comprobarlo con las doce.

### Apartado 6.3. Tildes, eñes y cómo se compara lo leído

El colmenar también está en la etiqueta. Compara lo leído con la lista de colmenares:

```python
# colmenar.py — lo que el lector hace con las tildes y la eñe
import csv

from leer import lineas
from preparar import preparar

COLMENARES = ["Biota", "Luna", "Sádaba", "Uncastillo"]
for n in (1, 2, 3, 4, 5, 6):
    leidas = lineas(f"etiquetas/ETI-{n:02d}.png")
    linea = next((t for t, _ in leidas if t.lower().startswith("colmenar")), "")
    leido = linea.split(":", 1)[-1].strip()
    igual = leido in COLMENARES
    preparado = [c for c in COLMENARES if preparar(c) == preparar(leido)]
    print(f"ETI-{n:02d}: cabecera {leidas[0][0]!r} · colmenar leído {leido!r} · ¿está tal cual? {igual} · preparado: {preparado}")
```

```
ETI-01: cabecera 'AGRUPACION APiCOLA - ETIQUETA DE LOTE' · colmenar leído 'Luna' · ¿está tal cual? True · preparado: ['Luna']
ETI-02: cabecera 'AGRUPACION APiCOLA - ETIQUETA DE LOTE' · colmenar leído 'Sadaba' · ¿está tal cual? False · preparado: ['Sádaba']
ETI-03: cabecera 'AGRUPACION APiCOLA - ETIQUETA DE LOTE' · colmenar leído 'Biota' · ¿está tal cual? True · preparado: ['Biota']
ETI-04: cabecera 'AGRUPACION APiCOLA - ETIQUETA DE LOTE' · colmenar leído 'Luna' · ¿está tal cual? True · preparado: ['Luna']
ETI-05: cabecera 'AGRUPACION APiCOLA - ETIQUETA DE LOTE' · colmenar leído 'Sadaba' · ¿está tal cual? False · preparado: ['Sádaba']
ETI-06: cabecera 'AGRUPACION APiCOLA - ETIQUETA DE LOTE' · colmenar leído 'Uncastillo' · ¿está tal cual? True · preparado: ['Uncastillo']
```

**Lo nuevo del código.** `next((… for … if …), "")` devuelve el primer elemento que cumple la condición, o la cadena vacía si no hay ninguno. `linea.split(":", 1)[-1].strip()` se queda con lo que hay detrás de los dos puntos.

**La salida, leída.** `Luna`, `Biota` y `Uncastillo` se leen tal cual. `Sádaba` se lee **`Sadaba`**, sin tilde, y la comparación directa dice que ese colmenar no existe. Con las dos cadenas **preparadas** con la función del apartado 2.1, coinciden.

Tres consecuencias, que son las reglas de trabajo con este lector:

1. **Los datos que mejor lee son los que no tienen letras con tilde**: números, fechas y códigos. Son los que hay que pedirle.
2. **Un texto leído de una imagen se compara preparado**, nunca tal cual. Y se compara contra una **lista cerrada** cuando la hay: el colmenar es uno de cuatro.
3. **Lo leído no se guarda como si fuera lo escrito.** Si necesitas «Sádaba» con su tilde, la tomas de tu lista, no de la lectura.

**El error típico** es dar por bueno lo leído porque «se ve bien» al imprimirlo. `MlL` y `MIL` casi no se distinguen en pantalla. Se comprueba con una regla estricta y con una medición, no a ojo.

**Ejercicios del apartado 6**

**Los números de «Cómo comprobarlo» son los del lector de estos apuntes.** Si el tuyo es el otro (apartado 6.1), cambian: compara con lo que lee tu equipo.

- **E18.** Lee con `leer.py` las etiquetas `ETI-11.png` (girada) y `ETI-12.png` (con poca tinta). ¿Cuántas líneas encuentra en cada una? ¿Cuál es la línea con menos confianza y qué ha leído en ella? Compara con lo que aguantaron las reglas del apartado 5.4. *Cómo comprobarlo:* ocho líneas en las dos; en `ETI-11`, la peor es `milfiores`, con 0,77.
- **E19.** Copia `registro_imagen.py` como `e19.py` y arregla la lectura del lote: antes de buscar, corrige las confusiones que has visto en el prefijo, que siempre es `MIL-`. No toques las cifras. *Cómo comprobarlo:* el lote pasa de 8 a 12 de 12. Después contesta: ¿por qué es seguro corregir el prefijo y no lo sería «corregir» un cero dentro del número?
- **E20.** Imprime la confianza mínima de cada una de las doce etiquetas y marca las que quedan por debajo de 0,80. ¿Coinciden con las cuatro que fallaban en el lote? ¿Qué te dice eso sobre usar la confianza para decidir qué etiquetas revisa una persona? *Cómo comprobarlo:* por debajo de 0,80 quedan cinco etiquetas (01, 03, 08, 11 y 12) y solo una de ellas, la 11, está entre las cuatro que fallaban.

<div style="page-break-before: always;"></div>

## Apartado 7. Evaluar y decidir: aplicabilidad

**Objetivo:** juntar todo lo medido en la unidad y usarlo para decidir qué técnica sirve en cada contexto, y en cuál no sirve ninguna. Es el criterio **d)**.

### Apartado 7.1. Medir bien: el método, en cinco reglas

Ya lo has hecho tres veces: con el clasificador (3.3), con los registros de las notas (4.3) y con las etiquetas (6.2). El método era siempre el mismo. Escrito de una vez:

1. **Contra etiquetas puestas por una persona.** Nunca contra lo que diga otro modelo, y nunca contra lo que «parece bien».
2. **Con los mismos datos para todo lo que se compara.** Las reglas y el modelo se midieron sobre las mismas 24 notas. Comparar los 102 de 120 de las reglas con los aciertos de un modelo sobre otras notas no dice nada. Es la regla de la UD3: cifras a igual condición.
3. **Campo a campo, y además el registro entero.** La media esconde qué campo falla.
4. **Nombrando el error**: falta, sobra o distinto. Dos sistemas con los mismos aciertos pueden fallar de maneras muy distintas.
5. **Sabiendo cuánto pesa cada caso.** Con 24 notas, una nota son más de cuatro puntos. Con 12 etiquetas, una son más de ocho. Con muestras así se dice «8 de 12», no «67 %»: el porcentaje aparenta una precisión que no hay.

Y una sexta, que es de honradez: **las cifras son de estos datos**. Las 120 notas salen de un generador y se parecen mucho entre sí. Las de un cuaderno real serán más variadas, y las cifras, peores.

### Apartado 7.2. Lo medido, en una tabla

Todas las cifras de esta tabla salen de programas que has ejecutado. Las del modelo de lenguaje no están: son las de **tu** ejecución contra tu modelo, y van en la última columna.

| Tarea | Técnica | Resultado medido | Cómo falla |
|---|---|---|---|
| Tipo de aviso de una nota | Clasificador (árbol sobre pesos de palabras) | 25 de 30 en prueba; línea base, 7 de 30 | Se confunde cuando una nota menciona el vocabulario de otro tipo; decide por palabras como `de` |
| Registro de una nota | Reglas del 4.2 | Registro entero: 102 de 120 | Solo `falta`: 19 campos sin obtener, ninguno inventado |
| Registro de una nota | Reglas ampliadas (E11) | 120 de 120 | Ninguno **en estas notas** |
| Registro de una nota | Modelo de lenguaje | *El tuyo* | `falta`, `sobra` y `distinto`; respuestas que no son JSON |
| Tipo de miel de una etiqueta | Casillas con contornos | 12 de 12 | No contesta si cambia el tamaño, el giro o la luz |
| Color del punto | Máscaras de color | 12 de 12 | Aguanta la luz; no el tamaño |
| Lote de una etiqueta | Lector de texto y regla | 8 de 12 | Confunde `I` con `l` y `o` con `0`; la confianza no lo avisa |
| Fecha y peso de una etiqueta | Lector de texto y regla | 12 de 12 | — |

Leída de un vistazo, la tabla tienta a concluir «las reglas ganan». Mira otra vez la tercera fila: 120 de 120 **después** de leer los fallos y ampliar las reglas, con las mismas notas. Eso mide que has cerrado los huecos que conocías, no cómo se portarán con una nota nueva. Es el mismo problema que medir un modelo con sus datos de entrenamiento.

### Apartado 7.3. El contexto manda

«Aplicabilidad» es la pregunta: **¿sirve esto aquí?** El «aquí» cambia la respuesta. Las preguntas son las del apartado 1.3, ahora con cifras:

| Pregunta sobre el contexto | Si la respuesta es… | …pesa a favor de |
|---|---|---|
| ¿Cuántos textos o imágenes al día? | Miles | Reglas y modelos pequeños: no tienen cuota ni coste por uso |
| ¿Llevan datos personales? | Sí | Todo lo que se ejecuta en tu equipo: reglas, lector de texto, modelo en local |
| ¿La forma de escribir es estable? | Sí, siempre parecida | Reglas |
| | No, cada cual escribe a su manera | Modelo de lenguaje, con sus comprobaciones |
| ¿Hay ejemplos etiquetados? | No, ni quien los haga | Reglas o modelo grande; un clasificador propio no es posible |
| ¿Qué cuesta un dato falso? | Mucho | Lo que **calla** antes que lo que rellena; y revisión por una persona |
| ¿Tiene que dar siempre lo mismo? | Sí (una auditoría, una reclamación) | Reglas y modelos pequeños |
| ¿Cómo llegan las imágenes? | Siempre igual (un escáner, una impresora) | Reglas de visión |
| | Fotos de móvil | Hay que medir de nuevo: lo medido aquí no vale |

**Un caso decidido: la agrupación.** Recibe unas decenas de notas a la semana, de una docena de personas que escriben parecido, algunas con teléfonos dentro. Un kilo de miel inventado en el registro acabaría en la liquidación de un socio.

- Para el **registro**: reglas. El volumen es pequeño, la forma es estable, hay datos personales y un dato falso cuesta dinero. Las notas en las que las reglas dejan un campo vacío, que hoy son 18 de 120, las revisa una persona. Un modelo en local puede **proponer** el valor de esos huecos, con sus tres comprobaciones, pero no lo guarda sin que alguien lo mire.
- Para el **tipo de aviso**: el clasificador vale como ayuda para ordenar el cuaderno. No vale para decidir solo: se equivoca en una de cada seis notas y una enfermedad sin avisar es grave.
- Para las **etiquetas**: salen de la misma impresora, así que las reglas de visión sirven. El lote se lee con la corrección del E19, y la etiqueta que no dé un registro válido se aparta.

**El mismo sistema, en otro contexto.** Una cooperativa quiere usar tu programa de etiquetas con fotos que sus socios hacen con el móvil en el almacén. Sin medir nada ya sabes tres cosas por el apartado 5.4: las casillas no se encontrarán, porque el tamaño cambia; el umbral fallará con poca luz; y el giro romperá las cajas. Tu «12 de 12» no dice nada de ese contexto. La respuesta profesional no es «funciona» ni «no funciona»: es **«está medido con etiquetas impresas y escaneadas; para fotos hay que etiquetar una muestra y volver a medir»**.

### Apartado 7.4. Cuándo no

Hay usos en los que la cifra da igual, porque el problema no es de aciertos.

- **Decisiones sobre personas.** Clasificar notas de colmenas es una cosa; usar la misma técnica para puntuar currículos, decidir una ayuda o valorar a un trabajador es otra. Ahí un error tiene nombre y apellidos, el sesgo de los datos se convierte en discriminación, y el Reglamento de IA que viste como contexto en la UD2 pone obligaciones específicas. Una exactitud alta no lo arregla.
- **Cuando nadie va a mirar los errores.** Todo lo de esta unidad falla alguna vez. Un sistema sin un sitio adonde van los «no lo sé» y sin una persona que los revise no es aplicable, acierte lo que acierte.
- **Cuando no puedes medir.** Si no hay forma de conseguir una muestra etiquetada, no sabes cuánto acierta. Y lo que no se ha medido no se puede prometer.

**El error típico** de este criterio es contestar con una cifra a una pregunta que pedía un contexto: «acierta un 90 %» no es una evaluación de aplicabilidad. La evaluación completa tiene cuatro partes: cuánto acierta y **en qué datos**; **cómo** falla; **qué cuesta** cada tipo de fallo en ese contexto; y **qué se hace** con los casos dudosos.

**Ejercicios del apartado 7**

- **E21.** Con las salidas de `medir_reglas.py` y de `medir_modelo.py` (la de `pruebas-mini`, o la de tu modelo si la tienes), haz una tabla con cuántos errores hay de cada clase —falta, sobra, distinto— por cada camino. Después contesta: si la agrupación tuviera que elegir entre un sistema que deja 19 campos vacíos y otro que deja 10 vacíos y 5 falsos, ¿cuál debería elegir y por qué? *Cómo comprobarlo:* las reglas, en las 120 notas, suman 19 errores, todos de la clase `falta` (8 de colmena, 8 de fecha y 3 de kilos).
- **E22.** Escribe la evaluación de aplicabilidad, con sus cuatro partes, para estos dos contextos. (a) Una empresa de mensajería quiere leer con tu `registro_imagen.py` el código de 20.000 paquetes al día, fotografiados en una cinta con luz fija. (b) Un ayuntamiento quiere clasificar con tu `clasificar.py` las quejas vecinales para decidir cuáles se atienden primero. *Cómo comprobarlo:* cada respuesta dice qué habría que medir antes y con qué datos, nombra al menos un tipo de fallo visto en la unidad y dice quién revisa los casos dudosos. En (b) tiene que aparecer qué pasa con la queja mal clasificada.

<div style="page-break-before: always;"></div>

## Apartado 8. Modelos que ven

**Objetivo:** saber cómo se le envía una imagen a un modelo con visión, comprobar lo que contesta con el mismo cuidado que una respuesta de texto y saber qué imágenes no se envían. Cierra los criterios **a)**, **c)** y **d)**. Este apartado se trabaja como **demostración** y no entra en la actividad evaluativa; sí te hará falta en la UD6.

### Apartado 8.1. Enviar una imagen

Los dos modelos del curso, el de tu equipo y los de la plataforma que usaste en la UD4, **solo leen texto**. Para una imagen hace falta un modelo **con visión**, de la cuarta familia del apartado 1. Cuáles hay hoy en la plataforma y cuáles se pueden ejecutar en local está en la ficha de la plataforma, en Classroom: es de lo que más deprisa cambia.

La forma de hablarle es la de la UD4 con un cambio. El contenido del mensaje deja de ser una cadena y pasa a ser una **lista de partes**: una de texto y una de imagen. Y la imagen viaja **dentro de la petición**, convertida en texto con una codificación llamada **base64**, que escribe cualquier fichero usando solo letras, cifras y dos signos.

El servidor de pruebas acepta esa forma de petición y tiene **respuestas grabadas** para las tres primeras etiquetas. Como siempre: son ejemplos escritos a propósito para la práctica, no respuestas de un modelo real.

```python
# ver.py — enviar una imagen a un modelo con visión y comprobar lo que contesta
import base64
import json
import os
import sys

import requests
from dotenv import load_dotenv

from modelo import ErrorModelo
from registro_imagen import CAMPOS, validar_etiqueta

load_dotenv()
INSTRUCCIONES = ("Lee la etiqueta de lote de la imagen y extrae: lote, envasado (AAAA-MM-DD), peso_g "
                 "(número entero de gramos) y tipo_miel (la casilla marcada). No añadas nada que no se vea. "
                 "Responde solo con un objeto JSON con esas cuatro claves.")


def preguntar_con_imagen(instrucciones, ruta):
    """Envía un texto y una imagen. Devuelve el texto de la respuesta y los tokens de entrada."""
    en_base64 = base64.b64encode(open(ruta, "rb").read()).decode("ascii")
    peticion = {"model": os.getenv("MODELO"), "temperature": 0,
                "messages": [{"role": "user", "content": [
                    {"type": "text", "text": instrucciones},
                    {"type": "image_url", "image_url": {"url": "data:image/png;base64," + en_base64}}]}]}
    try:
        respuesta = requests.post(os.getenv("URL_BASE") + "/chat/completions", json=peticion,
                                  headers={"Authorization": "Bearer " + os.getenv("CLAVE_API")},
                                  timeout=float(os.getenv("PLAZO_SEGUNDOS", "20")))
    except requests.RequestException as error:
        raise ErrorModelo("sin_conexion", f"No he podido hablar con el destino: {type(error).__name__}")
    if respuesta.status_code != 200:
        raise ErrorModelo("rechazo", f"El destino ha contestado {respuesta.status_code}")
    cuerpo = respuesta.json()
    return cuerpo["choices"][0]["message"]["content"], cuerpo["usage"]["prompt_tokens"], len(en_base64)


if __name__ == "__main__":
    for ruta in sys.argv[1:] or ["etiquetas/ETI-01.png", "etiquetas/ETI-02.png", "etiquetas/ETI-03.png"]:
        texto, tokens, letras = preguntar_con_imagen(INSTRUCCIONES, ruta)
        print(f"{ruta} · {letras} caracteres enviados · tokens de entrada: {tokens}")
        print("   respuesta:", texto)
        try:
            registro = json.loads(texto)
        except json.JSONDecodeError:
            print("   RECHAZADA: no es JSON")
            continue
        if set(registro) != set(CAMPOS):
            print("   RECHAZADA: claves que sobran o faltan:", sorted(set(registro) ^ set(CAMPOS)))
            continue
        print("   problemas:", validar_etiqueta(registro))
```

```
etiquetas/ETI-01.png · 37668 caracteres enviados · tokens de entrada: 1056
   respuesta: {"lote": "MIL-2026-0741", "envasado": "2026-06-15", "peso_g": 1000, "tipo_miel": "romero"}
   problemas: []
etiquetas/ETI-02.png · 40056 caracteres enviados · tokens de entrada: 1056
   respuesta: {"lote": "MIL-2026-0962", "envasado": "2026-09-09", "peso_g": 500, "tipo_miel": "romero"}
   problemas: []
etiquetas/ETI-03.png · 39392 caracteres enviados · tokens de entrada: 1056
   respuesta: {"lote": "MIL-2026-0284", "envasado": "2026-06-09", "peso_g": 500, "tipo_miel": "tomillo", "caducidad": "2028-12-31"}
   RECHAZADA: claves que sobran o faltan: ['caducidad']
```

**Lo nuevo del código.**

- `base64.b64encode(bytes).decode("ascii")` convierte el fichero en una cadena de texto. `open(ruta, "rb")` lo abre en modo binario: una imagen no es texto.
- La parte de imagen es `{"type": "image_url", "image_url": {"url": "data:image/png;base64," + en_base64}}`. Lo que va en `url` no es una dirección de internet: es la imagen entera, con un prefijo que dice de qué tipo es.
- No se usa `preguntar()` porque aquella función envía una cadena. `preguntar_con_imagen` es su hermana pequeña: plazo, clave en la cabecera y fallos convertidos en `ErrorModelo`. No trata el 429; para un uso serio habría que añadírselo, como en la UD4.
- La respuesta se comprueba como en el 4.4: JSON, claves exactas y `validar_etiqueta`, el **mismo** validador del lector de texto.

**La salida, leída.**

- Cada imagen son entre 37.000 y 40.000 caracteres enviados. Una nota no llega a 200. **Una imagen es una petición grande**, y las plataformas la cuentan como muchos tokens: cuántos, lo dice la ficha. La cifra de tokens que ves aquí la pone el servidor de pruebas y es inventada.
- La primera respuesta pasa todas las comprobaciones.
- La tercera trae una clave de más, `caducidad`, con una fecha. En la etiqueta no hay ninguna caducidad: es un dato **añadido**. El control de claves la rechaza.
- La segunda es la peligrosa. Pasa todo: es JSON, tiene las cuatro claves y los valores son posibles. Dice `romero`. Abre `ETI-02.png`: la casilla marcada es **milflores**. Solo lo ves comparando con la etiqueta.

### Apartado 8.2. Medirlo, y contra qué

El método es el del apartado 7, sin cambios: las mismas doce etiquetas, campo a campo, contra `etiquetas_etiquetadas.csv`. Y tienes algo con qué comparar, que es lo que da sentido a la cifra: tu lector de texto con sus reglas (lote 8 de 12, o 12 de 12 con el E19; fecha, peso y tipo de miel, 12 de 12).

Antes de medir un modelo con visión de verdad, haz la cuenta de la cuota como en el apartado 1.2 de la UD4: doce imágenes son doce peticiones grandes. Mira en la ficha cuántos tokens cuenta la plataforma por imagen y cuántos te deja por minuto, y calcula cuántas imágenes por minuto puedes enviar. Si te sale un número pequeño, pon una espera entre peticiones.

Qué esperar, para que sepas qué mirar: de un modelo con visión se espera que lea las tildes, que aguante giros y fotos torcidas que rompen tus reglas y que entienda una etiqueta de otro diseño. Compruébalo con `ETI-11.png` y con las variantes de `variar.py`: no lo des por hecho. Y cuenta con los fallos del 4.4: a veces añade, a veces confunde, y no avisa.

### Apartado 8.3. Lo que no se envía

En el apartado 5.5 de la UD4 aprendiste qué no se envía en un texto. Con las imágenes el cuidado es mayor, porque **una imagen lleva más de lo que crees**:

- **Caras.** Una foto con una persona reconocible es un dato personal de esa persona. No se envía a una plataforma sin una base legal para hacerlo, y en este módulo, nunca.
- **Matrículas, documentos, pantallas, pizarras.** El fondo de una foto también viaja. Un dorso de DNI sobre la mesa, un pósit con una contraseña en el monitor.
- **Los metadatos.** Una foto de móvil guarda dentro, además de la imagen, la fecha, el modelo del teléfono y, muchas veces, **el lugar exacto** donde se hizo. No se ve al abrirla, pero está en el fichero y viaja con él.

Por eso en esta unidad todas las imágenes están dibujadas por un programa, y por eso hay dos normas para tu repositorio y para la plataforma:

1. **No subas ni envíes fotos tuyas**: ni para probar, ni «solo una». Si quieres probar con otra imagen, dibújala con un programa o usa una variante de las que tienes, como en `variar.py`.
2. Si algún día trabajas con fotos reales, se recortan a lo que hace falta y **se guardan de nuevo** con `cv2.imwrite` antes de enviarlas: la imagen que escribe OpenCV solo lleva los píxeles, sin los metadatos del original.

**Ejercicios del apartado 8**

- **E23.** Ejecuta `ver.py` y compara a mano las tres respuestas con las filas de `etiquetas_etiquetadas.csv`. Escribe después un programa `e23.py` que haga esa comparación campo a campo. ¿Qué error encuentra que el validador no veía? ¿Con qué función de la unidad podrías haberlo detectado **sin** etiquetas? *Cómo comprobarlo:* en `ETI-02` el tipo de miel de la respuesta es `romero` y el de la etiqueta, `milflores`; `miel_marcada` del apartado 5 lo habría contradicho.
- **E24.** Di, para cada una de estas cinco imágenes, si la enviarías a una plataforma tal cual, después de tratarla o nunca, y por qué: (a) una etiqueta de lote escaneada; (b) la foto de un albarán con el nombre y la firma del transportista; (c) una foto del colmenar en la que se ve a un socio de espaldas; (d) una captura de pantalla de tu terminal con un error; (e) la foto de una nota escrita a mano que lleva un teléfono. *Cómo comprobarlo:* ninguna respuesta se queda en «sí» o «no»: cada una dice qué dato lleva la imagen además del que te interesa.

<div style="page-break-before: always;"></div>

## Apartado 9. Errores frecuentes y depuración

Los mensajes están copiados tal como salen. En el tuyo cambiarán las rutas y algún número entre paréntesis; el diagnóstico, no. Se leen de abajo arriba.

1. **`cv2.error: … error: (-215:Assertion failed) !_src.empty() in function 'cvtColor'`** — El más frecuente de la unidad y el que peor se explica. No habla de ficheros, pero es un fichero: `cv2.imread` no ha encontrado la imagen, ha devuelto `None` sin avisar y el error salta en la función siguiente, que recibe una imagen «vacía». Causas: el nombre mal escrito, o estás ejecutando desde otra carpeta. Remedio: comprueba `if imagen is None` justo después de leer, como hace `imagen.py`.
2. **`FileNotFoundError: [Errno 2] No such file or directory: 'notas.csv'`** — Has ejecutado el programa desde fuera de `ud5/`. Las rutas de los programas son relativas a la carpeta desde la que los lanzas. `cd ud5` y otra vez.
3. **`ModuleNotFoundError: No module named 'cv2'`** (o `'spacy'`, o `'rapidocr_onnxruntime'`) — La biblioteca no está en el Python que está ejecutando. Casi siempre, el entorno virtual sin activar. `python comprobar_entorno.py --sonda` te dice cuál falta. Recuerda que el paquete de OpenCV no se llama `cv2`: si tienes que instalarlo a mano, es `pip install opencv-python`.
4. **`IndexError: index 600 is out of bounds for axis 0 with size 520`** — Has pedido un píxel que no existe. La imagen tiene 520 filas y has pedido la 600. Casi siempre es haber cambiado fila por columna: en `imagen[fila, columna]` va primero la fila, que es la `y`.
5. **Un color que no es el que ves.** No da error. Pintas un rectángulo «rojo» con `(255, 0, 0)` y sale azul: OpenCV escribe los colores en orden azul, verde, rojo.
6. **`json.decoder.JSONDecodeError: Expecting value: line 1 column 1 (char 0)`** — La respuesta del modelo no empieza por JSON: lleva una frase delante. `line 1 column 1` lo delata: falla en el primer carácter. No se arregla recortando la respuesta: se rechaza, como hace `leer_registro`, y se revisan las instrucciones.
7. **`FALLO: sin_conexion · No hay nadie en esa dirección: ¿está arrancado el destino?`** — El mensaje es de tu `modelo.py`. El servidor de pruebas no está arrancado, o tienes arrancado el de la UD4 en vez del de la UD5. Mira el primer terminal.
8. **`FALLO: rechazo · El destino ha contestado 404`** — El nombre del modelo de `.env` no existe en ese destino. Con el servidor de pruebas de la UD5 solo valen `pruebas-grande` y `pruebas-mini`.
9. **`{"aviso": "el servidor de pruebas no tiene respuesta grabada para esta entrada"}`** — Le has enviado al servidor de pruebas un texto o una imagen que no es de los grabados, o has cambiado un solo carácter de la nota. No es un modelo: solo conoce 24 notas y 3 etiquetas. Para cualquier otra entrada, tu modelo en local.
10. **El lector de texto devuelve una lista vacía.** No es un error: no ha encontrado texto. Pasa con imágenes muy pequeñas, muy oscuras o sin texto. Tu programa tiene que contar con ello: por eso `lineas()` devuelve `[]` y no falla.
11. **Una regla de `Matcher` que no casa nunca.** No da error. Lo habitual: has escrito `"LOWER": "Miel"`, con mayúscula. `LOWER` compara con el token en minúsculas, así que nunca coincidirá. O has contado mal los tokens: `5/7/2026` es uno, no cinco. Imprime `[t.text for t in doc]` y mira.
12. **Todas las comparaciones con las etiquetas dan fallo.** Tampoco da error: da cero aciertos. Estás comparando `"11"` con `11`, o `"18"` con `18.0`. Lo leído de un CSV es siempre texto: conviértelo, como hace `cargar_etiquetas`.

<div style="page-break-before: always;"></div>

## Apartado 10. La IA en esta unidad

Puedes usar un asistente de IA en esta unidad con la regla de todo el módulo: **el uso se declara en el `DECISIONES.md` de cada entrega** y lo entregado es tuyo — lo explicas y lo defiendes —. Con cuatro particularidades de una unidad en la que el modelo es, otra vez, la materia.

**Un asistente escribe expresiones regulares que parecen buenas.** Y casan de más o de menos, como las tuyas. La diferencia es que las tuyas las has contado. Una regla que te dé un asistente se mide igual que una propia: cuántas notas encuentra, cuáles deja fuera y contra las etiquetas. Si no la has contado, no sabes lo que hace.

**Un asistente no ha visto tus imágenes.** Te dará umbrales, tamaños de caja y tramos de color «habituales». Son números de otras imágenes. Los de tu programa salen de mirar las tuyas: de imprimir un píxel, de dibujar las cajas y de abrir el resultado.

**Las notas con datos personales y las imágenes no se pegan en un chat.** Es la regla de la UD2 y de la UD4, y vale para las imágenes del apartado 8.3. Si necesitas ayuda con una regla, pon un ejemplo que hayas escrito tú.

**Usar un modelo para corregir a otro no es medir.** Los aciertos se cuentan contra etiquetas puestas por una persona. Y tus cifras salen de tus ejecuciones: en esta unidad no hay ninguna cifra de un modelo real que puedas copiar de los apuntes.

- **Lo que se te pedirá defender**: qué describe cada una de tus reglas y un texto que se le escapa; por qué tu clasificador decide como decide, mirando su árbol; qué comprueba cada una de tus tres comprobaciones de una respuesta y qué no puede ver; de dónde sale cada número de tu programa de visión y qué pasa si la imagen llega más pequeña; cómo fallan tus reglas y cómo falla un modelo, con un ejemplo de cada; y para qué contexto **no** recomendarías lo que has hecho. Si el código lo escribió un asistente y no sabes por qué un registro válido puede ser falso, la defensa lo revela en el primer minuto.

<div style="page-break-before: always;"></div>

## Apartado 11. Actividad evaluativa final

**Contexto — el circuito de carreras populares.** Cuatro pruebas de la comarca forman un circuito: el 10K de Ejea, la Media de Sádaba, el Cross de Luna y la Legua de Biota. Después de cada una, los corredores escriben a la organización por un formulario, en texto libre: reclaman su tiempo, se quejan del agua o de una señal que faltaba, o preguntan por su inscripción. Hoy alguien lee los mensajes uno a uno. Y al acabar cada prueba se guardan las imágenes de los dorsales, tal como salieron de la imprenta. La organización quiere convertir las dos cosas en **registros** que pueda cruzar con sus clasificaciones. Los ficheros están en la carpeta `ud5/ae/` de tu repositorio. Cabecera y cinco filas de los dos primeros *(ficheros íntegros en el repositorio)*:

```
mensaje_id,carrera,texto
MEN-001,10K de Ejea,"Crucé la meta en 56'58'' y no salgo en la lista. Mi dorsal es el 37. Por lo demás, enhorabuena."
MEN-002,Cross de Luna,"El giro del km 12,5 no estaba marcado. Dorsal 693. Un saludo. Me llamo Maruja Sanz de Larrea, teléfono 600 555 088."
MEN-003,Legua de Biota,Dorsal 834. Pagué la cuota y no me dieron la camiseta. Espero respuesta.
MEN-004,Media de Sádaba,Dorsal n.º 70. La distancia medía menos de lo anunciado. Espero respuesta.
MEN-005,Legua de Biota,"En la clasificación falta mi tiempo, que fue 24:58. Mi dorsal es el 285. La salida se dio a las 9:30."
```

```
mensaje_id,tipo,dorsal,tiempo,km
MEN-001,clasificacion,37,00:56:58,
MEN-002,recorrido,693,,12.5
MEN-003,inscripcion,834,,
MEN-004,recorrido,70,,
MEN-005,clasificacion,285,00:24:58,
```

`mensajes.csv` son 120 mensajes. `mensajes_etiquetados.csv` tiene, para cada uno, lo que una persona de la organización leyó en él: el **tipo** (`avituallamiento`, `clasificacion`, `inscripcion` o `recorrido`), el **dorsal**, el **tiempo** que el corredor dice haber hecho, siempre como `HH:MM:SS`, y el **punto kilométrico** del que habla. Si un dato no está en el mensaje, la casilla va vacía.

En `dorsales/` hay doce imágenes, de `DOR-01.png` a `DOR-12.png`, y en `dorsales_etiquetados.csv`, lo que pone en cada una:

```
fichero,dorsal,codigo,categoria,distancia
DOR-01.png,323,CV27-03,junior,21 km
DOR-02.png,242,CV27-01,veterano,5 km
DOR-03.png,107,CV27-02,veterano,5 km
```

![Dorsal DOR-01: una franja de color arriba con el nombre del circuito, el número 323 en grande, una línea con el código de la carrera, otra con el nombre del corredor y tres casillas con las distancias, una de ellas marcada](figuras/ud5-fig04-dorsal.png)

Cada dorsal tiene una **franja de color** que indica la categoría (azul, `senior`; verde, `veterano`; naranja, `junior`), el **número**, de tres cifras, el **código** de la carrera, el nombre del corredor y tres casillas con la **distancia**, una marcada.

Son **datos ficticios de aula**: las localidades son reales; las carreras, los corredores, los teléfonos y los dorsales, inventados. Algunos mensajes llevan un nombre y un teléfono, y todos los dorsales, un nombre: **a todos los efectos de esta actividad son datos personales**. Por eso en esta actividad **nada se envía a la plataforma**: se trabaja con herramientas que se ejecutan en tu equipo y con el servidor de pruebas.

**Preparación.** Trabajas en `ud5/ae/`, con el mismo entorno virtual de `ud5/`. Cinco pasos, en orden: (1) si tienes arrancado el servidor de pruebas de la agrupación apícola, páralo con Ctrl+C; (2) en ese terminal, entra en `ud5/ae/` y arranca el de este caso con `python servidor_pruebas.py`: es el mismo programa, con las respuestas grabadas de los mensajes; (3) en el otro terminal, con el entorno activo, entra en `ud5/ae/` y copia `.env.example` como `.env`; (4) copia a `ud5/ae/` tu `modelo.py`; (5) desde `ud5/ae/`, guarda la lista de lo instalado con `pip freeze > requirements.txt`. *Comprobación:* `python comprobar_ae.py` se ejecuta y termina con una lista de líneas en `FALLA`: son lo que te queda por hacer.

**Instrucciones.** 10 ejercicios, 1 punto cada uno. El código se entrega **ejecutable** y las respuestas, razonadas sobre el caso: código que no se ejecuta o respuestas sin justificar no puntúan completas. **Toda cifra que escribas sale de una ejecución tuya y está en un fichero de `ud5/evidencias/`.** Las imágenes y los datos de la plantilla no se modifican ni se sustituyen, y no se añaden imágenes propias. **Tiempo estimado: 3 horas**, más la preparación. **Entrega**: tu repositorio de la actividad en el aula de código, con la carpeta `ud5/ae/` (código, `requirements.txt` y la carpeta `resultados/`), la carpeta `ud5/evidencias/` (las salidas que pide cada ejercicio, con el nombre que se indica) y `DECISIONES.md` en la raíz, con sus dos apartados; commits por bloques de ejercicios. **Defensa individual de 5 minutos** según el calendario publicado; una práctica sin defensa no puntúa. Antes de entregar, ejecuta `python comprobar_ae.py` desde `ud5/ae`: comprueba que no falta nada; no corrige la actividad.

Las evidencias de texto se guardan redirigiendo la salida: `python patrones.py > ../evidencias/ae2-patrones.txt`.

- **AE1** `[RA5.a]` En `DECISIONES.md`: (a) para estas cuatro necesidades de la organización, di qué familia de herramientas de las cuatro del apartado 1.2 probarías primero y por qué, usando en cada una al menos dos de las cinco preguntas del apartado 1.3: sacar el dorsal y el tiempo de cada mensaje; saber de qué se queja cada mensaje; leer el número de un dorsal; y entender un mensaje largo que tus reglas no leen. (b) Compara **dos** herramientas para leer texto en imágenes — la de la unidad y otra que elijas — en tres aspectos: cómo se instala, si lee las tildes y si se ejecuta en tu equipo, con la dirección de la página oficial y la fecha de consulta de cada dato. (c) Concluye en tres líneas cuál basta para los dorsales y por qué.
- **AE2** `[RA5.b]` `patrones.py` con tres patrones: `DORSAL`, `TIEMPO` y `KM`, que encuentren en un mensaje el dorsal, el tiempo que dice haber hecho el corredor y el punto kilométrico. Pueden ser expresiones regulares, y puedes ayudarte del `Matcher`; los tres nombres tienen que ser patrones con el método `search`. Al ejecutarlo imprime, para cada uno, en cuántos de los 120 mensajes encuentra algo. Guarda la salida en `ae2-patrones.txt`. En `DECISIONES.md`: compara tus tres recuentos con los mensajes que tienen ese dato en `mensajes_etiquetados.csv`, y para cada patrón escribe **una forma de decirlo que se le escaparía**, con un mensaje de ejemplo inventado por ti. Ojo: la hora de salida de una carrera no es el tiempo de un corredor.
- **AE3** `[RA5.b]` `clasificar.py`: un clasificador del **tipo** de mensaje, con los pesos de las palabras y el árbol de decisión dentro de un `Pipeline`, una división con el 25 % para prueba, estratificada, y una semilla que elijas y escribas. Imprime la línea base, la exactitud en prueba, la matriz de confusión, las primeras preguntas del árbol y los mensajes que falla. Guarda la salida en `ae3-clasificador.txt`. En `DECISIONES.md`: tu semilla; qué pregunta hace primero el árbol y si te parece una palabra con sentido o casual; y **dos fallos leídos**, diciendo en cada uno qué palabras han confundido al modelo.
- **AE4** `[RA5.c]` `registro.py` con una función `extraer(texto)` que devuelve un diccionario con exactamente las claves `dorsal` (entero), `tiempo` (texto `HH:MM:SS`) y `km` (número), con `None` en el dato que no esté; y una función `validar(registro)` que devuelve la **lista de problemas** de un registro, vacía si es válido. Un registro es válido si tiene exactamente esas tres claves, el dorsal está entre 1 y 999, el tiempo está bien escrito y es menor de seis horas, y el punto kilométrico es mayor que 0 y no pasa de 21,1. Al ejecutarlo (`python registro.py`) escribe `resultados/registros_reglas.csv`, con la cabecera `mensaje_id,dorsal,tiempo,km` y una fila por mensaje, con la casilla vacía donde no hay dato. Estos son cuatro casos, con lo que tienen que dar:

```
Dorsal 214. Crucé la meta en 52:30 y no salgo en la lista.
    {'dorsal': 214, 'tiempo': '00:52:30', 'km': None}
En el kilómetro 7,5 no quedaba agua. Mi dorsal es el 38.
    {'dorsal': 38, 'tiempo': None, 'km': 7.5}
Hice 1 h 2 min 15 s. La salida se dio a las 10:00.
    {'dorsal': None, 'tiempo': '01:02:15', 'km': None}
validar({'dorsal': 0, 'tiempo': '10:00:00', 'km': 30.0})
    ['dorsal fuera de 1-999: 0', "tiempo imposible o mal escrito: '10:00:00'", 'punto kilométrico fuera de 0-21,1: 30.0']
```

  En `DECISIONES.md`: las suposiciones que hacen tus reglas, cada una en una línea.
- **AE5** `[RA5.c]` `registro_modelo.py`, sobre tu `modelo.py`, con: una constante `INSTRUCCIONES` con lo que le pides al modelo (el servidor de pruebas solo contesta con un registro si en ellas aparece la palabra «JSON»); `leer_registro(respuesta)`, que devuelve el registro si la respuesta es JSON y pasa tu `validar`, y si no lanza `ErrorModelo`; `no_esta_en_el_texto(registro, texto)`, que devuelve la lista de campos cuyo valor no aparece en el mensaje; y `extraer_con_modelo(texto)`, que devuelve el registro y esa lista. Al ejecutarlo recorre **una muestra de 24 mensajes** — uno de cada cinco, empezando por el tercero: `mensajes[2::5]` —, enviando cada texto **tal cual**, e imprime los rechazados con su motivo, los que llevan aviso y los tres recuentos. Ejecútalo con `MODELO=pruebas-grande` y con `MODELO=pruebas-mini` y guarda las salidas en `ae5-grande.txt` y `ae5-mini.txt`. En `DECISIONES.md`: una tabla que diga, para cada respuesta rechazada o con aviso de `pruebas-mini`, **cuál de tus comprobaciones la detiene**; y un ejemplo, inventado por ti, de una respuesta equivocada que **ninguna** de las tres detendría. Recuerda: son respuestas grabadas, no las de un modelo. Si además quieres probar con tu modelo en local, puedes, y lo cuentas en `DECISIONES.md`; no da ni quita puntos.
- **AE6** `[RA5.b]` `dorsal_imagen.py` con una función `categoria(ruta)`, que devuelve `"senior"`, `"veterano"` o `"junior"` según el color de la franja, y una función `distancia(ruta)`, que devuelve `"5 km"`, `"10 km"` o `"21 km"` según la casilla marcada. Las dos devuelven `None` cuando no están seguras; `distancia`, siempre que no encuentre exactamente tres casillas y una sola marcada. Al ejecutarlo imprime una línea por dorsal y guarda en `ud5/evidencias/ae6-casillas.png` un dorsal con las casillas que ha encontrado dibujadas encima. Guarda la salida en `ae6-dorsales.txt`. En `DECISIONES.md`: de dónde sale **cada número** de tus reglas (tramos de color, tamaños, cortes) y qué has tenido que cambiar respecto a las etiquetas de los apuntes, y por qué.
- **AE7** `[RA5.c]` `registro_dorsal.py` con una función `registro_de_dorsal(ruta)`, que lee el texto del dorsal y devuelve dos cosas: un diccionario con exactamente las claves `dorsal` (entero), `codigo` (texto), `categoria` y `distancia`, con `None` en lo que no obtenga, y la confianza más baja de las líneas leídas; y una función `validar_dorsal(registro)`, que devuelve la lista de problemas. Al ejecutarlo imprime el registro, la confianza y los problemas de cada dorsal y escribe `resultados/registros_dorsales.csv`, con una fila por imagen y, al menos, las columnas `fichero,dorsal,codigo,categoria,distancia`. Guarda la salida en `ae7-dorsales.txt`.
- **AE8** `[RA5.d]` `evaluar.py`: mide **campo a campo** y con el **registro entero**, nombrando la clase de cada error (falta, sobra, distinto), contra `mensajes_etiquetados.csv`: tus reglas sobre los 120 mensajes; tus reglas sobre los 24 de la muestra; y `extraer_con_modelo` sobre esos mismos 24, con cada uno de los dos modelos de pruebas (una respuesta rechazada cuenta como un registro con sus tres campos vacíos). Guarda las salidas en `ae8-medidas.txt`. En `DECISIONES.md`, la **tabla de medidas** con esas cuatro filas, y tres líneas que contesten: ¿en qué se diferencian los errores de tus reglas de los de las respuestas grabadas?
- **AE9** `[RA5.d]` En `evaluar.py`, mide también los cuatro campos de tus registros de dorsales contra `dorsales_etiquetados.csv` y añade esa fila a la tabla. Después, en `DECISIONES.md`, analiza **tres errores reales** de tus herramientas, de cualquiera de los ejercicios anteriores — pueden ser de una versión que luego arreglaste —: qué dato era, qué clase de error, cuál fue la causa y qué hiciste o harías. Y contesta con tus cifras: ¿sirve la confianza del lector para decidir qué dorsales revisa una persona?
- **AE10** `[RA5.d]` En `DECISIONES.md`, la **evaluación de aplicabilidad** de lo que has construido, con las cuatro partes del apartado 7.4 — cuánto acierta y en qué datos, cómo falla, qué cuesta cada tipo de fallo aquí y qué se hace con lo dudoso — y una recomendación para la organización: qué técnica para qué tarea. Después, en cinco líneas, qué cambiaría si los dorsales llegaran como **fotos hechas con el móvil en la meta**: qué dejaría de valer, qué habría que medir y qué problema nuevo aparece que no es de aciertos. Se defiende sin leer.

<div style="page-break-before: always;"></div>

## Apartado 12. Para ampliar

Documentación oficial. Ninguna fija versión.

- [Expresiones regulares: cómo usarlas](https://docs.python.org/es/3/howto/regex.html), en la documentación de Python en español: grupos, grupos que no capturan, `\b` y las opciones como `re.IGNORECASE`, que es lo que usa el apartado 2.2, y bastante más.
- [Reglas sobre tokens con spaCy](https://spacy.io/usage/rule-based-matching) (en inglés): el `Matcher` del apartado 2.4, con todos los atributos de token, los operadores como `"OP": "?"` y las listas `IN` y `NOT_IN`.
- [Extracción de características de texto en scikit-learn](https://scikit-learn.org/stable/modules/feature_extraction.html) (en inglés): la bolsa de palabras, `CountVectorizer` y el peso TF-IDF del apartado 3.1, con la fórmula que aquí no hemos escrito.
- [Tutoriales de OpenCV con Python](https://docs.opencv.org/5.x/d6/d00/tutorial_py_root.html) (en inglés): el índice oficial; el bloque de procesamiento de imágenes desarrolla lo del apartado 5.
- [Documentación de RapidOCR](https://rapidai.github.io/RapidOCRDocs/) (en inglés): el lector de texto del apartado 6, con sus opciones y sus modelos.
- Para el apartado 8, la documentación de visión del gestor de modelos local, [Ollama](https://docs.ollama.com/capabilities/vision), y la de la plataforma del curso, [Groq](https://console.groq.com/docs/vision) (las dos en inglés): qué modelos aceptan imágenes y cómo se envían. Los nombres de los modelos cambian: manda la ficha de Classroom.
- **Reto de ampliación.** Tesseract es el lector de texto libre más conocido y trae un modelo para el español, con tildes y eñes. No se instala con `pip`: tiene su propio instalador. Si lo instalas en tu equipo de casa, lee con él las doce etiquetas y compáralo con el lector de la unidad, campo a campo, con `medir`.

**Y un puente con la UD6.** Todo lo de esta unidad son funciones que reciben un texto o una ruta y devuelven un registro: `extraer`, `extraer_con_modelo`, `registro_de_etiqueta`. Son exactamente la pieza que, en el apartado 7 de la UD4, vivía detrás de un servicio. En el proyecto integrador las pondrás ahí.
