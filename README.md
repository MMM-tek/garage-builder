# Garage Circuit Builder

Juego **top-down 2D** en el navegador. Estás en un garaje-laboratorio, te mueves con **WASD** y puedes **montar y probar circuitos de verdad**.

A diferencia de simples colocadores, aquí las puertas lógicas calculan y los LEDs se encienden según las señales.

## Controles

| Tecla | Acción |
|-------|--------|
| **WASD** o flechas | Moverse |
| **Shift** | Correr |
| **E** | Encender/apagar el switch más cercano |
| **1 - 9** | Cambiar pieza |
| **Clic izquierdo** | Colocar |
| **Clic derecho** | Borrar |
| **Q / E** | Cambiar color |
| **C** | Limpiar todo |

### Piezas

1. **Switch** (entrada) — pulsa **E** cerca para activarlo
2. **NAND**
3. **AND**
4. **OR**
5. **NOT**
6. **LED** (salida) — se enciende si recibe señal
7. Chip
8. Cable
9. Máquina

Las puertas detectan switches y otras puertas cercanas como entradas y calculan su salida. Los LEDs muestran el resultado.

## Cómo jugar

Activa GitHub Pages (Settings → Pages → main / root) y entra en:

**https://mmm-tek.github.io/garage-builder/**

O abre `index.html` directamente.

Coloca switches, conecta puertas cerca y mira cómo los LEDs responden. ¡Construye y prueba circuitos en tu garaje!
