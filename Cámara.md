# Sistema de cámara

## Script utilizado

`CamaraSeguimiento.cs`

La cámara sigue al personaje principal para mantenerlo dentro de la zona visible mientras se desplaza por el escenario.

## Seguimiento

El seguimiento se realiza mediante el método `LateUpdate`, después de haberse actualizado el movimiento y las animaciones.

Se utiliza `Vector3.Lerp` para conseguir un desplazamiento suave hacia la posición objetivo.

## Código utilizado

```csharp
transform.position = Vector3.Lerp(
    transform.position,
    destino,
    suavizado * Time.deltaTime
);