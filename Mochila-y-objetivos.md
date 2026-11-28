
# Mochila y sistema de objetivos

## Script utilizado

`MenuMochila.cs`

La mochila permite consultar los objetivos del videojuego, los controles y el progreso de los monumentos visitados.

## Apertura de la mochila

El jugador utiliza la tecla E para abrir o cerrar la mochila.

### Al abrirse

- Se activa el panel principal.
- El tiempo del juego se pone a cero.
- El personaje deja de moverse.

### Al cerrarse

- Se desactiva el panel.
- El tiempo vuelve a avanzar normalmente.

## Objetivos del videojuego

El juego contiene diez objetivos relacionados con lugares de interés de Cáceres:

1. Ayuntamiento.
2. Torre de Bujaco.
3. Arco de la Estrella.
4. Letras de Cáceres.
5. Palacio de los Golfines de Abajo.
6. Concatedral de Santa María.
7. Iglesia de San Jorge.
8. Plaza de Cánovas.
9. Parque del Príncipe.
10. Santuario.

## Sistema de progreso

Cada objetivo tiene un GameObject llamado `Velo`.

Mientras el monumento no haya sido visitado, el velo permanece activo.

Al visitar el monumento, el velo se desactiva y revela la imagen del objetivo.

De esta forma, el jugador puede consultar visualmente qué lugares ha visitado y cuáles tiene pendientes.

## Condición de victoria

El método `ComprobarTodosLosObjetivos` comprueba si las diez variables de visita son verdaderas.

Cuando se completan todos los objetivos:

1. Se inicia una corrutina.
2. Se espera el tiempo configurado en `retrasoPantallaFinal`.
3. Se oculta la mochila.
4. Se muestra la pantalla final.
5. Se pausa el juego.

## Reinicio de la partida

El botón de reinicio utiliza `SceneManager.LoadScene` para volver a cargar la escena activa.

## Guardado del progreso

El estado de progreso se mantiene en variables locales y no utiliza guardado persistente.
