
# NPC y sistema de diálogos

## Script utilizado

`NPCGuia.cs`

Los NPC son personajes secundarios con los que el jugador puede interactuar para iniciar conversaciones y recibir información.

## Elementos del diálogo

El sistema utiliza los siguientes elementos:

- Panel de diálogo.
- Retrato del jugador.
- Retrato del NPC.
- Texto mediante TextMesh Pro.
- Sprite del retrato del NPC.
- Array de páginas de diálogo.
- Indicador de exclamación.

## Funcionamiento

1. El jugador entra en el área de interacción del NPC.
2. Se activa el indicador de exclamación.
3. El jugador pulsa la tecla Espacio.
4. Se muestra el panel de diálogo.
5. El juego se pausa mediante `Time.timeScale = 0`.
6. Cada pulsación de Espacio muestra la siguiente página.
7. Al terminar las páginas se cierra el diálogo.
8. Se restablece `Time.timeScale = 1`.

## Configuración de las conversaciones

El contenido de los diálogos se configura desde el Inspector de Unity mediante el array:

`paginasDialogo`

Este array contiene las diferentes páginas de texto que se mostrarán durante la conversación.

## Avance del diálogo

El script mantiene una referencia al diálogo activo para permitir que un botón avance el texto actual.

## Pausa del juego

Mientras el diálogo está abierto, el juego permanece pausado.

Esto permite que el jugador pueda leer los textos sin que el personaje continúe desplazándose por el escenario.

Al finalizar la conversación, el tiempo vuelve a avanzar normalmente.
