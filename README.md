# Garage Builder

Un juego sandbox 3D en el navegador donde estás dentro de un garaje. Muévete con **WASD**, mira alrededor con el ratón y construye lo que quieras colocando objetos.

Inspirado en juegos de construcción libre (estilo similar a la idea de construir cosas como en [IT THINKS!](https://catchy.games/it-thinks/), pero en un garaje con movimiento en primera persona).

## Controles

| Tecla | Acción |
|-------|--------|
| **WASD** o flechas | Moverse |
| **Shift** | Correr |
| **Space** | Saltar |
| **1 / 2 / 3 / 4** | Seleccionar Cubo / Esfera / Cilindro / Chip |
| **Clic izquierdo** | Colocar objeto |
| **Clic derecho** | Borrar objeto |
| **Q / E** | Cambiar color |
| **R** | Rotar objeto |
| **C** | Limpiar todo lo construido |
| **Esc** | Salir del modo puntero |

Tus construcciones se guardan automáticamente en el navegador (localStorage).

## Cómo jugar

1. Abre el repositorio en GitHub.
2. Ve a **Settings → Pages**.
3. En Source selecciona **Deploy from a branch** → branch **main** → folder **/ (root)**.
4. Guarda. En unos minutos el juego estará disponible en:
   
   **https://MMM-tek.github.io/garage-builder/**

También puedes clonar el repo y abrir `index.html` directamente en el navegador (necesita conexión a internet para cargar Three.js).

## Tecnología

- [Three.js](https://threejs.org/) (WebGL)
- HTML + JavaScript puro (sin build step)
- Se ejecuta completamente en el navegador

¡Construye tu propia máquina, un robot, un circuito, o lo que se te ocurra dentro del garaje!
