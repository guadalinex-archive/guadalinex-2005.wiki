El sistema de detección de hardware engloba tanto las tareas de detección y soporte de dispositivos, como aquéllas que tienen que ver con la configuración de los mismos y la interacción con el usuario.

Aunque cada vez el soporte de dispositivos de un sistema GNU/Linux es mejor y más sencillo de cara al usuario, aún sigue estando bastante lejos de los niveles de facilidad requeridos para un usuario medio.

Por estos motivos, una de las tareas principales de este proyecto es tratar de mejorar en lo posible el sistema de detección de hardware, ampliando el conjunto de dispositivos soportados y facilitando la interacción con el usuario.

Así pues, se va a trabajar en dos niveles:

-   Bajo nivel

-   Nivel de escritorio/usuario

La distribución de probará cuanto antes con todos los dispositivos que tengamos a nuestra disposición. Actualmente tenemos esta <a href="./lista_de_hardware_para_pruebas" class="wikilink1" title="lista_de_hardware_para_pruebas">Lista de Hardware para Pruebas</a>

Bajo nivel
----------

En este apartado, se engloban las tareas de soporte de dispositivos en el nivel más bajo: núcleo, módulos, software de bajo nivel (hotplug, udev,…).

Respecto al soporte de dispositivos de Ubuntu, se han realizado importantes mejoras:

-   Se han incluido módulos/drivers adicionales para el núcleo para soportar un mayor número de dispositivos.

-   Se ha realizado una cuidadosa configuración de las opciones de compilación del núcleo para mejorar su comportamiento y soporte de dispositivos y funcionalidades.

-   Se ha realizado una integración de aplicaciones de bajo nivel para mejorar y automatizar la detección de hardware.

Dentro de esta tarea, se va a realizar un análisis del estado actual de todo este sistema para tratar de mejorarlo en lo posible y, sobre todo, tratar de darle soporte a dispositivos de uso común por parte del público objetivo que pudieran no estar soportados actualmente.

Para ello, se coordinarán los trabajos con <a href="http://www.compatiblelinux.org" class="urlextern" title="http://www.compatiblelinux.org">Compatible Linux</a>, aprovechando la base de datos de conocimiento de que disponen actualmente y alimentándola con el conocimiento generado en este proyecto.

Nivel de escritorio/usuario
---------------------------

La detección de hardware se basará en las tecnologías:

-   HAL

-   DBUS

-   Discover

-   Hotplug

De forma que sea la configuración sea lo más automática posible pero informando siempre al usuario de los cambios detectados.

Estamos desarrollando el subproyecto <a href="./hermes" class="wikilink1" title="hermes">Hermes</a> que facilitará la conexión y uso de dispositivos enchufables en caliente.

También estamos desarrollando un <a href="./asistente_de_configuracion_de_equipos_de_banda_ancha" class="wikilink1" title="asistente_de_configuracion_de_equipos_de_banda_ancha">Asistente de Configuración de Equipos de Banda Ancha</a> para facilitar la configuración de estos dispositivos.

Debatir
-------

(añadir las cuestiones a debatir en las <a href="./listas_de_distribucion" class="wikilink1" title="listas_de_distribucion">Listas de Distribución</a>)

Conclusiones
------------


