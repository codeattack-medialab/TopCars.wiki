# GDD: Top Cars

## Descripción general

Carreras de vehículos con vista aérea _top-down_, y física relativamente realista que permite derrapes y _drifting_.

### Influencias y referencias a otros juegos

**Micro Machines**: Serie de videojuegos desarrollados por Codemasters. Fueron muy populares en los años 90. Existen versiones modernas para plataformas actuales.

* [Micro Machines](https://en.wikipedia.org/wiki/Micro_Machines_(video_game)) (Wikipedia). Juego de 1991.
* [Micro Machines 2: Turbo Tournament](https://en.wikipedia.org/wiki/Micro_Machines_2:_Turbo_Tournament) (Wikipedia). Juego de 1994.
* [Micro Machines World Series](https://www.youtube.com/watch?v=X1AyBSntg7A) (Youtube). Juego de 2017.

**Grand Theft Auto** 1 y 2: Los dos primeros juegos de la serie Gran Theft Auto proporcionan una experiencia de conducción en 2D con vista _top-down_. Parte del juego está modelado en 3D, en especial los edificios y objetos altos.

* [Grand Theft Auto 1](https://en.wikipedia.org/wiki/Grand_Theft_Auto_(video_game)) (Wikipedia). Juego de 1997.
* [Grand Theft Auto 2](https://en.wikipedia.org/wiki/Grand_Theft_Auto_2) (Wikipedia). Juego de 1999.

**Absolute Drift**: Juego centrado en _drifting_, de estilo visual minimalista, mecánica de derrapes contínuos y competición por puntuación.

* [Absolute Drift](https://www.youtube.com/watch?v=Q8Uu4LstMF4) (Youtube). Juego de 2015.

## Plataformas soportadas

PC (Linux y Windows).

El concepto y la mecánica de juego se adapta bien a plataformas móviles, aunque no están incluidas en la versión descrita en este documento. Podrían realizarse en una versión posterior. Para mantener abierta esta posibilidad, evitaremos introducir mecánicas o elementos que no se puedan adaptar fácilmente a una pantalla táctil.

## Diseño de niveles

En este juego los niveles corresponden a circuitos. Los circuitos se crearán tomando como base localizaciones urbanas reales, tales como: calles del centro de la ciudad de Madrid, circuito en los jardines del palacio de Versalles, circuito alrededor del coliseo de Roma, calles de San Francisco, calles de la zona comercial de Tokio...

## Diseño de vehículos

[[Images/vehicle-design-1-preview.png]]

Las proporciones y formas de los vehículos pueden dibujarse tomando como referencia fotografías aéreas de vehículos reales, pero no deben ser copias exactas. Es importante que sean vehículos originales. Por ejemplo, pueden tener elementos que recuerden a coches deportivos conocidos, pero manteniendo la originalidad de las creaciones.

## Controles

[[Images/simplified-controls.png]]

Controles simplificados de conducción. El cambio manual de marchas es opcional, pero podría plantearse como obligatorio en una clase de vehículos concreta o en los modos de dificultad alta.

Los controles funcionan desde el punto de vista del vehículo (o desde el punto de vista del piloto imaginario que se encuentra en su interior), con independencia de la posición y rotación que tenga el vehículo sobre la pantalla.

[[Images/car-control.png]]

Los usuarios pueden definir los controles a su gusto. Estará soportado el control por teclado, con gamepad o joystick. Cuando se utiliza un gamepad o joystick, si el controlador es analógico, el juego debe soportar el control analógico de la aceleración, freno y dirección.

## Sonido

Necesitamos los siguientes efectos de sonido:

* Vehículos: Motor, derrape de ruedas, caja de cambios...
* Golpes y colisiones.
* Sonidos del interfaz de usuario.
* Voces y comentarios: _Ready Go! Select vehicle, You won the race_...
