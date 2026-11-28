
# Interfaz y menús

El videojuego cuenta con diferentes elementos de interfaz que permiten navegar por el juego, consultar información y realizar interacciones.

## Menú de inicio

### Script utilizado

`MenuInicio.cs`

El menú de inicio controla los siguientes elementos:

- Pantalla inicial.
- Botón de iniciar partida.
- Panel de controles.
- Panel de copyright.
- Activación del escenario inicial.

### Funcionamiento

Al iniciarse la escena:

1. Se muestra la portada.
2. Se pausa el juego mediante `Time.timeScale = 0`.
3. Se ocultan los submenús.

Al pulsar el botón de iniciar partida:

1. Se activa la Plaza Mayor.
2. Se oculta la portada.
3. Se restablece `Time.timeScale = 1`.

## Indicador de exclamación

### Script utilizado

`IndicadorExclamacion.cs`

Este script muestra un icono de exclamación cuando el jugador se aproxima a una zona interactiva.

### Funcionamiento

El indicador:

- Aparece al entrar en el Trigger.
- Se oculta al salir.
- Se oculta mientras el panel está abierto.
- Vuelve a aparecer al cerrar el panel.

Este elemento permite avisar visualmente al jugador de que puede interactuar con un personaje o elemento del escenario.

## Rebote de iconos

### Script utilizado

`IconoReboteUI.cs`

Este script mueve verticalmente un elemento de la interfaz mediante una función seno.

Utiliza `Time.unscaledTime`, por lo que continúa animándose aunque el juego esté pausado.

## Otros elementos de interfaz

El proyecto utiliza Unity UI y TextMesh Pro para mostrar:

- Paneles.
- Textos.
- Retratos.
- Botones.
- Diálogos.
- Indicadores visuales.

## Objetivo de la interfaz

La interfaz permite que el jugador pueda navegar por los menús, consultar información y reconocer los elementos con los que puede interactuar durante la partida.
