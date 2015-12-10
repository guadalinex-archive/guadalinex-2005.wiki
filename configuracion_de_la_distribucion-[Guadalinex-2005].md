La configuración de una distribución es algo muy distintivo, y hace que sea más o menos fácil de usar. 

Tenemos que concretar:

 Debatir 
===

 * Configuración de menúes
 * Configuración de SSH
 * Asociación de [tipos MIME](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/tipos_mime-%5BGuadalinex-2005%5D)
 * Archivos de ejemplo


(añadir las cuestiones a debatir en las [Listas de Distribución] (https://github.com/junta-de-andalucia/guadalinex-2005/wiki/listas_de_distribucion-%5BGuadalinex-2005%5D))

 Conclusiones 
===

 Operativa del SuperUsuario 
=====

Guadalinex adoptará una política similiar a Ubuntu y OSX. El usuario que instala la distribución tendrá permisos de administrador (root). Para realizar cualquier tarea que requiera estos permisos se le pedirá que confirme su misma clave de usuario. Esta clave no se cacheará por seguridad.

 Kernel 
=====

Usaremos el de Ubuntu, un 2.6.12. Abandonamos BootSplash, y lo sustituiremos por algo parecido, pero en espacio de usuario (usplash). Es importante comprobar que __arranca desde un dispositivo USB__ (disco duro, CD, llave de memoria...)

 Iconos de escritorio 
=====

Los iconos disponibles en el escritorio serán los mismos de la Guadalinex 2004 (Equipo, Carpeta de inicio, Ayuda, Papelera, Conexión a Internet, Navegador web, Correo electrónico, OpenOffice.org) con tendencia a la baja. De esta forma satisfaremos las necesidades del 67% de los usuarios encuestados a día de 1 de Septiembre de 2005.

 Adaptaciones en la práctica 
===

 * mozilla-firefox-locale-es-es
   * Página de inicio
     * Tocar en ''/usr/lib/mozilla-firefox/chrome/es-ES.jar'' (y dentro de ahí en ''locale/browser-region/region.properties'')
 * firefox
   * Favoritos
     * Tocar en ''/etc/mozilla-firefox/profile/bookmarks.html''
   * Quick Search para el DRAE y lo que se tercie
     * Tocar en ''/etc/mozilla-firefox/profile/bookmarks.html''
   * Liferea
     * Carpeta con fuentes RSS de Guadalinex (si guadalinex.org tuviera fuentes RSS en un futuro)
 * gnome-menus
   * Por definir
 * Fondos de Guadalinex en /usr/share/backgrounds
 * Fondo de escritorio especificado en ''/etc/gconf/gconf.xml.defaults/desktop/gnome/background/%gconf.xml''
 * Averiguar cómo poner iconos en el escritorio
   * Unidades montadas, home, documentos, papelera y equipo en ''/etc/gconf/gconf.xml.defaults/apps/nautilus/desktop''
   * Resto de cosas a ''~/Desktop'' (''/etc/skel'')
 * Asociar ctrl+alt+supr a gnome-system-monitor
   * ''/etc/gconf/gconf.xml.defaults/apps/metacity/keybinding_commands/''
   * ''/etc/gconf/gconf.xml.defaults/apps/metacity/global_keybindings/''

 * Adaptar los [tipos mime](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/tipos_mime-%5BGuadalinex-2005%5D) (preguntar en forja-distro qué aplicaciones son las preferidas para modificar la prioridad en los .desktop y mimes)
   * Leer [como_manejar_mimes](https://github.com/junta-de-andalucia/guadalinex-2005/wiki/como_manejar_mimes-%5BGuadalinex-2005%5D)
