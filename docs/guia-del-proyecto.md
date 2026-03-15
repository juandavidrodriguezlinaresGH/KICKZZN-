# Guía de Iniciación al Proyecto: KICKZ ZN

Esta guía te ayudará a interactuar con los archivos y continuar escalando el sitio web.

## ¿Cómo abrir y visualizar el proyecto?
Debido a que solo utilizamos tecnologías estándar Web (HTML5/CSS3), no necesitas instalar Node.js, Webpack, ni correr comandos `npm`. 
Simplemente haz **doble clic en `index.html`** para abrirlo en tu navegador preferido (Google Chrome, Firefox, Edge, Safari).

*Tip para programadores:* Si utilizas VS Code, te recomendamos instalar la extensión **"Live Server"**. Al hacer clic derecho en `index.html` y seleccionar *Open with Live Server*, cualquier cambio que guardes en el CSS rotará de inmediato en el navegador.

## ¿Cómo modificar el Catálogo de Sneakers?
Abre `index.html` y dirígete al comentario `<!-- CATÁLOGO DE SNEAKERS -->`. 

Para agregar un par nuevo, copia un bloque `<article class="sneaker-card">` entero e insértalo en la parte final del contenedor `div.sneaker-grid`.

```html
<article class="sneaker-card">
    <div class="card-image-wrapper">
        <img src="TU_ENLACE_A_LA_FOTO_AQUI" alt="Sneaker Name" class="sneaker-img">
        <!-- Opcional: Agrega badgets aquí si es de edición especial -->
    </div>
    <div class="card-info">
        <h3 class="sneaker-name">Nombre de Mi Nuevo Par</h3>
        ...
    </div>
</article>
```

## Cambiar la Paleta de Colores
Si deseas cambiar el tema visual (por ejemplo, el rojo neón primario por un azul "Tiffany"), abre `css/styles.css`, dirígete a la primera línea ` :root { } ` y cambia:
```css
--accent-color: #00e6d6; /* Tiffany Blue ! */
```
Inmediatamente, todos los botones, subrayados, labels text y hover effects adoptarán este color.

## Consideraciones Finales
- Trata de mantener los textos en la misma línea "Streetwear": casuales, potentes y apasionados, que apelen al hype y al coleccionismo de calzado exclusivo.
- Evita romper la semántica del HTML. Si agregas una nueva lista, usa `<ul>` y `<li>`. Si es un conjunto de datos estáticos de un zapato, considera `<dl>` (Description List).
