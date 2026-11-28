# Controles y movimiento del personaje

## Script utilizado

`MovimientoJugador.cs`

Este script controla el desplazamiento físico del personaje principal y comunica al Animator la información necesaria para reproducir las animaciones.

## Controles

| Acción | Tecla |
|---|---|
| Mover arriba | W o flecha arriba |
| Mover abajo | S o flecha abajo |
| Mover izquierda | A o flecha izquierda |
| Mover derecha | D o flecha derecha |
| Abrir mochila | E |
| Interactuar o avanzar diálogo | Espacio |

## Funcionamiento del movimiento

El movimiento se calcula en el método `Update`, donde se comprueban las teclas pulsadas.

Se crea un vector de movimiento mediante `Vector2`.

El método `normalized` evita que el personaje se desplace más rápido al moverse en diagonal.

En `FixedUpdate`, el vector se convierte en velocidad física mediante:

`rb.linearVelocity = movimiento * velocidad;`

## Velocidad

La velocidad predeterminada configurada en el script es `5`.

## Componentes del personaje

El personaje utiliza:

- Rigidbody2D.
- Animator.
- Collider 2D.

El script añade automáticamente un Rigidbody2D si el personaje no dispone de uno. La gravedad se desactiva y se evita que el personaje gire.

## Última dirección

La variable `ultimaDireccion` conserva la última orientación del personaje cuando deja de moverse.

El personaje comienza mirando hacia abajo o frente.