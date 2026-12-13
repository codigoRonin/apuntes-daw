# Chuleta de Markdown

Markdown es texto normal con unas pocas marcas. Lo escribes en cualquier editor, en un fichero `.md`, y GitHub y VS Code lo enseñan con formato. Aquí está lo que más se usa, y nada más: a la izquierda o arriba, lo que escribes; a la derecha o debajo, cómo se ve.

## Apartado 1. Texto

| Lo que escribes | Cómo se ve |
|---|---|
| `# Título` | Título principal: uno por fichero |
| `## Apartado` | Título de apartado |
| `### Subapartado` | Título de subapartado |
| `**negrita**` | **negrita** |
| `*cursiva*` | *cursiva* |
| `` `SELECT` `` | `SELECT` (código dentro de una frase) |
| `[texto del enlace](https://example.org)` | [texto del enlace](https://example.org) |
| `![Esquema de tablas](img/esquema.png)` | La imagen `esquema.png` de la carpeta `img/`. Si no carga, se lee «Esquema de tablas» |
| `\*sin cursiva\*` | \*sin cursiva\* (la barra `\` quita su efecto a la marca) |
| `---` en una línea, sola | Una línea horizontal |

Detrás de `#` va **un espacio**. La ruta de una imagen es **relativa** al fichero `.md`, con barras `/` y sin espacios.

**Párrafos y saltos de línea.** Una línea en blanco separa dos párrafos. Un salto de línea suelto no se ve: las dos líneas salen seguidas. Para cortar la línea sin cambiar de párrafo, termina la primera con **dos espacios**.

```markdown
Primer párrafo, que sigue
en la misma línea.

Segundo párrafo, con un corte··
dentro de él.
```

Los dos puntos `··` del ejemplo son los dos espacios, que no se ven. Se ve así:

Primer párrafo, que sigue
en la misma línea.

Segundo párrafo, con un corte  
dentro de él.

## Apartado 2. Listas

Antes de una lista va **una línea en blanco**. Para anidar, cuatro espacios delante.

```markdown
- Viñeta
- Otra viñeta
    - Una anidada

1. Primer paso
2. Segundo paso

- [ ] Tarea pendiente
- [x] Tarea hecha
```

Se ve así:

- Viñeta
- Otra viñeta
    - Una anidada

Y la numerada:

1. Primer paso
2. Segundo paso

Las dos últimas líneas son una **lista de tareas**: GitHub las pinta como casillas, una vacía y otra marcada.

## Apartado 3. Código

Un bloque de código va entre dos líneas de tres acentos graves. Detrás de los primeros se escribe el lenguaje, y el código sale coloreado: `sql`, `php`, `python`, `bash`…

````markdown
```sql
SELECT nombre FROM clientes WHERE ciudad = 'Zaragoza';
```
````

Se ve así:

```sql
SELECT nombre FROM clientes WHERE ciudad = 'Zaragoza';
```

Dentro del bloque no actúa ninguna marca: lo que escribes es lo que sale. El bloque **se cierra** con otros tres acentos graves, solos en su línea.

## Apartado 4. Tablas y citas

Antes de una tabla va una línea en blanco. La segunda fila, la de los guiones, es obligatoria. Los dos puntos de esa fila alinean la columna: `:---` a la izquierda, `:---:` al centro y `---:` a la derecha.

```markdown
| Producto | Unidades | Precio |
|:---|:---:|---:|
| Teclado | 3 | 24,90 € |
| Ratón | 12 | 9,50 € |

> Una cita: una nota o el texto de otra persona.
```

Se ve así:

| Producto | Unidades | Precio |
|:---|:---:|---:|
| Teclado | 3 | 24,90 € |
| Ratón | 12 | 9,50 € |

> Una cita: una nota o el texto de otra persona.

## Apartado 5. Dónde lo vas a usar

- **`README.md`**: la portada de tu repositorio. GitHub lo enseña al entrar.
- **`DECISIONES.md`**: tu registro de decisiones, obligatorio en cada entrega.
- **La vista previa de VS Code**: con el `.md` abierto, `Ctrl+Mayús+V` (en Mac, `Cmd+Mayús+V`). Mírala antes de cada commit.

## Apartado 6. Los cinco errores típicos

| El error | Qué ves | El arreglo |
|---|---|---|
| Falta la línea en blanco antes de una lista o de una tabla | Sale todo seguido, en un párrafo, con sus guiones y sus barras | Deja una línea en blanco delante |
| `#Título`, sin espacio | Se ve tal cual, con la almohadilla | `# Título` |
| Un bloque de código sin cerrar | Todo lo que viene detrás sale como código | Cierra con los tres acentos graves |
| Una tabla sin la fila de guiones | Las filas salen como texto, con sus barras | Añade la fila de guiones debajo de la cabecera |
| La ruta de una imagen con espacios o con `\` de Windows | La imagen no carga | `img/mi-esquema.png`: barras `/` y sin espacios |

## Apartado 7. Un `DECISIONES.md` bien escrito

Tiene dos partes. Es un ejemplo inventado: el tuyo cuenta **tus** decisiones.

```markdown
# Decisiones — práctica de la unidad

## 1. Decisiones técnicas

- **Los datos de prueba, en un fichero aparte.**
  Podía escribirlos dentro del programa. Los he
  separado para cambiarlos sin tocar el código.
- **Nombres en español y sin tildes.** Así están
  en los apuntes, y no hay problemas al
  escribirlos en el terminal.

## 2. Uso de IA

- **Dónde:** en el apartado 3, para entender un
  mensaje de error.
- **Con qué:** AsistenteX (nombre inventado;
  tú pones el de tu herramienta).
- **Para qué:** le pegué el mensaje y le pedí que
  me lo explicara.
- **Qué hice con el resultado:** su arreglo no
  funcionaba. Entendí la causa y lo corregí yo.
  Lo he ejecutado y sé explicarlo.
```

Si no has usado ninguna herramienta de IA, también se escribe, con esta frase: «No he usado herramientas de IA en esta práctica».
