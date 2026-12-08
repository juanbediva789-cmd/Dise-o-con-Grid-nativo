# Bento Grid · Diseño con CSS Grid

Página estática con un diseño tipo **Bento Grid** (inspirado en las presentaciones de producto de Apple), construida solo con **HTML5 y CSS3**. Usa CSS Grid en dos niveles, variables CSS, CSS anidado, modo oscuro automático y animaciones sutiles al pasar el ratón.

## Vista previa

> Añade aquí una captura de pantalla del sitio, por ejemplo:
> `![Vista previa](docs/preview.png)`

Demo en GitHub Pages: `https://TU-USUARIO.github.io/TU-REPOSITORIO/`

## Estructura del proyecto

```
.
├── index2.html     # Estructura y contenido de la página
├── styles.css      # Estilos: grids, tarjetas, tipografía y media queries
├── variables.css   # Variables globales (colores, espaciados, modo oscuro)
└── README.md
```

## Características

- **Grid de 1.er nivel:** contenedor `.bento-grid` con 3 columnas de igual tamaño (`repeat(3, 1fr)`) y ancho máximo de 1200px.
- **Grid de 2.º nivel (anidado):** las tarjetas `.grid-nested-2col` contienen su propio grid de 2 columnas, con celdas de distinto tamaño (`.cell-full` ocupa toda la fila y `.cell-half` ocupa una columna).
- **Diseño responsive:** por debajo de `700px` las 3 columnas pasan a mostrarse una debajo de otra.
- **Modo oscuro automático** mediante `@media (prefers-color-scheme: dark)`, redefiniendo las variables de color.
- **CSS anidado nativo** (`&`) en las reglas de `.bento-grid`, `.bento-card` y `.grid-nested-2col`.
- **Variables CSS** importadas desde un archivo aparte con `@import url('./variables.css')`.
- **Animación en hover:** las tarjetas se elevan y aumentan ligeramente de tamaño con una transición suave (`cubic-bezier`).
- Destacado con *badge* verde para datos clave y tipografía de estadísticas en gran formato.

## Variables CSS principales

Definidas en `variables.css`:

| Variable | Valor (modo claro) | Uso |
|---|---|---|
| `--bg-color` | `#f2f2f7` | Fondo de la página |
| `--card-bg` | `#ffffff` | Fondo de las tarjetas |
| `--text-primary` | `#1d1d1f` | Texto principal |
| `--text-secondary` | `#86868b` | Texto secundario y etiquetas |
| `--accent-color` | `#2997ff` | Títulos destacados en azul |
| `--accent-green` | `#30d158` | Badge de
