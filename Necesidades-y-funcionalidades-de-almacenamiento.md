# Introducción

En la aplicación Stamina, se requieren diversos tipos de almacenamiento de datos. A continuación, se define la necesidad de estos datos y la solución seleccionada para su almacenamiento:

# Almacenamiento

## Acuerdo de usuario

La primera pantalla de la aplicación está dedicada al EULA. Si el usuario quiere utilizar la aplicación, debe de aceptar este acuerdo, si no no podrá pasar de esta pantalla. Existe por lo tanto la necesidad de guardar la información relativa a si el usuario acepta o cancela el acuerdo. En este caso, se decide optar por un tipo de almacenamiento conocido como **preferencias compartidas**. En este tipo de almacenamiento los datos se almacenan como pares clave y valor. Si el usuario acepta el EULA, se guardará esta respuesta hasta que se borren los datos de la aplicación o esta se desinstale.

## Datos de coordenadas de los mapas

Para poder almacenar las actividades de un usuario, se han de ir recogiendo las coordenadas GPS mientras se realizan las actividades deportivas. Para este tipo de datos se opta por el **almacenamiento interno**, más concretamente, se utilizará [ROOM](https://developer.android.com/training/data-storage/room/index.html). Para ello, se creará una estructura de datos que pueda almacenar los valores necesarios en cada actualización del GPS (latitud, longitud, velocidad), y luego se le pasará dicho objeto al método de guardado del DAO, almacenándose así en BBDD. Posteriormente, cuando el usuario finalice la actividad, esta información puede o bien ser descartada y por tanto eliminada, o por otra banda se puede almacenar en el almacenamiento en la nube de manera persistente.

## Datos sobre actividades y usuarios

La aplicación guardará datos relativos a:
* Los usuarios (nombre, descripción, listado de seguidores, listado de seguidos)
* Las actividades deportivas (nombre de la actividad, coordenadas GPS, autor, fecha y comentarios)

Para estos datos el almacenamiento seleccionada será **cloud**. Más concretamente, se selecciona [Firebase](https://firebase.google.com/?gclid=Cj0KCQjwpcOTBhCZARIsAEAYLuXaf9CHIh6Ffdz1S4WUeH4ISv0jIDqtIUiZ9T2FOTRud9JZhBl_Us8aAoAQEALw_wcB&gclsrc=aw.ds).

