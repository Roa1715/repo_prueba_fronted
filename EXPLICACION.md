# Explicación de la página, paso a paso

Abre `altura-landing-robert-jimenez/index.html` al lado de este archivo y léelos juntos, de arriba a abajo.

## 0. Tres ideas antes de empezar
- **HTML** dice qué es cada cosa (un título, un menú, un formulario).
- **CSS** dice cómo se ve (color, tamaño, posición).
- **Tailwind** es CSS ya escrito: en vez de crear reglas, pones clases en el HTML. `text-center` significa `text-align: center`.

Una etiqueta se abre y se cierra: `<p>Hola</p>`. Lo que va dentro de la apertura son **atributos**: `<a href="#about">`.

## 1. Las carpetas
| Archivo | Qué hace |
|---|---|
| `index.html` | Todo el contenido de la página |
| `css/styles.css` | La decoración del hero |
| `assets/img/` | La ilustración |
| `assets/icons/` | Los tres íconos de Espacios |

## 2. El `<head>` (lo que no se ve)
| Línea | Qué hace |
|---|---|
| `<!DOCTYPE html>` | Avisa que es HTML5 |
| `<html lang="es">` | La página está en español |
| `class="scroll-smooth"` | Al tocar un enlace del menú, baja suavemente |
| `<meta charset="UTF-8">` | Permite tildes y la ñ |
| `<meta name="viewport" ...>` | El celular usa su ancho real |
| `<meta name="description" ...>` | Resumen que muestra Google |
| `<title>` | Nombre de la pestaña |
| `<link rel="preconnect">` | Conecta antes con Google Fonts para cargar más rápido |
| `<link rel="stylesheet" href="...Poppins...">` | Trae la letra Poppins |
| `<script src="https://cdn.tailwindcss.com">` | Trae Tailwind versión 3 |
| `<link href="css/styles.css">` | Conecta tu CSS |

### `tailwind.config`
Es la única parte con forma de JavaScript, y solo es **configuración**.
```js
colors: { bg: '#0F1720', accent: '#FFB347' }
```
Al nombrar un color puedes usarlo como `bg-accent` (fondo), `text-accent` (letra) o `border-accent` (borde).

- `bg`: fondo general. `surface`: tarjetas. `footer`: pie.
- `accent`: naranja. `muted`: gris. `error`: rojo.
- `fontFamily sans`: Poppins pasa a ser la letra normal.
- `borderRadius card`: crea `rounded-card` (esquinas de 20 px).
- `extend`: agrega lo tuyo sin borrar lo que Tailwind ya trae.

## 3. Cómo leer las clases
**Medidas:** cada número vale 4 px. `p-4` = 16 px, `mt-8` = 32 px.

| Clase | Significa |
|---|---|
| `p-` `px-` `py-` `pt-` | Espacio por dentro: todo, lados, arriba y abajo, arriba |
| `mt-` `my-` `ml-` | Espacio por fuera: arriba, arriba y abajo, izquierda |
| `mx-auto` / `ml-auto` / `mt-auto` | Centrar / empujar a la derecha / empujar al fondo |
| `gap-4` | Separación entre hijos |
| `w-full` `w-4/5` `w-fit` `md:w-auto` | Ancho: todo, 80 %, lo justo, automático |
| `h-auto` `h-10` `w-10` `h-11` `w-11` | Alto y ancho |
| `min-h-[44px]` | Mínimo 44 px de alto, para tocar con el dedo |
| `max-w-6xl` `max-w-3xl` `max-w-xl` `max-w-md` | Ancho máximo, de más grande a más pequeño |

**Corchetes** `[...]`: un valor exacto que Tailwind no trae.

**Prefijos:** la clase solo aplica en ese caso.

| Prefijo | Cuándo |
|---|---|
| (ninguno) | Siempre; se piensa primero para celular |
| `md:` | Pantallas de 768 px o más |
| `lg:` | Pantallas de 1024 px o más |
| `hover:` | Con el mouse encima |
| `active:` | Mientras se presiona |
| `focus-visible:` | Al llegar con la tecla Tab |
| `open:` | Cuando un `details` está abierto |

**Acomodar elementos**

| Clase | Significa |
|---|---|
| `flex` | Pone los hijos en fila |
| `flex-col` / `md:flex-row` | En columna / en fila |
| `flex-wrap` | Si no caben, bajan |
| `flex-1` | Ocupa el espacio que sobra |
| `shrink-0` | No se encoge |
| `grid` | Cuadrícula |
| `md:grid-cols-2` | Dos columnas desde 768 px |
| `items-center` / `items-start` | Alinea al centro / arriba (en una fila) |
| `justify-center` / `justify-between` | Junta al centro / separa a los extremos |
| `place-items-center` | Centra en los dos sentidos dentro de un grid |
| `inline-flex` / `inline-block` | Ocupa solo lo que mide |
| `block` / `hidden` | Mostrar en su propia línea / ocultar |

**Letra, color y forma**

| Clase | Significa |
|---|---|
| `text-xs` `text-sm` `text-xl` `text-2xl` `text-3xl` | Tamaño de letra |
| `font-sans` | Usa Poppins |
| `font-normal` `font-semibold` `font-bold` | Grosor |
| `leading-tight` | Líneas más juntas |
| `uppercase` | MAYÚSCULAS |
| `text-center` | Texto centrado |
| `text-white` `text-muted` `text-bg` `text-error` | Color de letra |
| `bg-surface` `bg-footer` `bg-transparent` | Color de fondo |
| `bg-accent/20` | Naranja al 20 % de intensidad |
| `rounded` `rounded-full` `rounded-card` | Esquinas: poco, píldora o círculo, 20 px |
| `border` `border-b` `border-muted` `border-surface` | Borde, borde de abajo y su color |
| `outline` `outline-2` `outline-offset-2` `outline-white` `outline-accent` | Contorno del foco: activar, grosor, separación, color |
| `list-none` | Quita la flecha o viñeta |
| `cursor-pointer` | Manito al pasar el mouse |
| `space-y-2` | Separa cada elemento de una lista |

**Movimiento**

| Clase | Significa |
|---|---|
| `transition` / `transition-colors` | El cambio es suave |
| `hover:brightness-110` | Un poco más brillante |
| `active:scale-95` | Se hunde al presionar |
| `hover:-translate-y-1` | La tarjeta sube 4 px |

## 4. El encabezado
`<header>` contiene tres cosas: el logo, el menú de celular y el menú de escritorio.

- **Logo:** un enlace `href="#home"`. El `<span>` pinta "Cowork" pequeño y naranja.
- **Menú de celular:** `<details>` es una caja que se abre y se cierra sola; `<summary>` es lo que tocas. `md:hidden` lo esconde en pantallas grandes. `open:w-full` hace que, abierto, ocupe todo el ancho.
- **Menú de escritorio:** `hidden md:block` = escondido en celular, visible desde 768 px.
- `<nav>` indica navegación; `aria-label` le da un nombre para lectores de pantalla.
- `<ul>` es la lista y cada `<li>` un elemento.

**Cómo funciona un enlace interno:** `href="#about"` busca el elemento con `id="about"` y baja hasta él. Deben escribirse igual.

## 5. Hero (`id="home"`)
- `<main>`: el contenido principal. Solo hay uno.
- `<section>`: un bloque con tema propio. `aria-labelledby` dice cuál es su título.
- `<h1>`: el título más importante. Solo uno en la página.
- `text-[clamp(2rem,6vw,3.5rem)]`: la letra crece con la pantalla, mínimo 2rem y máximo 3.5rem.

En `css/styles.css`, `.hero-bg` pone dos fondos encima: `radial-gradient` (resplandor naranja arriba) y `repeating-linear-gradient` (líneas diagonales a 45 grados).

### El formulario
| Parte | Qué hace |
|---|---|
| `<form action="#home">` | Agrupa los campos. No hay servidor, así que vuelve a la misma sección |
| `<label for="visit-email">` | Nombre del campo; `for` debe ser igual al `id` |
| `sr-only` | Oculto a la vista, pero lo lee el lector de pantalla |
| `type="email"` | Exige formato de correo |
| `required` | No deja enviar vacío |
| `name="email"` | Nombre con el que se enviaría el dato |
| `autocomplete="email"` | El navegador sugiere tu correo |
| `placeholder` | Texto de ejemplo |
| `<button type="submit">` | Envía el formulario |

**El mensaje de error sin JavaScript**
1. El campo tiene la clase `peer`: permite que un elemento que está después reaccione a él.
2. `[&:not(:placeholder-shown):invalid]:border-error`: si ya escribiste algo y está mal, el borde se pone rojo.
3. El párrafo está `hidden` y con `peer-[:not(:placeholder-shown):invalid]:block` aparece en ese mismo caso.

`md:flex-row` pone campo y botón lado a lado; `md:min-w-0` deja que el campo se encoja para que quepan.

## 6. Nosotros (`id="about"`)
- `grid md:grid-cols-2`: una columna en celular y dos en escritorio (texto e imagen).
- `scroll-mt-4`: deja un pequeño margen al llegar desde el menú.
- La etiqueta "Nosotros" es un `<p>` naranja en forma de píldora.
- `<h2>`: título de sección.
- `aria-hidden="true"` en la flecha: es decoración, no se lee.
- `<img>`: `src` es la ruta, `alt` la describe, `width` y `height` reservan el espacio y `loading="lazy"` la carga cuando te acercas.

## 7. Espacios (`id="spaces"`)
Una lista de tres tarjetas. Cada `<li>` es un `flex` con el ícono a la izquierda y el texto a la derecha. El círculo naranja es un `<span>` de 40 px con el ícono centrado. El ícono lleva `alt=""` porque es decorativo. Cada tarjeta usa `<h3>` porque va debajo del `<h2>`.

## 8. Preguntas y boletín (`id="faq"`)
- Columna izquierda: tres `<details>`. El `<summary>` es la pregunta y el `<p>` la respuesta, que aparece al tocar.
- `border-b`: la línea que separa las preguntas.
- Columna derecha: título, texto y un formulario igual al del hero, con otro `id` (`news-email`), porque **un `id` no se repite**.

## 9. Opiniones (`id="testimonials"`)
**En celular es un carrusel:**
- `overflow-x-auto`: permite deslizar de lado.
- `snap-x snap-mandatory` y `snap-start`: al soltar, la tarjeta queda acomodada.
- `w-4/5 shrink-0`: cada tarjeta mide 80 % y no se aplasta, así se asoma la siguiente.

**En escritorio:** `md:grid md:grid-cols-3` muestra las tres, y los números se ocultan con `md:hidden`.

Cada opinión: `<article>` (se entiende sola), `<figure>` (la cita con su autor), `<figcaption>` (quién lo dice), `<blockquote>` (la cita) y `<strong>` (nombre destacado).

Los círculos 1, 2 y 3 son enlaces a `testimonial-1`, `testimonial-2` y `testimonial-3`.

## 10. Precios (`id="pricing"`)
- `lg:grid-cols-3`: tres columnas desde 1024 px; antes, una.
- Cada plan es un `<article>` con `flex flex-col`.
- `mt-auto` en el botón lo manda al fondo, para que los tres queden alineados.
- El plan destacado cambia los colores: fondo naranja y botón oscuro.

## 11. Pie de página
`<footer>` con el texto de derechos y un `<nav>`. En celular va en columna (`flex-col`) y desde 768 px en fila (`md:flex-row`).

## 12. Practica para la sustentación
Haz cada cambio, recarga la página, mira qué pasó y deshazlo:
1. Cambia `accent` a `'#22C55E'`. ¿Qué se puso verde?
2. Cambia `md:grid-cols-2` de Nosotros a `md:grid-cols-1`.
3. Borra `shrink-0` de las opiniones y mira en vista de celular.
4. Cambia `id="about"` por `id="About"` y toca "Nosotros" en el menú.
5. Quita `required` de un campo y envíalo vacío.
