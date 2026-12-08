# Guía para la prueba técnica frontend

| Archivo | Para qué |
|---|---|
| [altura-landing-robert-jimenez/](altura-landing-robert-jimenez/index.html) | Ejemplo completo del simulacro con Tailwind v3, sin JavaScript propio |
| [EXPLICACION.md](EXPLICACION.md) | Qué hace cada parte, paso a paso |
| [COMPONENTES.md](COMPONENTES.md) | Piezas por si piden algo distinto |
| [SUSTENTACION.md](SUSTENTACION.md) | Preguntas probables y respuestas |

## Regla: sin JavaScript
Nada de archivos `.js` ni `onclick`. Los únicos `<script>` son el CDN de Tailwind y `tailwind.config`.

## Antes de escribir (10 min)
1. Lee el enunciado completo.
2. Anota: ¿qué framework permite? ¿qué secciones e `id` pide? ¿colores y fuente?
3. Copia solo lo que el enunciado pida. Cambia textos, `id` y colores.

## Estructura de carpetas (la del PDF)
```
altura-landing-robert-jimenez/
├── index.html
├── css/
│   └── styles.css
└── assets/
    ├── img/
    └── icons/
```

## Imágenes (no hay que calcar el diseño)
- Sirve una foto libre de [Unsplash](https://unsplash.com) o [Pexels](https://pexels.com), o una ilustración SVG.
- Descárgala en `assets/img/`; no enlaces una imagen de Google.
- Cámbiala así, con un `alt` que describa tu foto:
```html
<img src="assets/img/foto.jpg" alt="Personas trabajando en un coworking" width="800" height="600" loading="lazy" class="h-auto w-full rounded-card">
```
- `width` y `height`: pon las medidas reales de tu foto.

## Agenda del PDF (2 horas y 30 minutos)
| Tiempo | Actividad |
|---|---|
| 0:00 – 0:10 | Lectura, estructura de carpetas y carga de fuentes y CDN |
| 0:10 – 0:45 | HTML semántico de todas las secciones |
| 0:45 – 1:40 | Estilos mobile-first |
| 1:40 – 2:10 | Tablet y escritorio, menú móvil y carrusel |
| 2:10 – 2:20 | Plus (precios) |
| 2:20 – 2:30 | Revisión final: validador W3C, 320 px y teclado |

## Revisión final
- [ ] `<title>` y `meta description` cambiados
- [ ] Un solo `<h1>`; después `h2` y `h3` sin saltos
- [ ] Cada `href="#x"` tiene un `id="x"` **igual**, con las mismas mayúsculas
- [ ] No quedan textos de ejemplo ni `href="#"`
- [ ] Cada campo tiene `<label>`
- [ ] Imágenes con `alt`, `width` y `height`
- [ ] A 320 px no hay scroll horizontal (F12 → vista móvil)
- [ ] Se puede navegar con la tecla Tab
- [ ] [validator.w3.org](https://validator.w3.org): 0 errores
- [ ] Commits con mensajes claros
