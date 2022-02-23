#Arquitectura de comunicaciones

En el siguiente esquema se muestra la arquitectura de comunicaciones del core de **Stamina**, sin tener en cuenta posibles iteraciones con ampliaciones de funcionalidades. En éste, se refleja que, cada usuario con un smartphone podrá utilizar la localización por GNSS y el acelerómetro. Información que será enviada por internet a un servidor de aplicaciones cloud (sin definir), posiblemente con base de datos propia. 

Stamina también publicará contenido en distintas redes sociales, por lo que será necesario la autenticación y comunicación con sus respectivas APIs (sin definir).

Además, los dispositivos mostrarán un mapa con las rutas. Para ello, la aplicación se autenticará con una API de mapas (sin definir).
 
![Arquitectura de comunicaciones](https://drive.google.com/file/d/1mBuISl-hXhnLXFA3CbGHikTbbg0Dwuu-/view?usp=sharing)