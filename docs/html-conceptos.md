# Conceptos de HTML5 Semántico aplicados en KICKZ ZN

Este proyecto no utiliza simples `<div>` para todo. La web moderna requiere **semántica**, lo cual mejora la **Accesibilidad (a11y)**, el **SEO** y la legibilidad para otros programadores.

## Etiquetas Elementales Utilizadas

### `<header>` y `<nav>`
Usamos `<header>` para contener el logotipo y el menú principal. Dentro, el menú es estructurado por la etiqueta `<nav>`, indicando a los lectores de pantalla y buscadores que dentro residen los enlaces principales de navegación del sitio.

### `<section>`
En lugar de `<div id="catalog">`, utilizamos `<section id="catalog">`. Una sección representa un clúster de contenido agrupado temáticamente, que típicamente cuenta con un encabezado (ej. `<h2>Últimos Drops</h2>`).

### `<article>`
Cada tarjeta de sneaker en nuestra cuadrícula se define con un `<article>`. ¿Por qué? Porque la información de ese producto (nombre del par, descripción, foto y precio) tiene sentido por sí misma y podría ser redistribuida de manera independiente fuera del contexto de la página actual.

### Accesibilidad: Atributos `alt`
Cada imagen `<img>` tiene su atributo `alt="[Nombre del zapato]"`. Si la imagen no carga, o si el usuario tiene discapacidad visual, este atributo narra qué producto está en pantalla.

## Beneficios de este enfoque:
1. **SEO (Search Engine Optimization):** Google entiende la jerarquía de la página.
2. **Mantenibilidad:** Sabemos rápidamente dónde terminan los artículos y empiezan las secciones.
3. **Inclusividad:** Navegación por teclado y lectores automáticos funcionan eficientemente.
