# El Arte de las Animaciones CSS en KICKZ ZN

Las animaciones separan un sitio web funcional de uno **memorable**. Especialmente en un entorno de Streetwear y Sneakerheads, un diseño con dinámicas suaves transmite calidad ("Premiumness"). En `animations.css` aplicamos dos conceptos base:

## 1. Transitions (Cambios basados en estado)
Las transiciones le dicen al navegador cómo debe comportarse un elemento CSS al cambiar de una clase a otra, o, más comúnmente, en un pseudostado como `:hover`.

Ejemplo en nuestras tarjetas (Cards Lift):
```css
.sneaker-card {
  /* Transicionamos de a poco las propiedades transform y box-shadow durante 0.4s */
  transition: transform 0.4s ease, box-shadow 0.4s ease;
}
.sneaker-card:hover {
  transform: translateY(-10px); /* Sube la tarjeta 10px hacia arriba */
  box-shadow: 0 20px 40px rgba(0,0,0,0.2); /* Sombra difuminada para efecto de levitación */
}
```

## 2. Keyframes (Coreografías CSS)
Mientras las transiciones necesitan un estímulo (el mouse), `@keyframes` nos permite correr animaciones desde el inicio o repetitivas ("loops").

Ejemplo de la Zapatilla Destacada flotante:
```css
@keyframes floatAnimation {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-15px); }
  100% { transform: translateY(0px); }
}

.floating-img {
  animation: floatAnimation 4s ease-in-out infinite; 
  /* Corre este ciclo cada 4s, por siempre (infinite) */
}
```

## Animación "Fade In Slide Up"
Utilizamos la interpolación inicial para simular un efecto de revelado al abrir la web. Los títulos aparecen rotos hacia arriba gradualmente desde una opacidad inicial de `0`. Un simple truco que eleva muchísimo la jerarquía visual del *"Hero Section"*.
