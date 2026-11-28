
# Interacción con monumentos

## Script utilizado

`MonumentoInteractivo.cs`

Este script permite mostrar información histórica sobre los monumentos y registrar sus visitas como objetivos completados.

## Elementos necesarios

Cada monumento dispone de los siguientes elementos:

- Un nombre identificador.
- Una descripción histórica.
- Un panel de información.
- Un componente `TMP_Text`.
- Un `Collider 2D` configurado como Trigger.

## Funcionamiento

1. El jugador entra en el Trigger del monumento.
2. El script activa la posibilidad de interactuar.
3. El jugador pulsa la tecla Espacio.
4. Se activa o desactiva el panel de información.
5. Se muestra la descripción histórica.
6. Se marca el monumento como visitado.

Al salir del Trigger, el panel se desactiva automáticamente.

## Registro de visitas

Para registrar un objetivo se utiliza el método:

```csharp
MenuMochila.Instancia.MarcarMonumentoVisitado(idMonumento);
```

El campo `nombreMonumento` identifica el monumento que se está visitando.

Si `nombreMonumento` está vacío, se utiliza el nombre del GameObject del Trigger.

## Objetivos relacionados con los monumentos

El videojuego contiene diez lugares que deben visitarse:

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

## Relación con la mochila

Cuando el jugador visita un monumento, el script comunica la visita a `MenuMochila.cs`.

De esta forma, el sistema actualiza el progreso y permite comprobar cuántos objetivos se han completado.
