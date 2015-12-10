El sistema de detección de hardware engloba tanto las tareas de detección y soporte de dispositivos, como aquéllas que tienen que ver con la configuración de los mismos y la interacción con el usuario.

Aunque cada vez el soporte de dispositivos de un sistema GNU/Linux es mejor y más sencillo de cara al usuario, aún sigue estando bastante lejos de los niveles de facilidad requeridos para un usuario medio.

Por estos motivos, una de las tareas principales de este proyecto es tratar de mejorar en lo posible el sistema de detección de hardware, ampliando el conjunto de dispositivos soportados y facilitando la interacción con el usuario.

Así pues, se va a trabajar en dos niveles:

  * Bajo nivel
  * Nivel de escritorio/usuario

La distribución de probará cuanto antes con todos los dispositivos que tengamos a nuestra disposición. Actualmente tenemos esta [Lista de Hardware para Pruebas](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/lista_de_Hardware_Para_Pruebas-%5BGuadalinex-2005%5D)


 Bajo nivel 
==

En este apartado, se engloban las tareas de soporte de dispositivos en el nivel más bajo: núcleo, módulos, software de bajo nivel (hotplug, udev,...).

Respecto al soporte de dispositivos de Ubuntu, se han realizado importantes mejoras:

 * Se han incluido módulos/drivers adicionales para el núcleo para soportar un mayor número de dispositivos.
 * Se ha realizado una cuidadosa configuración de las opciones de compilación del núcleo para mejorar su comportamiento y soporte de dispositivos y funcionalidades.
 * Se ha realizado una integración de aplicaciones de bajo nivel para mejorar y automatizar la detección de hardware.

Dentro de esta tarea, se va a realizar un análisis del estado actual de todo este sistema para tratar de mejorarlo en lo posible y, sobre todo, tratar de darle soporte a dispositivos de uso común por parte del público objetivo que pudieran no estar soportados actualmente.

Para ello, se coordinarán los trabajos con [[http:*www.compatiblelinux.org|Compatible Linux]], aprovechando la base de datos de conocimiento de que disponen actualmente y alimentándola con el conocimiento generado en este proyecto.

 Nivel de escritorio/usuario 
==

La detección de hardware se basará en las tecnologías: 

 * HAL
 * DBUS 
 * Discover
 * Hotplug

De forma que sea la configuración sea lo más automática posible pero informando siempre al usuario de los cambios detectados.

Estamos desarrollando el subproyecto [Hermes](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Hermes-%5BGuadalinex-2005%5D) que facilitará la conexión y uso de dispositivos enchufables en caliente.

También estamos desarrollando un [Asistente de Configuración de Equipos de Banda Ancha](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Asistente_de_Configuración_de_Equipos_de_Banda_Ancha-%5BGuadalinex-2005%5D) para facilitar la configuración de estos dispositivos.

 Debatir 
==

(añadir las cuestiones a debatir en las [Listas de Distribución](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/listas_de_distribucion-%5BGuadalinex-2005%5D))

 Conclusiones 
==

