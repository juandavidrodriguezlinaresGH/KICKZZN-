# Arquitectura del Proyecto KICKZ ZN

La arquitectura de este proyecto fue diseñada pensando en **escalabilidad, mantenibilidad y separación de preocupaciones (Separation of Concerns)**. Aunque es un proyecto de nivel intermedio hecho solo con HTML y CSS, aplicar estos principios desde el principio es una buena práctica profesional.

## Estructura de Directorios

```text
/sneaker-store/
│
├── index.html           # Documento principal con la estructura semántica.
│
├── css/                 # Hojas de estilo separadas por dominio.
│   ├── styles.css       # Variables globales, reset, layout, y diseño core.
│   ├── animations.css   # Transiciones, hover effects y keyframes.
│   └── responsive.css   # Media queries para adaptación a dispositivos.
│
├── img/                 # Directorio para imágenes (En este caso usamos Unsplash).
│   ├── sneakers/
│   ├── banner/
│   └── icons/
│
└── docs/                # Documentación educativa para desarrolladores.
    ├── arquitectura.md
    ├── html-conceptos.md
    ├── css-conceptos.md
    ├── animaciones-css.md
    └── guia-del-proyecto.md
```

## Beneficios de la Arquitectura Modular CSS

En lugar de tener un solo archivo `style.css` de 1000 líneas, lo hemos dividido en tres:

1. **`styles.css`**: Define el esqueleto y los cosméticos básicos. Quien necesite cambiar colores o la fuente, viene aquí (`:root`).
2. **`animations.css`**: Mantiene todo el comportamiento dinámico. Si una tarjeta debe girar al pasar el mouse, el código no ensucia los estilos de diseño base.
3. **`responsive.css`**: Concentra las reglas de adaptación. Así aseguramos que la experiencia móvil se maneja en un entorno unificado.

## Gestión de Assets (Imágenes)

Para este proyecto utilizamos **hotlinking** desde Unsplash (con parámetros `auto=format&fit=crop`) para asegurar imágenes modernas, de alta calidad y siempre en proporciones exactas, lo cual es vital para el diseño de catálogo. En un entorno productivo real, se almacenarían versiones optimizadas (WebP) dentro del directorio físico `img/sneakers`.
