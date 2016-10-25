Se trata de un asistente genérico para configurar equipos de banda ancha.

Este es el <a href="http://ws314.juntadeandalucia.es/guadalinex2005/trunk/hardware_detection/adsl_assistant/" class="urlextern" title="http://ws314.juntadeandalucia.es/guadalinex2005/trunk/hardware_detection/adsl_assistant/">repositorio</a> donde está el código.

Por ahora el código se ha desarrollado para sistemas debian/ubuntu.

Equipos compatibles
-------------------

**Modelos soportados actualmente**
**Modelo\\Modo**
**Monopuesto** <sup><a href="./#fn__1" id="fnt__1" class="fn_top">1)</a></sup>
**Multipuesto** <sup><a href="./#fn__2" id="fnt__2" class="fn_top">2)</a></sup>
.
**Startonboot/Hotplug** <sup><a href="./#fn__3" id="fnt__3" class="fn_top">3)</a></sup>
**IP Estática**
**IP Dinámica** <sup><a href="./#fn__4" id="fnt__4" class="fn_top">4)</a></sup>
**IP Estática**
**IP Dinámica** <sup><a href="./#fn__5" id="fnt__5" class="fn_top">5)</a></sup>
3Com OfficeConnect 812 (Router)
Sí
Sí
Sí
Sí
Sí
Efficient SpeedStream 5660 (Router)
Sí
Sí
Sí
Sí
Sí
Nokia 1122/1112 (Router)
Sí
Sí
Sí
Sí
Sí
Alcatel Speedtouch (USB)
Sí
Sí
Sí
No aplica
No aplica
Comtrend / Eagle (USB)
No “sudo startadsl/stopadsl”
Sí
Sí
No aplica
No aplica
Vitelcom / Accessrunner (USB)
Sí
Sí
Sí
No aplica
No aplica

Operaciones
-----------

Estas son las operaciones que actualmente se pueden hacer sobre los diferentes equipos:

-   3Com OfficeConnect 812, Efficient SpeedStream 5660 y Nokia M1112 ADSL Router (routers):

    -   Verificar acceso al equipo

    -   Configurar en modo Monopuesto Estático

    -   Configurar en modo Monopuesto Dinámico

    -   Configurar en modo Multipuesto Estático

    -   Configurar en modo Multipuesto Dinámico

    -   Cambiar de contraseña

-   Comtrend / Eagle USB, Conexant / Vitelcom y Alcatel Speed Touch ADSL Modem (USB):

    -   Configurar en modo Monopuesto Estático

    -   Configurar en modo Monopuesto Dinámico

Capturas
--------

Estas son alguna de las pantallas del asistente:

<a href="./capturas_asistente_banda_ancha_version_04" class="wikilink1" title="capturas_asistente_banda_ancha_version_0.4">Capturas Asistente Banda Ancha version 0.4</a>

Características
---------------

-   Actualmente el asistente es compatible con equipos suministrados por Telefónica de España. Esta operadora usa PPPOE y encapsulación LLC. El *gateway* se calcula internamente por lo que no se lo solicita al usuario. Por ahora, no se han desarrollado funcionalidades específicas de otras operadoras.

-   No se ha desarrollado la funcionalidad de “apertura de puertos” o “redirección de puertos” en los equipos tipo router cuando estos operan en modo multipuesto. Por tantos los usuarios, deben usar el interfaz web o la consola de los equipos para configurarlos.

-   El sistema se ha desarrollado para debian/ubuntu-breezy y aunque ciertas partes son bastantes genéricas y funcionarían en cualquier distro, otras son muy específicas de debian/ubuntu, tales como la configuración de interfaces (pppoe/pppoa/atm) que se ha hecho a traves de ifupdown y la configuración del hotplug en los equipos USB. Se intentó usar alguna aplicación tipo gnome-system-tools independiente de distribución para esta tarea, pero al final se descartó porque no soportaban estos tipos de interfaces.

-   Para los modelos USB Speedtouch y Accessrunner es necesario descargar sus firmware ya que a día de hoy no se puede distribuir con una distribución libre. Los paquetes incluyen documentación (/usr/share/doc/&lt;nombre-paquete&gt;/) sobre como conseguir estos firmwares.

<sup><a href="./#fnt__1" id="fn__1" class="fn_bot">1)</a></sup> Permite la salida a Internet de un solo ordenador

<sup><a href="./#fnt__2" id="fn__2" class="fn_bot">2)</a></sup> Permite conectarse a Internet a varios ordenadores dentro de una LAN, estos a su vez pueden configurarse con o sin DHCP

<sup><a href="./#fnt__3" id="fn__3" class="fn_bot">3)</a></sup> Si en general no requiere intervención del usuario para funcionar una vez configurado

<sup><a href="./#fnt__4" id="fn__4" class="fn_bot">4)</a></sup> Durante el desarrollo no se dispuso de un línea con IP dinámica por lo que es posible que surja algún bug al respecto

<sup><a href="./#fnt__5" id="fn__5" class="fn_bot">5)</a></sup> Ibidem


