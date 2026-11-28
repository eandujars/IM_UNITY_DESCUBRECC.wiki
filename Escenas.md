# Escenas del videojuego

El proyecto CCdEx varias escenas.

## 1. CCdEx

Es la escena principal del videojuego.

Contiene:

- Los escenarios recorribles.
- El personaje principal.
- Los NPC.
- Los monumentos.
- La cámara.
- Los menús.
- Los objetivos.
- La pantalla final.

Es la escena en la que se desarrolla la experiencia principal del jugador.

## 2. Mapa Caceres
- Plaza Mayor.
- Callejón Plaza de Santa María.
- Concatedral de Santa María.
- Palacio de los Golfines.
- Plaza de San Jorge.
- Parque Gloria Fuertes.
- Rotonda Cánovas.
- Paseo de Cánovas. 
- Rotonda de la Cruz.
- Rotonda de Hernán Cortés.
- Parque del Príncipe.
-  Santuario de Nuestra Señora de la Montaña. 


## Cambio entre escenarios

Los diferentes escenarios se gestionan mediante el script `PortalZona.cs`, que permite activar y desactivar escenarios dentro de la escena principal.

De esta forma, se pueden recorrer diferentes zonas sin necesidad de cargar una escena nueva.