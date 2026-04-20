# 🚀 Estructura de proyectos en JS Vanilla

Esta estructura está diseñada para organizar el código de forma **modular**, separando los datos de la lógica y la interfaz. Es el estándar para proyectos profesionales que necesitan ser fáciles de mantener y escalar.

## 📁 1. Estructura de Carpetas y Archivos

```text
proyecto/
├── index.html          # La estructura HTML
├── assets/             # Recursos estáticos
│   ├── img/            # Fotos, ilustraciones, iconos
│   └── fonts/          # Tipografías locales
├── css/                # Estilos
│   ├── reset.css       # Limpieza de estilos por defecto
│   └── styles.css      # Estilos principales
└── js/                 # Lógica
    ├── data/           # Los datos de la app (Arrays de objetos)
    ├── templates/      # Componentes visuales (Funciones que devuelven HTML)
    ├── utils/          # Herramientas (Formateos, cálculos, validaciones)
    └── main.js         # Punto de entrada de los datos
```

---

## 🔑 2. `type="module"`

Para que los archivos JS puedan comunicarse entre sí mediante `import` y `export`, debemos declarar el script principal como un módulo en el `index.html`:

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <title>Tienda Cafés</title>
    <link rel="stylesheet" href="./css/styles.css" />
  </head>
  <body>
    <div id="app">
      <h1>Nuestra Tienda</h1>
      <div id="contenedor-cafes" class="grid"></div>
    </div>

    <script type="module" src="./js/main.js"></script>
  </body>
</html>
```

---

## 💻 3. Código por capas

### A. Los Datos (`./js/data/cafes.js`)

Aquí solo vive la información. Exportamos la constante para que otros archivos la usen.

```javascript
export const listaCafes = [
  { id: 1, nombre: "Espresso", precio: 2.5, imagen: "espresso.jpg" },
  { id: 2, nombre: "Capuchino", precio: 3.8, imagen: "capu.jpg" },
  { id: 3, nombre: "Latte", precio: 3.5, imagen: "latte.jpg" },
]
```

### B. Las Herramientas (`./js/utils/currency.js`)

Funciones de ayuda (helpers) que procesan datos pero no pintan nada en el DOM.

```javascript
export const formatearEuro = (cantidad) => {
  return new Intl.NumberFormat("es-ES", {
    style: "currency",
    currency: "EUR",
  }).format(cantidad)
}
```

### C. Los Componentes (`./js/templates/CafeCard.js`)

Funciones que reciben un objeto y devuelven un **Template Literal** (plantillas de HTML).

```javascript
import { formatearEuro } from "../utils/currency.js"

export const CafeCard = (cafe) => {
  return `
        <div class="cafe-card">
            <img src="./assets/img/${cafe.imagen}" alt="${cafe.nombre}">
            <h3>${cafe.nombre}</h3>
            <p>Precio: ${formatearEuro(cafe.precio)}</p>
            <button class="btn-add" data-id="${cafe.id}">Añadir al carrito</button>
        </div>
    `
}
```

### D. Punto de entrada (`./js/main.js`)

Este archivo une los datos con los templates y los inyecta en el DOM.

```javascript
import { listaCafes } from "./data/cafes.js"
import { CafeCard } from "./templates/CafeCard.js"

// 1. Capturar elementos
const contenedor = document.querySelector("#contenedor-cafes")

// 2. Lógica de renderizado
const render = () => {
  // Unimos los strings de HTML generados por el template
  const htmlContent = listaCafes.map((cafe) => CafeCard(cafe)).join("")
  contenedor.innerHTML = htmlContent
}

// 3. Inicio de la App
render()
```

---
