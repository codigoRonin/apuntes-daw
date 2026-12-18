# Big Data e Inteligencia Artificial (AOP1089) — Apuntes del módulo

**Módulo optativo · 2.º DAW · IES Río Arba · Curso 2026-27 · 100 horas (3 semanales)**

Este módulo te enseña a **sacar partido de los datos e incorporar inteligencia artificial a una aplicación web**: programar en Python con las librerías del oficio, preparar y visualizar datos con la ley de protección de datos delante, entrenar y evaluar modelos clásicos, usar plataformas y APIs de modelos — en local y en la nube —, extraer información de textos e imágenes, y cerrar con un proyecto integrador que lo junta todo. El recorrido completo del curso — las 6 unidades, las tres evaluaciones, los criterios de calificación explicados con ejemplos (con su reparto propio, distinto al de los demás módulos) y el alcance de lo que está dentro y lo que queda fuera — está en la unidad de presentación.

## Apartado 1. Unidades publicadas

| Unidad | Contenido |
|---|---|
| [UD0. Presentación del módulo](ud0-presentacion.md) | Qué se aprende y qué queda fuera, cómo se trabaja y se entrega (repositorio, registro de decisiones y defensa), cómo se califica (modelo 40/60, con la tabla de casos "¿aprueba o no?") y con qué datos, modelos y herramientas se construye el curso |
| [UD1. Python para datos e IA: lenguaje especializado, entorno y librerías](ud1-python-datos-ia.md) | Instalar Python y montar el taller (entorno virtual, cuadernos, scripts), lo que hace distinto al lenguaje, programas simples con funciones, estructuras de almacenamiento y clases documentadas, obtener datos desde ficheros, una API y una base de datos, aplicar un modelo preentrenado y leer con criterio lo que devuelve, y programar una aplicación que integra datos y modelo |
| [UD2. Preparación, análisis y visualización de datos; protección de datos](ud2-preparacion-visualizacion-datos.md) | Qué exige la ley de protección de datos antes de abrir un dataset (y el Reglamento de IA como contexto), tipos de datos, herramientas y pipeline del análisis, limpieza y preprocesamiento con pandas, visualización con distintos gráficos en Matplotlib, cómo contrastar la calidad de lo obtenido y cómo documentar el proceso — sobre datos ficticios de una red comarcal de calidad del aire |
| [UD3. Aprendizaje automático: enfoques, modelos, ajuste y validación](ud3-aprendizaje-automatico.md) | Qué es aprender de los datos y los cuatro enfoques, la gramática de scikit-learn (estimador, división, pipeline), regresión lineal y su coeficiente de determinación, árboles de decisión y matriz de confusión, ajuste de hiperparámetros con validación cruzada, agrupamiento con k-medias, verificación más allá de la métrica (línea base, fuga de datos, sesgo) y la ficha del modelo — sobre datos ficticios de un portal comarcal de vivienda |
| [UD4. Plataformas de modelos de IA: local, cloud, LLMs y APIs; integración en aplicaciones](ud4-plataformas-modelos-ia.md) | Qué hay detrás de un gran modelo de lenguaje (parámetros, tokens, razonamiento), qué pide ejecutar un modelo en local y qué formas hay de usarlo en la nube, cómo se configura y se verifica el entorno, cómo se guarda una clave de API y qué no se envía, cómo se llama a un modelo desde Python tratando sus fallos, cómo se integra en una aplicación con un servicio web, cómo se miden prestaciones, aciertos y capacidad, y cómo se documenta el despliegue — sobre datos ficticios de un banco de tiempo comarcal |
| [UD5. Procesamiento de lenguaje natural y visión artificial](ud5-pln-vision-artificial.md) | Qué herramientas hay para tratar textos e imágenes y con qué criterios se elige una, cómo se escriben reglas que encuentran fechas, cantidades y códigos en un texto, cómo se entrena y se lee con desconfianza un clasificador de textos, cómo se convierte un texto libre en un registro comprobado, con reglas y con un modelo de lenguaje, cómo se localizan formas y colores en una imagen y se lee el texto que contiene, cómo se mide todo campo a campo y cómo se decide qué técnica sirve en cada contexto — sobre datos ficticios de una agrupación apícola de las Cinco Villas |

La unidad restante (la UD6) **se publicará** antes de comenzar a impartirla. Si una unidad no aparece aquí, aún no está publicada — no la busques en otros canales.

**Cuaderno de prácticas.** Además de las unidades, el módulo tiene un [cuaderno de prácticas](practicas-clase.md): ejercicios extra de clase, no evaluables, ordenados por unidad. Crece durante el curso; las soluciones se publican en Classroom después de corregirlas en clase.

## Apartado 2. Cómo trabajar con estos apuntes

1. **Ejecuta todo.** Estos apuntes no son para leer en el sofá: cada programa y cada celda hay que **ejecutarlos, romperlos y arreglarlos** — y cada salida de un modelo hay que **mirarla con ojos críticos** antes de creerla. Si algo te funciona a la primera, cambia algo hasta que falle y averigua por qué — ahí está el aprendizaje.
2. **Haz los ejercicios de cada apartado antes de seguir.** Están colocados exactamente donde los necesitas; saltarlos para "avanzar" es avanzar de mentira. Los ficheros de datos de cada unidad están en el repositorio de la unidad del aula de código: son siempre datos dados, anonimizados y revisados.
3. **La actividad evaluativa final de cada unidad se entrega por el canal oficial del módulo: tu repositorio del aula de código**, con historial de commits significativos, su `DECISIONES.md` y la defensa correspondiente — en segundo no hay periodo de adaptación. Las condiciones completas están en el [kit de arranque de la UD0](ud0-presentacion.md) y en el manual del alumnado publicado en Classroom — aquí no se duplican para que nunca haya dos versiones en conflicto. En caso de duda, el canal oficial es el que anuncia el docente en el Classroom del módulo.
4. **Trabaja siempre con tu alias** en las herramientas externas — el aula de código y la plataforma cloud de modelos —, como fija la política de protección de datos del centro.
5. **Las soluciones no están publicadas.** Se trabajan y corrigen en aula; pedirlas por adelantado es pedir que el módulo sirva de menos.

## Apartado 3. Recursos transversales

- [Entorno de trabajo: VS Code para Python](../recursos/entorno-vscode-python.md) — cómo hacer que el editor, el terminal y los cuadernos usen el Python de cada unidad; se configura una vez por unidad.
- [Rúbrica de defensa y de verificación de autoría](../recursos/rubrica-defensa.md) — cómo se valora la defensa de cada entrega evaluable, qué pasa si no se hace o no se supera y cómo funciona la verificación de autoría; común a los tres módulos.
