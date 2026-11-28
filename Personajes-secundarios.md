
# Personajes secundarios

## Script utilizado

`PandillaPatrulla.cs`

Este script controla personajes secundarios que siguen una ruta fija por los escenarios del videojuego.

Su función es permitir que determinados personajes se desplacen automáticamente por diferentes puntos del escenario.

## Componentes necesarios

Cada personaje necesita:

- `Rigidbody2D`.
- `SpriteRenderer`.
- Array de Transform en `puntosRuta`.
- Sprites de Idle y de correr.

## Sprites disponibles

| Dirección | Idle | Correr |
|---|---|---|
| Frente | `frontalIdle` | `frontalCorrer` |
| Espalda | `espaldaIdle` | `espaldaCorrer` |
| Derecha | `derechaIdle` | `derechaCorrer` |
| Izquierda | `izquierdaIdle` | `izquierdaCorrer` |

## Movimiento de patrulla

El personaje avanza hacia el siguiente punto de su recorrido mediante:

```csharp
Vector2.MoveTowards(posicionActual, posicionObjetivo, velocidad)
```

Este método permite desplazar al personaje hacia el punto de destino.

## Funcionamiento de la ruta

Cuando el personaje alcanza uno de los puntos:

1. Avanza al siguiente punto de la ruta.
2. Espera durante el tiempo configurado en `tiempoParadaEnPunto`.
3. Muestra el sprite Idle correspondiente a la dirección.

## Sistema de animación

Este sistema no utiliza Animation Clips.

Simula los pasos alternando cada cierto tiempo entre los sprites Idle y correr.

La dirección dominante determina el sprite utilizado:

- Mayor movimiento horizontal: izquierda o derecha.
- Mayor movimiento vertical: frente o espalda.

## Configuración

Los puntos de recorrido se asignan desde el Inspector de Unity mediante el array `puntosRuta`.

De esta manera se puede establecer el camino que seguirá cada personaje secundario.
