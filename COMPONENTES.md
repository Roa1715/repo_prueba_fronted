# Componentes extra (Tailwind v3)

## Barra fija
```html
<header class="sticky top-0 z-50 bg-bg">...</header>
```
Y en cada sección `scroll-mt-20`, para que la barra no tape el título.

## Galería
```html
<ul class="grid grid-cols-2 gap-4 lg:grid-cols-4">
  <li><img src="assets/img/foto.jpg" alt="Qué se ve" width="400" height="400" loading="lazy" class="aspect-square w-full rounded-card object-cover"></li>
</ul>
```

## Formulario de contacto
```html
<form action="#contact" class="grid gap-4">
  <label for="name">Nombre</label>
  <input id="name" name="name" type="text" required autocomplete="name" class="min-h-[44px] w-full rounded-full border border-muted bg-transparent px-4 focus-visible:outline focus-visible:outline-2 focus-visible:outline-accent [&:not(:placeholder-shown):invalid]:border-error">
  <label for="plan">Plan</label>
  <select id="plan" name="plan" class="min-h-[44px] w-full rounded-full border border-muted bg-transparent px-4 focus-visible:outline focus-visible:outline-2 focus-visible:outline-accent [&:not(:placeholder-shown):invalid]:border-error bg-bg"><option>Flexible</option><option>Equipo</option></select>
  <label for="message">Mensaje</label>
  <textarea id="message" name="message" rows="4" required class="rounded-card border border-muted bg-transparent p-4"></textarea>
  <button type="submit" class="inline-flex min-h-[44px] items-center justify-center rounded-full bg-accent px-6 font-semibold text-bg transition hover:brightness-110 active:scale-95 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white">Enviar</button>
</form>
```

## Tabla
```html
<div class="overflow-x-auto">
  <table class="w-full text-left">
    <caption class="sr-only">Comparación de planes</caption>
    <thead><tr><th scope="col">Plan</th><th scope="col">Precio</th></tr></thead>
    <tbody><tr><th scope="row">Flexible</th><td>$350.000</td></tr></tbody>
  </table>
</div>
```

## Video o mapa
```html
<iframe src="URL" title="Mapa de la sede" loading="lazy" class="aspect-video w-full rounded-card"></iframe>
```
