# Sistema de animaciones

## Controlador

El personaje utiliza el controlador:

`Controlador_Personaje.controller`

El sistema de animaciones permite representar el movimiento del personaje en cuatro direcciones.

## Estados principales

Existen dos estados:

- Idle: el personaje permanece quieto.
- Caminar: el personaje se desplaza.

Cada estado contiene un Blend Tree con cuatro direcciones.

## Animaciones disponibles

| Dirección | Quieto | Caminar |
|---|---|---|
| Abajo/frente | `idle_Abajo.anim` | `caminar_Abajo.anim` |
| Arriba/espalda | `idle_Espalda.anim` | `caminar_Espalda.anim` |
| Izquierda | `idle_Izquierda.anim` | `caminar_Izquierda.anim` |
| Derecha | `idle_Derecha.anim` | `caminar_Derecha.anim` |

## Parámetros del Animator

| Parámetro | Tipo | Función |
|---|---|---|
| `IsMoving` | Boolean | Indica si el personaje está caminando |
| `MoveX` | Float | Indica la dirección horizontal |
| `MoveY` | Float | Indica la dirección vertical |

## Comunicación con el Animator

El script `MovimientoJugador.cs` modifica los parámetros del Animator:

- `IsMoving` indica si el personaje está caminando.
- `MoveX` indica la orientación horizontal.
- `MoveY` indica la orientación vertical.

## Selección de la animación

| Dirección | MoveX | MoveY |
|---|---|---|
| Arriba | 0 | 1 |
| Abajo | 0 | -1 |
| Izquierda | -1 | 0 |
| Derecha | 1 | 0 |

Cuando `IsMoving` es verdadero, se reproduce el Blend Tree de caminar.

Cuando pasa a falso, se reproduce el Blend Tree de Idle utilizando la última dirección registrada.