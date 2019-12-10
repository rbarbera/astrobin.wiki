# Software
[INDIGO drivers](https://github.com/indigo-astronomy/indigo/tree/master/indigo_drivers/mount_synscan)

Para conectar con los drivers INDIGO la conexión por WiFi se utiliza la URL `synscan://host:port`. Si en su lugar se utiliza `synscan://` debería lanzarse un proceso de búsqueda automática de la montura. La conexión se realiza mediante UDP al puerto 11880.

# Modo Equatorial
![Equatorial](images/polarFinal.jpg)

Para poder utilizar la montura en modo equatorial es necesario:

* Cuña ecuatorial SkyWatcher para Star Adventurer o similar.
* Contrapeso y barra de contrapeso para Star Adventurer o similar.
* Hay que actualizar el firmware de la montura a una versión 3.20 o superior. Tanto el firmware, como el software necesario para la actualización está disponible en la [página de soporte](http://skywatcher.com/download/software/motor-control-firmware/) de SkyWatcher

## Cuña ecuatorial SkyWatcher
### Problema
El pomo para cerrar el adaptador en cola de milano del polar wedge interfiere con la montura y no la deja girar en RA.
![Interferencia pomo](images/inteferenciaPomo.jpg)
### Solución
Eliminar el pomo y sustituirlo con un tornillo M8 con cabeza allen.
![Solución pomo](images/pomoSimple.jpg)
![Solución pomo](images/pomoSimple2.jpg)

## Barra de contrapesos
### Problema
La barra de contrapesos es de 12mm de diámetro pero lleva una reducción a una rosca de M8. La montura AZ-GTi tiene una rosca M12, así que la barra no entra.
![Barra contrapeso](images/ejeM12.jpg)
### Solución
Sustituir la barra original por una varilla roscada de acero inoxidable de M12
![Solución barra](images/barraM12.jpg)