# Sustentación

Responde en voz alta antes de mirar la respuesta.

## HTML
**¿Por qué HTML semántico y no solo `div`?** Las etiquetas dicen qué es cada parte. Ayuda a lectores de pantalla, buscadores y a quien lee el código.

**¿`section`, `article` y `div`?** `section` es un bloque temático con título. `article` se entiende por sí solo (una opinión, un plan). `div` no significa nada, solo agrupa.

**¿Para qué `viewport`?** Para que el celular use su ancho real y no muestre la página de escritorio encogida.

**¿`label` y `sr-only`?** `label` le da nombre al campo. `sr-only` lo oculta a la vista pero el lector de pantalla lo lee.

**¿Para qué `alt`?** Describe la imagen si no carga o si la persona no la ve. Si es decorativa, `alt=""`.

## CSS y Tailwind
**¿Flexbox o Grid?** Flex ordena en una dirección (menú, botones). Grid ordena filas y columnas (dos columnas, tarjetas).

**¿Qué es mobile-first?** Las clases sin prefijo son para móvil. `md:` aplica desde 768 px y `lg:` desde 1024 px.

**¿Para qué `tailwind.config`?** Para definir colores y fuente una vez y usarlos como `bg-accent`.

**¿Por qué hay un `css/styles.css` si usas Tailwind?** Para la decoración del hero: `radial-gradient` hace el resplandor y `repeating-linear-gradient` las líneas diagonales.

**¿`rem` y `clamp()`?** `rem` depende del tamaño de letra base. `clamp(mínimo, ideal, máximo)` hace que el título crezca con la pantalla sin pasarse.

**¿`hover`, `focus-visible`, `active`?** Mouse encima, foco con teclado y mientras se presiona.

## Sin JavaScript
**¿Cómo funciona el menú?** `details` y `summary` abren y cierran solos. Con `md:hidden` solo se ve en móvil. Limitación: no se cierra solo al elegir un enlace.

**¿Y el carrusel?** `overflow-x-auto` permite deslizar, `snap-x` y `snap-start` acomodan cada tarjeta, y los enlaces saltan al `id` de cada una.

**¿Y el error del correo?** `type="email"` y `required` validan. El borde y el mensaje salen con `:invalid` solo cuando ya se escribió algo.

## Preguntas trampa
**¿Usaste IA o una guía?** Di la verdad: qué usaste para guiarte y qué parte entiendes y adaptaste.

**¿Qué mejorarías?** Ten una lista: cerrar el menú al elegir, fotos optimizadas, compilar Tailwind en vez de usar el CDN.

**Cambia esto en vivo.** Practica: cambiar un color, pasar de 3 a 2 columnas (`md:grid-cols-2`), agregar un enlace con su sección.
