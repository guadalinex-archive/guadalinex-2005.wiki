Se trata de un asistente genérico para configurar equipos de banda ancha. 

Este es el [[http:*ws314.juntadeandalucia.es/guadalinex2005/trunk/hardware_detection/adsl_assistant/|repositorio]] donde está el código.

Por ahora el código se ha desarrollado para sistemas debian/ubuntu.

 Equipos compatibles 
==

<table >
<tr ><th>Modelos soportados actualmente</th><th>&nbsp;</th><th>&nbsp;</th><th>&nbsp;</th><th>&nbsp;</th><th>&nbsp;</th></tr>
 <tr><td><strong>Modelo\Modo</strong></td><td>&nbsp;</td><td><strong>Monopuesto1)</strong></td><td>&nbsp;</td><td><strong>Multipuesto2)</strong></td><td>&nbsp;</td></tr>
 <tr><td>.</td><td><strong>Startonboot/Hotplug3)</strong></td><td><strong>IP Estática</strong></td><td><strong>IP Dinámica4)</strong></td><td><strong>IP Estática</strong></td><td><strong>IP Dinámica5)</strong></td></tr>
 <tr><td>3Com OfficeConnect 812 (Router)</td><td>Sí</td><td>Sí</td><td>Sí</td><td>Sí</td><td>Sí</td></tr>
 <tr><td>Efficient SpeedStream 5660 (Router)</td><td>Sí</td><td>Sí</td><td>Sí</td><td>Sí</td><td>Sí</td></tr>
 <tr><td>Nokia 1122/1112 (Router)</td><td>Sí</td><td>Sí</td><td>Sí</td><td>Sí</td><td>Sí</td></tr>
 <tr><td>Alcatel Speedtouch (USB)</td><td>Sí</td><td>Sí</td><td>Sí</td><td>No aplica</td><td>No aplica</td></tr>
 <tr><td>Comtrend / Eagle (USB)</td><td>No “sudo startadsl/stopadsl”</td><td>Sí</td><td>Sí</td><td>No aplica</td><td>No aplica</td></tr>
 <tr><td>Vitelcom / Accessrunner (USB)</td><td>Sí</td><td>Sí</td><td>Sí</td><td>No aplica</td><td>No aplica</td></tr>
</table>

Operaciones 
==
Estas son las operaciones que actualmente se pueden hacer sobre los diferentes equipos:
 * 3Com OfficeConnect 812, Efficient SpeedStream 5660 y Nokia M1112 ADSL Router (routers):
   * Verificar acceso al equipo
   * Configurar en modo Monopuesto Estático
   * Configurar en modo Monopuesto Dinámico
   * Configurar en modo Multipuesto Estático
   * Configurar en modo Multipuesto Dinámico
   * Cambiar de contraseña
 * Comtrend / Eagle USB, Conexant / Vitelcom y Alcatel Speed Touch ADSL Modem (USB):
   * Configurar en modo Monopuesto Estático
   * Configurar en modo Monopuesto Dinámico

 Capturas 
==

Estas son alguna de las pantallas del asistente:

[Capturas Asistente Banda Ancha version 0.4](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/Capturas_Asistente_Banda_Ancha_version_0.4-%5BGuadalinex-2005%5D)

 Características 
==
 * Actualmente el asistente es compatible con equipos suministrados por Telefónica de España. Esta operadora usa PPPOE y encapsulación LLC. El *gateway* se calcula internamente por lo que no se lo solicita al usuario. Por ahora, no se han desarrollado funcionalidades específicas de otras operadoras.
 * No se ha desarrollado la funcionalidad de "apertura de puertos" o "redirección de puertos" en los equipos tipo router cuando estos operan en modo multipuesto. Por tantos los usuarios, deben usar el interfaz web o la consola de los equipos para configurarlos.
 * El sistema se ha desarrollado para debian/ubuntu-breezy y aunque ciertas partes son bastantes genéricas y funcionarían en cualquier distro, otras son muy específicas de debian/ubuntu, tales como la configuración de interfaces (pppoe/pppoa/atm) que se ha hecho a traves de ifupdown y la configuración del hotplug en los equipos USB. Se intentó usar alguna aplicación tipo gnome-system-tools independiente de distribución para esta tarea, pero al final se descartó porque no soportaban estos tipos de interfaces.
 * Para los modelos USB Speedtouch y Accessrunner es necesario descargar sus firmware ya que a día de hoy no se puede distribuir con una distribución libre. Los paquetes incluyen documentación (/usr/share/doc/<nombre-paquete>/) sobre como conseguir estos firmwares.