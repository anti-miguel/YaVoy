# YaVoy

Un equipo de 8 personas grabó durante dos meses lo que anuncia el transporte público de Madrid y lo que pasa de verdad, con datos abiertos de Madrid, para DATAMAD 2026. La app te dice entre cuántos minutos llega de verdad tu bus, metro o tren, en vez de un único número que muchas veces falla.

https://github.com/user-attachments/assets/6c3e51a1-4bca-4165-bfae-fa2eba2a5f4e

## Qué medimos

Registramos 8,4 millones de anuncios y 2,1 millones de llegadas reales hasta el 4 de noviembre. Los datos y los análisis están en el repositorio [YaVoy-datos](https://github.com/anti-miguel/YaVoy-datos).

Definimos acierto como que el autobús llegue como mucho 2 minutos antes o después de lo anunciado. Con esa medida, la app de la EMT acierta 55 de cada 100 veces cuando anuncia de 15 a 25 minutos, y 82 de cada 100 cuando anuncia de 3 a 6.

## Qué hace la app

En vez de un número suelto, la app muestra una ventana de minutos calculada a partir de lo que hemos medido entre el 24/09 y el 22/11/2026. En la línea 691 la ventana de YaVoy acertó en el 81,9 % de 101.888 avisos, con datos que no se usaron para calcular la ventana, y el objetivo era llegar al 80 %.

| Pantalla | Para qué sirve |
|---|---|
| **Paradas** | Tus paradas favoritas y, en cada una, cuándo llega cada línea |
| **Rutas** | Tus trayectos de siempre: a qué hora salir de casa |
| **Avisos** | Lo que cuentan otros viajeros (simulación) |
| **Info** | De dónde salen los datos y sus límites |

El detalle de cada pantalla y qué es simulación está en [`web/README.md`](web/README.md).

## Resultado

Pasamos la preselección, pero no estuvimos entre los 12 proyectos finalistas.
