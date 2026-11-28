
# Cambio entre escenarios

## Script utilizado

`PortalZona.cs`

En este archivo se encuentra actualmente una clase llamada `TransicionEscenario`.

El sistema permite cambiar de una zona a otra dentro de la escena principal del videojuego.

## Elementos necesarios

Cada portal contiene los siguientes elementos:

- El escenario actual.
- El escenario de destino.
- Una referencia al jugador.
- Un punto de aparición en el nuevo escenario.

## Funcionamiento

Cuando el jugador entra en el Trigger del portal se realizan las siguientes acciones:

1. Se desactiva el escenario actual.
2. Se activa el escenario de destino.
3. Se coloca al jugador en el punto de aparición correspondiente.

## Cambio de zonas

Este sistema permite recorrer diferentes escenarios dentro de una misma escena principal.

En lugar de utilizar `Scene Manager` para cargar una escena nueva, se activan y desactivan los objetos que representan cada escenario.

## Ventajas del sistema

- Permite organizar diferentes zonas dentro de una misma escena.
- Facilita el desplazamiento entre escenarios.
- Permite reutilizar el personaje principal.
- Mantiene la estructura general del videojuego.
