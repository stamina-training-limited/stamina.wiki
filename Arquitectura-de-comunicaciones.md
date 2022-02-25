## Esquema general del core

En el siguiente esquema se muestra la arquitectura de comunicaciones del core de **Stamina**, sin tener en cuenta posibles iteraciones con ampliaciones de funcionalidades. En éste, se refleja que, cada usuario con un smartphone podrá utilizar la localización por GNSS y el acelerómetro. Información que será enviada por internet a un servidor de aplicaciones cloud (sin definir), posiblemente con base de datos propia. 

Stamina también publicará contenido en distintas redes sociales, por lo que será necesario la autenticación y comunicación con sus respectivas APIs (sin definir).

Además, los dispositivos utilizarán los servicios de Google tanto para autenticarse como para mostrar los mapa con las rutas. Para ello, la aplicación  utilizará las APIs de Google Cloud y Google Maps respectivamente.

<img src="https://user-images.githubusercontent.com/57926132/155739141-dc9ae6bf-2775-4ae0-908b-7a0b043761d7.png" alt="stamina_arquitectura_comunicaciones" width="1000"/>




