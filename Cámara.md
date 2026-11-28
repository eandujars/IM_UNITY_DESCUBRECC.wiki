
# Sistema de cámara

## Script utilizado

`CamaraSeguimiento.cs`

La cámara sigue al personaje principal para mantenerlo dentro de la zona visible mientras se desplaza por el escenario.

## Seguimiento del personaje

El seguimiento se realiza mediante el método `LateUpdate`, que permite actualizar la posición de la cámara después de que se haya actualizado el movimiento y las animaciones del personaje.

Se utiliza `Vector3.Lerp` para conseguir un desplazamiento suave hacia la posición objetivo.

## Código utilizado

```csharp
transform.position = Vector3.Lerp(
    transform.position,
    destino,
    suavizado * Time.deltaTime
);
```

Este método permite interpolar entre la posición actual de la cámara y la posición objetivo.

## Posición de la cámara

La posición objetivo utiliza las coordenadas X e Y del personaje y conserva la profundidad Z de la cámara.

## Límites del escenario

La cámara busca los objetos activos cuyo nombre comienza por `Escenario`.

Después localiza el componente `SpriteRenderer` con mayor área y utiliza su tamaño como referencia para establecer los límites de movimiento.

## Funciones de los límites

- Mantener al personaje dentro de la zona visible.
- Centrar la cámara si el mapa es más pequeño que la pantalla.
- Limitar la cámara a los bordes si el mapa es más grande que la pantalla.

## Resultado

El sistema permite que la cámara acompañe al jugador durante la exploración y evita que se visualicen zonas exteriores al escenario.
