GNU/Linux «en español»
======================

Guadalinex se distingue por centrarse en la facilidad de uso, por obviar los detalles técnicos y por estar bien *<a href="http://es.tldp.org/Articulos/0000otras/doc-traduccion-libre/doc-traduccion-libre/ch01s02.html" class="urlextern" title="http://es.tldp.org/Articulos/0000otras/doc-traduccion-libre/doc-traduccion-libre/ch01s02.html">localizada</a>* en España. En parte, su éxito se debe a eso.

Construir una *<a href="http://es.wikipedia.org/wiki/Distro" class="urlextern" title="http://es.wikipedia.org/wiki/Distro">distro</a>* como Guadalinex es un trabajo técnico complejo, en el que rara vez participan los usuarios de forma activa y directa. Sin embargo, hay mucho que los usuarios de Guadalinex pueden hacer para mejorar el sistema. Además de <a href="http://guadalinex.org" class="urlextern" title="http://guadalinex.org">apuntar errores, enviar sugerencias y ayudar a los recién llegados</a>, es posible colaborar en la traducción al español de Guadalinex.

¿Traducción?
============

Como sabrás, la nueva Guadalinex 2005 está basada en <a href="http://ubuntulinux.org" class="urlextern" title="http://ubuntulinux.org">Ubuntu Linux</a>, una de las distribuciones de ámbito global más importantes en la actualidad. Esta forma de reaprovechar el trabajo que ya se ha hecho antes es característica del *<a href="http://es.wikipedia.org/wiki/Software_libre" class="urlextern" title="http://es.wikipedia.org/wiki/Software_libre">software libre</a>*.

De este modo, gran parte de las *piezas* que se encontrarán en Guadalinex 2005 son versiones modificadas de aplicaciones y herramientas que son habituales en todos los sistemas Linux. A menudo, una de las modificaciones más importantes que hay que hacer para adaptar el sistema es traducir esas aplicaciones al idioma local.

El sistema de traducción que usa Guadalinex es sencillo y está abierto a cualquiera. El único requisito es tener un nivel de inglés razonablemente bueno.

La Piedra Rosetta
=================

En el mundo del *software libre* se suele aprovechar el trabajo ya hecho por otros. Pero también se intenta siempre ayudar al resto de la comunidad cuando es posible. Por eso, las traducciones al español de Guadalinex se hacen directamente en Ubuntu. Así cualquier versión futura de Ubuntu se beneficiará del trabajo de traducción y estará mejor traducida al español.

El sitio *web* en el que se centraliza todo el trabajo de traducción de Ubuntu se llama *<a href="https://launchpad.ubuntu.com/rosetta" class="urlextern" title="https://launchpad.ubuntu.com/rosetta">Rosetta</a>*. La interfaz de Rosetta está en inglés.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/1-Rosetta.png" class="media" title="http://dev.emergya.info/gx2005/1-Rosetta.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/1-Rosetta.png" class="mediacenter" /></a>

Registrándonos como traductores
-------------------------------

Para poder traducir, es necesario <a href="https://launchpad.net/rosetta/+login" class="urlextern" title="https://launchpad.net/rosetta/+login">crear una cuenta de usuario</a> haciendo *clic* en *«Log In / Register»*. Tendremos que indicar nuestra dirección electrónica y unos pocos datos más. De ahí en adelante, cada vez que queramos entrar usamos para identificarnos el correo electrónico y la contraseña que hubiésemos elegido al darnos de alta. Al terminar cada sesión es necesario hacer *«Log Out»*.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/2-NuevoUsuario.png" class="media" title="http://dev.emergya.info/gx2005/2-NuevoUsuario.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/2-NuevoUsuario.png" class="mediacenter" /></a>

El siguiente paso es especificar nuestro idioma local. Para ello, cambiamos nuestras <a href="https://launchpad.net/rosetta/prefs" class="urlextern" title="https://launchpad.net/rosetta/prefs">preferencias de idioma</a> haciendo *clic* en *«Select Languages…»* y marcamos el idioma español.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/3-SeleccionarIdioma.png" class="media" title="http://dev.emergya.info/gx2005/3-SeleccionarIdioma.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/3-SeleccionarIdioma.png" class="mediacenter" /></a>

Es recomendable unirse al <a href="https://launchpad.net/people/ubuntu-l10n-es" class="urlextern" title="https://launchpad.net/people/ubuntu-l10n-es">equipo de traductores de español</a>. Los grupos de traductores se encuentran pinchando en *«Ubuntu Translators»*. La aceptación en este grupo no es inmediata, sino que está sujeta a la aprobación de sus administradores, así que es posible que pasen varios días antes de que seamos miembros del grupo. Sin embargo, nada nos impide colaborar con las traducciones mientras tanto.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/4-GrupoTraductores.png" class="media" title="http://dev.emergya.info/gx2005/4-GrupoTraductores.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/4-GrupoTraductores.png" class="mediacenter" /></a>

Usando Rosetta
--------------

### El proceso de traducción

En Rosetta hay una gran cantidad de *paquetes* que están en proceso de traducción. Un paquete es algo así como una *pieza de software*. Los paquetes pueden contener cosas muy variadas. Un paquete puede ser una aplicación grande (como *Aptitude*, por ejemplo) una utilidad de la línea de órdenes (por ejemplo, `eject`) o incluso algún componente no visible del sistema (como *libgphoto*).

Cada paquete tiene un conjunto de *mensajes*, que son todos los títulos, textos de ayuda y avisos que ese programa puede mostrar al usuario. Los mensajes suelen ser breves, típicamente de una frase o unas pocas frases. Cada paquete puede tener una cantidad muy variable de mensajes; algunos solo tienen uno, y otros varios cientos.

Los mensajes originales siempre están en inglés. Nuestro trabajo como traductores consiste en reescribir esos mensajes en español, intentando cumplir los siguientes dos objetivos (que a menudo son contrapuestos):

-   **El significado debe mantenerse de forma fiel.** Es decir, debemos expresar exactamente la misma idea que está contenida en el mensaje original en inglés, sin añadidos, omisiones ni ambigüedades.

-   **El mensaje en español debe ser claro y sonar natural.** Hay que evitar giros lingüísticos extraños y barbarismos superfluos, así como notaciones y caracteres propios del inglés. *«Clicar con el mouse para cancelar el download»* y *«Este programa viene como es — absolutamente no garantía»* son frases que suenan a español, pero no son español.

Para traducir algo hace falta saber dos cosas: *qué queremos traducir* (o sea, qué paquete) y *en qué idioma* (en nuestro caso, siempre al español).

### Navegando por Rosetta

Para poder traducir mensajes de un paquete, tendremos que encontrar ese paquete y la versión adecuada. A menudo nos encontraremos un listado de paquetes como el siguiente. La barra horizontal de colores nos da una idea rápida del estado de la traducción de ese paquete; el verde indica la proporción de mensajes ya traducidos, mientras que el rojo se corresponde con mensajes que aún hay que traducir o revisar.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/5-PaquetesDisponibles.png" class="media" title="http://dev.emergya.info/gx2005/5-PaquetesDisponibles.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/5-PaquetesDisponibles.png" class="mediacenter" /></a>

A pesar de haber especificado ya nuestro idioma preferido (español), es posible que nos encontremos con un listado similar al anterior, pero esta vez, de idiomas. Es importante tener en cuenta que a veces cada lengua se subdivide en *dialectos* por países o regiones, así que podemos encontrar *Spanish*, *Spanish (Chile)*, *Spanish (Spain)*, etc. Cuando esto ocurra, debemos intentar traducir siempre en español de España, y si ésto no fuese posible, en español genérico.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/6-IdiomasDisponibles.png" class="media" title="http://dev.emergya.info/gx2005/6-IdiomasDisponibles.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/6-IdiomasDisponibles.png" class="mediacenter" /></a>

Si estamos buscando una aplicación que no aparece en el listado, tenemos la opción de <a href="https://launchpad.net/products/" class="urlextern" title="https://launchpad.net/products/">buscar en toda la base de datos de Rosetta</a>, haciendo clic en *«any other open source application»* (el enlace está al final de la página inicial de Rosetta).

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/8-BuscarPaquetes.png" class="media" title="http://dev.emergya.info/gx2005/8-BuscarPaquetes.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/8-BuscarPaquetes.png" class="mediacenter" /></a>

Una vez localizado el paquete exacto, se nos presenta una serie de mensajes a traducir. La primera pantalla contiene los 10 primeros mensajes, la siguiente, los mensajes 11 al 20, y así sucesivamente. Pinchando sobre *«Save & Continue»* guardamos los mensajes que hemos traducido y vamos a la siguiente página. Si no estamos seguros de haber hecho bien alguna traducción, podemos escribirla y marcar la casilla *«Someone should review this translation»*.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/7-TraduciendoMensajes.png" class="media" title="http://dev.emergya.info/gx2005/7-TraduciendoMensajes.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/7-TraduciendoMensajes.png" class="mediacenter" /></a>

Algunas consideraciones a tener en cuenta
-----------------------------------------

-   Hay determinados caracteres que deben permanecer tal cual en el mensaje traducido. Habitualmente determinadas secuencias de caracteres espaciadores (como espacios en blanco, tabulaciones y retornos de carro). Estos caracteres aparecen marcados claramente con fondo azul y debemos tener cuidado para copiarlos exactamente igual en el mensaje en español.

<!-- -->

-   Igualmente, dependiendo del contexto en el que se muestre cada mensaje particular, habrá cadenas que tendremos que mantener sin traducir. Por ejemplo, la traducción del mensaje HTML `<p class=“red”>A red paragraph.</p>` probablemente debería ser `<p class=“red”>Un párrafo rojo.</p>`.

<!-- -->

-   Si durante la sesión se nos plantea una elección entre distintas distribuciones de Ubuntu, debemos seleccionar siempre la versión *Breezy Badger* para que nuestra traducción figure en la próxima Guadalinex 2005 y también en la siguiente versión de Ubuntu.

<!-- -->

-   Como último recurso para encontrar un paquete, también podemos hacer una búsqueda entre los paquetes fuente de *Ubuntu Breezy Badger*.

<a href="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/9-BuscarFuentes.png" class="media" title="http://dev.emergya.info/gx2005/9-BuscarFuentes.png"><img src="https://github.com/guadalinex-archive/guadalinex-2005/wiki/media/http///dev.emergya.info/gx2005/9-BuscarFuentes.png" class="mediacenter" /></a>

Cómo saber qué traducir
=======================

Si quieres colaborar en el desarrollo de Guadalinex 2005 puedes comprobar qué paquetes de los que incluirá Guadalinex 2005 todavía no están traducidos al 100%. En <a href="./traducciones" class="wikilink1" title="traducciones">Traducciones</a> encontrarás una lista actualizada de aplicaciones, ordenada por prioridad. Busca el primer paquete de la lista que no esté completamente traducido y sigue el enlace correspondiente para continuar la traducción.

Gracias a ti muchos usuarios andaluces podrán usar su programa favorito en su propia lengua.


