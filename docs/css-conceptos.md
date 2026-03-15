# Conceptos de CSS3 Moderno en KICKZ ZN

El CSS de este sitio utiliza los estándares más modernos de diseño estructurado. 

## CSS Custom Properties (Variables)
Ubicadas en el seudoclase `:root`, permiten declarar variables reutilizables:
```css
:root {
  --accent-color: #ff3c00;
  --bg-color: #f4f4f4;
}
```
*Si KICKZ ZN hace un rebranding y su color debe cambiar a Neo Green, solo cambiamos `--accent-color` aquí en lugar de en 40 sitios distintos.*

## Flexbox para Componentes Unidimensionales
En el `header`, el logo y la navegación deben estar en los extremos. Usamos:
```css
.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```
Esto alinea automáticamente los elementos horizontalmente y los centra de arriba a abajo. También usamos Flexbox en las tarjetas (cards) para empujar el precio siempre al fondo, sin importar cuánto varíe la longitud del texto.

## CSS Grid para Diagramación Bidimensional (El Catálogo)
El sistema de filas y columnas del catálogo de sneakers es gestionado por Grid de manera "inteligente":
```css
.sneaker-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 40px;
}
```
**¿Por qué es mágico?** Le dice al navegador: "Crea tantas columnas como quepan (`auto-fit`), pero ninguna puede medir menos de `320px`. Si sobra espacio, repártelo equitativamente (`1fr`)". ¡Esto hace que el diseño sea semi-responsive por naturaleza sin media queries!

## Box Model Moderno
Para evitar que los "padding" arruinen nuestros anchos medidos:
```css
* {
  box-sizing: border-box;
}
```
Garantiza que el ancho (`width`) declarado a un elemento ya incluya su borde y relleno interno.
