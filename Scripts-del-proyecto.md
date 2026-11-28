
# Scripts del proyecto

El videojuego CCdEx utiliza diferentes scripts desarrollados en C# para controlar el movimiento, las interacciones, la interfaz y el funcionamiento general.

Los scripts permiten organizar las diferentes funcionalidades del videojuego y conectar los distintos sistemas entre sí.

## Listado de scripts

| Script | Responsabilidad |
|---|---|
| `MovimientoJugador.cs` | Movimiento y parámetros del Animator |
| `CamaraSeguimiento.cs` | Seguimiento y límites de cámara |
| `MonumentoInteractivo.cs` | Fichas históricas y objetivos |
| `NPCGuia.cs` | Diálogo con personajes |
| `PortalZona.cs` | Cambio entre escenarios |
| `MenuMochila.cs` | Objetivos, victoria y mochila |
| `MenuInicio.cs` | Pantalla inicial y submenús |
| `PandillaPatrulla.cs` | Movimiento de personajes secundarios |
| `IndicadorExclamacion.cs` | Indicadores de interacción |
| `IconoReboteUI.cs` | Rebote de iconos de interfaz |

## Organización de los scripts

Los scripts principales se encuentran organizados dentro de la carpeta:

`Assets/Scripts/`

## Funciones principales

### MovimientoJugador.cs

Controla el desplazamiento del personaje principal y envía los parámetros necesarios al Animator.

### CamaraSeguimiento.cs

Permite que la cámara siga al personaje y establece los límites del escenario.

### MonumentoInteractivo.cs

Gestiona la interacción con los monumentos, muestra sus fichas históricas y registra las visitas.

### NPCGuia.cs

Controla las conversaciones entre el jugador y los personajes secundarios.

### PortalZona.cs

Gestiona el cambio entre escenarios mediante la activación y desactivación de zonas.

### MenuMochila.cs

Controla la mochila, los objetivos completados y la pantalla final del videojuego.

### MenuInicio.cs

Gestiona la pantalla inicial, el botón de iniciar partida y los diferentes paneles del menú.

### PandillaPatrulla.cs

Controla el movimiento automático de personajes secundarios mediante rutas.

### IndicadorExclamacion.cs

Muestra u oculta los indicadores visuales de interacción.

### IconoReboteUI.cs

Controla el movimiento vertical de los iconos de la interfaz.

## Comunicación entre sistemas

Los diferentes scripts trabajan conjuntamente para permitir el funcionamiento del videojuego.

Algunos ejemplos de comunicación son:

- `MovimientoJugador.cs` controla el movimiento del personaje.
- `CamaraSeguimiento.cs` acompaña al jugador.
- `MonumentoInteractivo.cs` registra las visitas.
- `MenuMochila.cs` actualiza los objetivos.
- `NPCGuia.cs` gestiona las conversaciones.
- `PortalZona.cs` permite cambiar de escenario.

Esta organización permite dividir el funcionamiento del videojuego en diferentes sistemas y facilita su mantenimiento y modificación.
