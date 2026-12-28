# YaVoy · la web app de la demo

YaVoy es una web app para móvil que se abre con un QR, sin instalar nada. Le añade a las apps oficiales de transporte de Madrid una capa de fiabilidad: cuando la app dice "12 min", YaVoy te dice "llega entre 10 y 15 min" con datos medidos, y a partir de ahí te ayuda a decidir cuándo salir, qué línea coger y dónde ponerte.

| | | |
| --- | --- | --- |
| ![Entrada](docs/capturas/01-entrada.jpg) | ![Portada](docs/capturas/02-portada.jpg) | ![Parada](docs/capturas/03-parada.jpg) |
| ![Dónde te bajas](docs/capturas/04-donde-te-bajas.jpg) | ![Rutas](docs/capturas/08-rutas.jpg) | ![Tu ruta](docs/capturas/09-tu-ruta.jpg) |

## Qué hace

### Paradas

- La portada te saluda y te muestra el abono de transporte en una línea con los días que quedan, una barrita de 30 días y un aviso si quedan menos de 3. También tiene un buscador, filtros por modo y una escena de cabecera que cambia según el filtro (bus EMT, interurbano, metro, Cercanías).
- En la parada ves todas las líneas que pasan, la siguiente llegada con su ventana ("llega entre 3 y 7 min") y su fiabilidad ("Fiable", "Con margen", "Poco fiable"), la de después, y un aviso de posible incidencia cuando la línea acierta menos de 5 de cada 10 veces a esa hora.
- La sección "¿Dónde te bajas?" tiene un buscador de paradas y revisa solo tu tramo. Si hay incidencia entre donde subes y donde bajas, te avisa y suma el retraso, y si está más adelante te dice que no te afecta. Dibuja el tramo parada a parada y puede avisar una parada antes de bajar.
- Puedes renombrar cada parada y ruta con un nombre propio ("Parada del 4 a la uni") y el nombre real sigue debajo.
- En la info de línea ves rarezas, un tablero de 10 casillas ("de cada 10 veces que dijo 12 min…") y datos completos.

### Rutas

- El buscador Desde / Hasta te muestra tu ruta (la de tu experiencia) frente a la que daría un planificador, con los minutos que te ahorras.
- Dentro de una ruta ves la hora de salida recomendada ("Quiero llegar antes de las 9:00 → Sal a las 8:12"), modos Lo más seguro / Voy con prisa, todas las opciones de cada tramo con su ventana (la mejor marcada), transbordos, vagón recomendado en metro y Cercanías, incidencias en tu tramo y aviso antes de bajar.
- Las rutas guardadas son A la uni, De la uni a casa, Al trabajo (prácticas), A casa de la abuela, y el caso real medido de "¿Cuándo salgo?" (Móstoles → Nuevos Ministerios).

### Avisos

Los avisos de viajeros son simulados y están marcados como tal. Cada uno muestra el tipo, la línea y cuántos lo confirman, tiene los botones "Sigue pasando" y "Ya no", y hay otro botón para avisar.

## De dónde sale cada dato

| Dato | Fuente | ¿Real? |
| --- | --- | --- |
| Ventanas, fiabilidad, tablero de 10 | `fiabilidad.json` + `consultar.js` (datos del 24/09 al 22/11) | **Sí**, medido |
| Paradas, líneas, paradas siguientes y minutos de viaje | GTFS oficiales | **Sí**, horario oficial |
| Recorrido de Cercanías Vicálvaro → Atocha | Aproximado | Aproximado (se indica) |
| Minutos "que dice la app oficial" | `demo.json` | Demostración |
| Avisos de viajeros e incidencias | `demo.json` | **Simulación** (se indica) |
| Ruta del planificador | `demo.json` | Ejemplo |
| Ahorro "unos 18 min" | Experiencia del usuario | Lo dice él, se indica |

Los datos de fiabilidad vienen del repositorio [YaVoy-datos](https://github.com/anti-miguel/YaVoy-datos).

## Cómo está hecho

- El stack es React 18 + Vite 6 + Tailwind 4, sin servidor, todo estático.
- El diseño es neobrutalista con fondo lavanda y cuadrícula de puntos, tarjetas crema con borde negro y sombra sólida, y amarillo para lo destacado. Las tipografías son Unbounded y Space Grotesk.
- Los vehículos (bus EMT, interurbano, Cercanías, metro serie 5000, BiciMAD) son SVG propios, sin logotipos de operadores.
- En accesibilidad, todo lo tocable mide 44 px o más, la fiabilidad siempre va con texto además de color, y con "reducir movimiento" no hay animaciones.

## Comprobado

- Hay 8 pruebas automáticas con los casos de comprobación del manual.
- Los recorridos automáticos en WebKit (motor de Safari) en iPhone SE, 13, 15 Pro Max y en horizontal salen sin errores ni scroll horizontal.
- Sin probar todavía en un iPhone real.
