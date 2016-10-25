Aviso
=====

Se ha habilitado una nueva página del wiki con información sobre cómo se puede ayudar a la recogida de información sobre dispositivos para Hermes. Puede verla en <a href="./recogida_de_informacion_para_hermes" class="wikilink1" title="recogida_de_informacion_para_hermes">Recogida de información para Hermes</a> .

*Hermes* es el notificador y detector de cambios en el hardware (alto nivel). Se están definiendo/implementando las especificaciones del diseño que llevará tanto el notificador (`hermes-notifier.py`) como el detector de hardware (`hermes-hardware.py`).

En los ficheros fuentes se encuentra la documentación (por ejemplo en actors/deviceactor.py está la documentación sobre cómo crear un Actor, y qué es un Actor)

La dirección del repositorio es:

<a href="http://ws314.juntadeandalucia.es/guadalinex2005/hardware_detection/user_level/hermes" class="uri" class="urlextern" title="http://ws314.juntadeandalucia.es/guadalinex2005/hardware_detection/user_level/hermes">http://ws314.juntadeandalucia.es/guadalinex2005/hardware_detection/user_level/hermes</a>

NOTAS:

La versión de dbus que se usa en hermes es la 0.34, que es la incluída en breezy. Debéis tener esta versión instalada, así como sus dependencias.

Para probarlo:

-   Ejecutamos el fichero `hermes-notifier.py`. Este es el notificador de usuario (muestra mensajes al estilo notificador de windows en el trayicon del

panel de gnome)

-   Ejecutamos el fichero `hermes-hardware.py`. Este es el programa encargado de “escuchar” los eventos de hal en dbus y comunicarlos a

través del notificador.

DECISIONES DE DISEÑO
--------------------

### hermes-notifier

-   Utiliza una ventana gtk para mostrar los mensajes en el trayicon.

-   Hace uso de <a href="./dbus" class="wikilink1" title="dbus">DBUS</a> para que cualquier aplicación pueda usarlo.

    -   Provee del servicio org.guadalinex.Hermes

    -   Exporta la interfaz org.guadalinex.IHermesNotifier.

    -   Provee una implementación de esa interfaz en org/guadalinex/HermesObject.

<!-- -->

-   Dispone de dos tipos de mensajes:

    1.  Mensajes de información, aviso, error, etc.

    2.  Mensajes que permiten al usuario decidir si se ejecuta o no alguna acción.

### hermes-hardware

-   Utiliza <a href="./dbus" class="wikilink1" title="dbus">DBUS</a> para comunicarse con <a href="./hal" class="wikilink1" title="hal">HAL</a> y con hermes-notifier.

-   Su funcionamiento es simple: escucha todos los eventos que se producen en el hardware (tales como inserción de dispositivos o cambios en los mismos) y avisa al usuario en consecuencia.

-   También dispone de un sistema de coldplug, que permite detectar los cambios realizados en el hardware “en frío” (como por ejemplo, cuando el usuario instale una tarjeta de video nueva en el sistema).


