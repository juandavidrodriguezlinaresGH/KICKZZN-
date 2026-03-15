# Secretos del Frontend: Modales con Puro CSS

En el desarrollo web tradicional, las ventanas emergentes (modales o pop-ups) se controlan mediante JavaScript interceptando clics y alternando clases en el DOM (Ej: `element.classList.toggle('show')`).

Sin embargo, en **KICKZ ZN** hemos construido un sistema completo de modales de detalles de producto y precios de compra en dólares (**USD**) utilizando exclusivamente el motor de renderizado de CSS3.

## El Pseudo-Selector `:target`

La magia detrás de esto radica en la pseudo-clase `:target`.

```css
/* Estado del modal por defecto (Oculto) */
.modal {
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
}

/* Estado del modal cuando es el "target" de la URL */
.modal:target {
  opacity: 1;
  visibility: visible;
  pointer-events: auto;
}
```

### ¿Cómo funciona en la práctica?

1. **El Link "Comprar"**: Dentro de cada tarjeta de sneaker, el botón de compra no es un `<button>`, sino una etiqueta ancla (`<a>`) con un identificador (hash).
   ```html
   <a href="#modal-jordan1" class="btn btn-secondary">Comprar</a>
   ```

2. **El Disparador de la URL**: Cuando el usuario hace clic en el enlace, el navegador no recarga la página, sino que anexa el hash a la barra de direcciones:
   *`http://tusitio.com/index.html#modal-jordan1`*

3. **La Reacción CSS**: CSS "lee" constantemente la URL. Al detectar que la URL termina en `#modal-jordan1`, busca en el documento un elemento con `id="modal-jordan1"` y le aplica la pseudo-clase `:target`. Esto hace que el modal pase de opacidad 0 a 1 repentinamente (animado gracias a `transition`).

4. **El Botón Cerrar**: ¿Cómo desaparecemos el modal? Simplemente cambiamos el "target" de la URL. El botón con la "X" es un enlace que apunta hacia otra sección inocua del sitio (como el contenedor de arriba `#catalog`).
   ```html
   <a href="#catalog" class="close-modal">&times;</a>
   ```
   Al hacer clic, la URL cambia, el ID `#modal-jordan1` pierde su pseudo-clase `:target` y vuelve a su estado original (oculto).

### Beneficios

* **Rendimiento Máximo:** No hay procesamiento del motor de JS, todo sucede en la capa de renderizado visual de la GPU.
* **Seguridad:** A prueba de bloqueadores de scripts severos.
* **Mantenibilidad:** Menos archivos y menos complejidad algorítmica.

## Arquitectura Multi-Página de KICKZ ZN

Puesto que optamos por **Cero JavaScript (Vanilla HTML/CSS)** en vez de crear una Single Page Application (SPA con React/Vue), el escalado del catálogo se logró mediante **Modularidad Multi-Página**. 

El menú de navegación principal comparte su código HTML, pero los enlaces (`href`) apuntan hacia documentos estáticos distintos:
* `index.html` (Novedades)
* `nba.html` (Baloncesto)
* `urbano.html` (Streetwear)
* `coleccion.html` (Alta Costura y Hype)
* `baratos.html` (Budget Beaters)
* `verano.html` (Sandalias y Slides)

Cada archivo contiene únicamente el código y modelos relevantes a su categoría, pero consumen las mismas tres hojas de estilo (`styles.css`, `responsive.css`, `animations.css`), asegurando consistencia pura en toda la marca.
