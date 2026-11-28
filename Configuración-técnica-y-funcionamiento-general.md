
# Configuración técnica y funcionamiento general

Esta página recoge las convenciones técnicas necesarias para el funcionamiento de los diferentes sistemas del videojuego y describe el flujo general de una partida.

## Configuración de los objetos

### Personaje principal

El personaje debe tener los siguientes componentes y configuraciones:

- Tag: `Player`.
- `Rigidbody2D`.
- `Animator`.
- `Collider 2D`.

### Monumentos

Cada monumento debe disponer de:

- `Collider 2D`.
- Collider configurado como Trigger.
- Panel de información.
- Componente `TMP_Text`.

### NPC

Los personajes NPC necesitan:

- `Collider 2D`.
- Collider configurado como Trigger.
- Panel de diálogo.
- Elementos de interfaz correspondientes.

### Portales

Los portales necesitan:

- `Collider 2D`.
- Collider configurado como Trigger.
- Referencia al escenario actual.
- Referencia al escenario de destino.
- Referencia al jugador.
- Punto de aparición.

### Escenarios

Los nombres de los objetos de escenario deben comenzar por:

`Escenario`

Esto es necesario para que el sistema de cámara pueda localizarlos.

### Interfaz

Las referencias de los elementos de Unity UI deben estar asignadas correctamente en el Inspector.

## Sistemas de Unity utilizados

| Sistema o componente | Utilización |
|---|---|
| Rigidbody2D | Movimiento físico del personaje |
| Animator | Control de las animaciones |
| Animation Clips | Animaciones del personaje |
| TextMesh Pro | Textos y diálogos |
| Unity UI | Interfaces y menús |
| Scene Manager | Gestión y reinicio de escenas |
| Colliders 2D | Detección de colisiones |
| Triggers | Detección de zonas interactivas |

## Flujo general del videojuego

El funcionamiento general de CCdEx sigue una secuencia de acciones desde que se inicia la partida hasta que se completan todos los objetivos.

### Secuencia de funcionamiento

1. Se carga la escena principal.
2. Se muestra la pantalla de inicio.
3. El jugador pulsa iniciar partida.
4. Se activa la Plaza Mayor.
5. El personaje se mueve mediante WASD o las flechas.
6. La cámara sigue al personaje.
7. El jugador entra en los Triggers de NPC o monumentos.
8. Las fichas históricas permiten registrar los objetivos.
9. La mochila muestra el progreso.
10. Al completar los diez objetivos aparece la pantalla final.
11. El jugador puede reiniciar la partida.

## Comunicación entre sistemas

### Movimiento del personaje

`MovimientoJugador.cs` controla el desplazamiento del jugador.

El personaje utiliza el Tag `Player` para ser reconocido por los diferentes sistemas de interacción.

### Interacción con monumentos

Cuando el jugador entra en el Trigger de un monumento, se activa la posibilidad de interactuar.

Al pulsar Espacio se muestra la información y se registra la visita mediante `MenuMochila`.

### Interacción con NPC

Cuando el jugador se aproxima a un NPC, se activa el indicador de exclamación.

Al pulsar Espacio se abre el panel de diálogo.

### Cambio de escenarios

Cuando el jugador entra en un portal, se activa el escenario de destino y se desactiva el escenario anterior.

### Finalización de la partida

Cuando se completan los diez objetivos, `MenuMochila.cs` muestra la pantalla final y pausa el juego.

## Consideraciones técnicas

### Progreso del jugador

El estado de progreso se mantiene en variables locales y no utiliza guardado persistente.

### Pausa del juego

Los menús y diálogos utilizan `Time.timeScale` para detener y reanudar el tiempo del juego.

### Cambio de escenarios

Los escenarios se gestionan mediante la activación y desactivación de objetos dentro de la escena principal.

### Configuración en el Inspector

Las referencias a los paneles, personajes, imágenes, textos y otros elementos deben estar correctamente asignadas en el Inspector de Unity.

## Objetivo de la organización técnica

La organización de los componentes y scripts permite que los diferentes sistemas del videojuego funcionen conjuntamente.

Cada script tiene una responsabilidad concreta y se comunica con los demás cuando es necesario para gestionar el movimiento, las interacciones, los objetivos y la interfaz.
