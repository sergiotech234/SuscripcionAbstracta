# Suscripciones y clases abstractas

## Descripción
Ejercicio de Java para practicar clases abstractas, herencia, polimorfismo y métodos abstractos.

## Funcionamiento
- `Suscripcion` es una clase abstracta que contiene `nombreUsuario`, el método abstracto `calcularCuotaMensual()` y el método concreto `mostrarUsuario()`.
- `SuscripcionFija` hereda de `Suscripcion` y devuelve una cuota mensual fija.
- `SuscripcionPorUso` hereda de `Suscripcion` y calcula la cuota multiplicando los gigas consumidos por el precio por giga.
- Los importes y los gigas deben ser mayores o iguales a cero.
- Se incluye un comentario explicando que no se puede crear un objeto directamente de `Suscripcion` porque es una clase abstracta.

## Prueba
La clase `MainSuscripcion` crea un array de tipo `Suscripcion[]` con distintos tipos de suscripción. Mediante un bucle muestra el usuario y la cuota mensual de cada una y calcula la suma total de todas las cuotas.

## Conceptos importantes
Clases abstractas, métodos abstractos, herencia, polimorfismo, arrays de objetos y validación de datos.

## Conclusión
El ejercicio permite comprender cómo utilizar una clase abstracta como base para diferentes implementaciones y trabajar con ellas de forma polimórfica.
